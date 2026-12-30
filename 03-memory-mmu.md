# Memory map, MMU/PMB and runtime allocators

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses and runtime values are specific to this
> firmware version.

## Address spaces and translation `[HW][DOC]`

- Firmware runs in 32-bit address extended mode (`PASCR.SE=1`) with the MMU
  enabled (`MMUCR.AT=1`).
- P1 (`0x80000000..0x9FFFFFFF`) and P2 (`0xA0000000..0xBFFFFFFF`) are
  translated through the PMB. In this device, OS code and data reside in the
  P1 block at `0x8C000000`, and the framebuffer is accessed at the P2 address
  `0xACA00000`.
- P0 (`0x00000000..0x7FFFFFFF`) is translated through the TLB while `AT=1`.
  This includes the add-in code/data windows at `0x70000000`/`0x74000000` and
  the firmware-maintained window beginning at `0x60000000`.
- P3 (`0xC0000000..0xDFFFFFFF`) is a separate TLB-translated region; it is not
  the `0x60000000` window.
- A P2 address is not inherently an uncached direct physical alias in this
  mode; cacheability of P1/P2 is controlled by PMB attributes.

### Physical layout and observed aliases `[STATIC]`

- Live PMB entry 0 maps P1 `0x80000000..0x9FFFFFFF` to physical
  `0x00000000..0x1FFFFFFF`; the 16 MiB dump at P1 `0x8C000000..0x8CFFFFFF`
  is physical `0x0C000000..0x0CFFFFFF` within 64 MiB Area-3 SDRAM
  `0x0C000000..0x0FFFFFFF`. The P0 `0x60000000` window calculation maps
  onto the top of that area (`0x0E070000..0x0FFFFFFF`, see below).
- P2 `0xACA00000` aliases P1/physical `0x8CA00000`. The dump therefore
  contains the `0x52800`-byte framebuffer at `0x8CA00000..0x8CA527FF`; the
  framebuffer is not a separate RAM block. Firmware constructs such P2
  aliases as `0xA0000000 | (addr & 0x1FFFFFFF)` (for example `0x8C068572`;
  MMCIF DMA uses the same conversion in `0x8C028F24`).
- Under the same alias model the factory SDRAM test window at P2
  `0xAD400000..0xADE00000` corresponds to P1 `0x8D400000..0x8DE00000` /
  physical `0x0D400000..0x0DE00000`.

### SH-4A MMU/PMB registers `[DOC]`

| Register | Address | Notes |
|---|---|---|
| PTEH | `0xFF000000` | page table entry high |
| PTEL | `0xFF000004` | page table entry low |
| TTB | `0xFF000008` | TLB base |
| TEA | `0xFF00000C` | TLB exception address |
| MMUCR | `0xFF000010` | AT bit 0, TI bit 2, SV bit 8, ME bit 7 |
| CCR | `0xFF00001C` | cache control |
| PTEA | `0xFF000034` | page table entry assistance register: EPR bits 13:8, ESZ bits 7:4 (SH7724 §7.2.6); used by DY800 TLB-load helpers |
| CVR | `0xFF000040` | core version |
| PRR | `0xFF000044` | product revision |
| PASCR | `0xFF000070` | SE bit 31: 32-bit extended mode |
| PMB address array | `0xF6100000 + (entry << 8)` | 16 entries |
| PMB data array | `0xF7100000 + (entry << 8)` | 16 entries |

PMB entry layout from the SH-4A manual:

- Address array: VPN bits 31:24, V bit 8.
- Data array: PPN bits 31:24, UB bit 9, V bit 8, SZ bits 7 and 4, C bit 3,
  WT bit 0.
- SZ `{bit7,bit4}`: `00` = 16 MiB, `01` = 64 MiB, `10` = 128 MiB,
  `11` = 512 MiB.
- Validity requires both address and data V bits: `(addr & data & 0x100) != 0`.

### PMB access constraint `[DOC]`

The SH-4A manual permits memory-mapped PMB array access only from privileged
P1/P2 code with the PMB `C` bit of that page cleared. P0 code is not a valid
PMB-access context. An unmapped P1/P2 access causes a TLB reset; multiple PMB
hits are not guaranteed to operate.

## Firmware MMU, TLB and `0x60000000` window code `[STATIC]`

- `0x8C09E3D0`: writes `MMUCR = 0x104` (AT=0, SV=1, TI=1) and performs cache
  invalidation at `0xA0000000`.
- `0x8C09E3E4`: writes `MMUCR = 0x181` (SV=1, ME=1, AT=1).
- `0x8C09E3F6`: sets `MMUCR.TI` to invalidate all ITLB/UTLB entries.
- `0x8C09E40A` (code entry inside the TLB area) and `0x8C09E440` are
  TLB-load helpers that write `PTEH`/`PTEL`/`PTEA` and execute `ldtlb`.
  - `0x8C09E40A`: `PTEH = r4`, `PTEL = (r5 & 0x1FFFF000) | 0x010C`,
    `PTEA = (r6 != 0) ? 0x2D20 : 0x3620`.
  - `0x8C09E440`: `PTEH = r4 & 0xFFFF0000`,
    `PTEL = (r5 & 0x1FFF0000) | 0x0109`, `PTEA = 0x2440`.
  - Decoded PTEA fields: `0x2440` = EPR `0x24`, ESZ `4`; `0x2D20` = EPR
    `0x2D`, ESZ `2`; `0x3620` = EPR `0x36`, ESZ `2`.
  - The TLB miss dispatcher at `0x8C09E9CA` reads `PTEH` (`0xFF000000`),
    masks it with `0xFFFFFF00` to obtain the faulting page address, and
    selects the mapping path:
    - `0x60000000..0x6FFFFFFF`: `0x8C09E73E` page-fill path, which uses
      `0x8C09E440` (`PTEA = 0x2440`) and calls `0x8C02B34A` to fill pages.
    - `0x70000000..0x73FFFFFF`: add-in TEXT paging from the loader state
      described below; maps through `0x8C09E40A` with `r6 = 1`
      (`PTEA = 0x2D20`).
    - `0x74000000..0x77FFFFFF`: add-in DATA paging from the loader state;
      maps through `0x8C09E40A` with `r6 = 0` (`PTEA = 0x3620`).
    - `0xD0000000..0xD10FFFFF`: dispatches to `0x8C09E46E`. This handler
      writes a 1-MiB identity mapping (`PTEH = page`, `PTEL = page | 0x104`,
      `PTEA = 0x3670`, `ldtlb`) and then invalidates the corresponding cache
      block. In `PTEL = 0x104`, `V` (bit 8) and `D` (bit 2) are set while
      `C` (bit 3) is clear, so the mapping is non-cacheable; `PTEA = 0x3670`
      encodes `EPR = 0x36`, `ESZ = 7` (1-MiB page).
- `0x8C09E596`: range TLB invalidator using SH-4A array addresses:
  - ITLB arrays: `0xF2000000`, `0xF3000000`
  - UTLB arrays: `0xF6000000`, `0xF7000000`
  - Clears the valid bit for entries whose VPN falls in `[start,end)`.
- `0x8C09E6F8`: invalidates `0x60000000..0x70000000` and clears 0x400
  dwords (4 KiB) of the table at `0x8C61F720`.
- `0x8C09E730`: invalidates `0x70000000..0x80000000`.

### P0 window calculation at `0x60000000` `[STATIC]`

`0x8C09E496` reads bit 2 of `*(volatile uint32_t *)0xFD8039F0`. When set, it
computes window globals from module headers:

- `0x8C620738 = round_up_64K(header_PVOS_0x8C60DCC8 + 0x74 + header_DICS06F_0x8C60E2C8 + 0x34)`
- `0x8C620734 = 0xB0000000 - 0x8C620738`

Using the values present in the image:

- `PVOS+0x74 = 0x1E000`
- `DICS06F+0x34 = 0x01F6AC00`
- sum `0x01F88C00` → rounded `0x01F90000`
- `0x8C620738 = 0x01F90000`, `0x8C620734 = 0xAE070000`

`0x8C09E556` translates a virtual address `va` in the `0x60000000` P0 window:

- requires `0x60000000 <= va < 0x60000000 + 0x8C620738`
- returns `(va - 0x60000000 + 0x8C620734) & 0x1FFFFFFF`
- otherwise returns `0xFFFFFFFF`

With those values, the helper maps `0x60000000..0x61F8FFFF` to physical
`0x0E070000..0x0FFFFFFF` (`0x01F90000` bytes); the live P2 PMB entry maps
that P2 range at `0xAE070000..0xAFFFFFFF` to the same physical address.
The live page table and backing-store contents are described below.

### Dictionary pager window and backing store `[STATIC][HW]`

- Window mapping `[STATIC][HW]`: `0x60000000..0x61F8FFFF` covers
  `0x1F90000` bytes = 505 pages of 64 KiB. Backing pages are contiguous at
  P2 `0xAE070000..0xAFFFFFFF` (P1 alias `0x8E070000..0x8FFFFFFF`, physical
  `0x0E070000..0x0FFFFFFF`); page `i` occupies
  `0xAE070000 + i * 0x10000`.
- Page table `[STATIC][HW]`: 1024 dwords at `0x8C61F720`. Live entries are
  P2 backing addresses. Of 1024 entries, 0x140 are non-zero and all 0x140
  match `0xAE070000 + i * 0x10000` for their index; there are no entries
  beyond the 505-page window; first resident index is 1 and last is 0x1F8.
  The remaining 185 entries in the window are zero.
- Backing contents `[HW]`: the 320 resident 64 KiB pages contain data; the
  185 non-resident pages are all zero across their full 64 KiB. Counting the
  first 4 KiB of each page gives 0x140 non-zero pages; counting only the
  first word gives 0x12E non-zero pages.
- On-demand reload `[HW]`: clearing a table entry and calling the fill path
  `0x8C09E73E` loads the page through the PVOS/DICS backing files and writes
  the P2 backing address back to the table. A forced fill of non-resident
  page 0 reads non-zero PVOS page data into `0xAE070000` and sets table
  entry 0 to `0xAE070000`; restoring the zero page and clearing entry 0
  returns the original non-resident state. Forced fills of resident page
  250 (`0x60FA0000`, backing `0xAF010000`) and page 0x1F8 (`0x61F80000`,
  backing `0xAFFF0000`) reproduce the original 64 KiB page hash exactly.
  A full reload of all 320 resident pages after clearing the backing slab
  reproduces all 320 page hashes and restores the original table.

### PMB loader `[STATIC]`

- `0x8C2ADB10` loops over 10 entries (`i=0..9`, destination stride `0x100`).
  Its literal pool is `0xF7100000` (`0x8C2ADB48`) and `0xE5200840`
  (`0x8C2ADB4C`); the function ends at `0x8C2ADB46`.
- The source table is **80 bytes (`0x50`)** at
  `0xE5200840..0xE520088F` (ten 8-byte pairs):
  - `address_value = *(uint32_t *)(0xE5200840 + i*8)`
  - `data_value    = *(uint32_t *)(0xE5200844 + i*8)`
- It writes `address_value` to `0xF6100000 + i*0x100` (PMB address array)
  and `data_value` to `0xF7100000 + i*0x100` (PMB data array). The address
  array keeps VPN at bits 31:24 and V at bit 8; the data array keeps PPN at
  bits 31:24, UB at bit 9, V at bit 8, SZ at bits 7/4, C at bit 3 and WT at
  bit 0 (see the PMB entry layout above).
- Entries 10-15 of the PMB arrays are not written by this routine.
- The routine constructs the address-array base as
  `0xF7100000 + 0xFF000000` (i.e. `0xF6100000`); it does not contain a direct
  `0xF6100000` literal.
- No reference to `0xE5200840` other than this loader was found in the 16 MiB
  image, no code in the image writes the 0x50-byte table, and no direct
  caller/literal pointer to `0x8C2ADB10` was found in the 16 MiB image. No
  other instruction or routine accesses PMB address/data arrays through
  another path. Other ILRAM references use
  `0xE5200000..0xE520001F` as a 32-byte zero/pattern scratch source or
  destination for DMAC helpers (DMAC channel 4 registers at
  `0xFE008070..0xFE00807C`), not the PMB table.
- The ILRAM source table is not part of the 16 MiB P1 image. Its initial
  contents are therefore not established by the image, and the loader would
  read it only as initialization data; it is not proof of the current PMB array
  contents. Which outside-image boot code populated it and whether the loader
  was actually executed are likewise not established by the image.

### PMB initialization and access notes `[STATIC][DOC]`

- No alternative PMB initialization routine is present in the image:
  `0x8C2ADB10` is the only PMB-array writer, and no caller is known for it.
- The public SH7734 manual (`[DOC]`, section 2.7.9) documents the 32-bit
  boot reset state as two valid 512-MiB entries: P1 VPN `0x80` → PPN `0x00`
  with C=1/WT=1, and P2 VPN `0xA0` → PPN `0x00` with C=0; entries 2..15
  have V=0. This is a reset-default description, not a measurement of the
  live DY800 PMB.
- SH-4A PMB memory-mapped access requires privileged P1/P2 execution on a
  page whose PMB `C` bit is 0. Live PMB entry 1 maps P2 with `C=0`, so P2
  code can read the PMB arrays.
- Live PMB contents `[HW]`: address/data pairs are entry 0
  `0x80000300 / 0x000001BF` and entry 1 `0xA0000300 / 0x000001B6`;
  entries 2..15 have `V=0` (their remaining VPN/PPN bits are uninitialized
  and vary). Entry 0 therefore maps P1 `0x80000000` to physical 0 with
  512 MiB size, `C=1`, `WT=1`; entry 1 maps P2 `0xA0000000` to physical 0
  with 512 MiB size, `C=0`, `WT=0`.
- P2 instruction visibility `[HW]`: generated P2 code returned `0x5A` and
  then `0x5B` after rewriting and `OCBWB+SYNCO+ICBI`; the second value was
  visible with no additional cache flush (`CCR=0x105`), consistent with the
  non-cacheable P2 mapping.

### ILRAM reuse after boot `[STATIC][DOC]`

- The device reports an SH7734-class PRR (`0x00004E00`). In the SH7734
  NAND-flash, serial, MMC and eSD boot modes, the chip copies the first
  16 KiB of the boot device to ILRAM `0xE5200000..0xE5203FFF` after reset and
  starts execution there; that first-stage boot code occupies the same ILRAM
  range as the PMB source table. The first-stage boot image is outside the
  16 MiB P1 RAM snapshot.
- The running OS also reuses ILRAM. At startup `0x8C01C2E2` (called from
  `0x8C01C3D8`, itself called from the startup path at `0x8C01CA66`) copies
  the RSRAM service blob `0x8C322AD8..0x8C32606B` (`0x3594` bytes) to
  `0xFD800400` using the memcpy wrapper `0x8C0B0E3C`; it also stores
  `0xFD800400` in the service slot `0xFD803A04`.
- Inside that blob (and therefore at `0xFD80173A` after relocation), the
  routine `0x8C323E12` reads 128 longwords (512 bytes) from MMCIF `CE_DATA`
  (`0xA4CA0034`) into the caller's buffer. Its caller `0x8C323F70` passes
  `0xE5200804` as that buffer, so the block-read path writes
  `0xE5200804..0xE5200A03`, which completely overlaps the PMB source table
  `0xE5200840..0xE520088F`. The same blob also uses ILRAM word `0xE5200800`
  and switches to a stack top at `0xE52007FC` (`0x8C32452C`).
- Consequently, add-in runtime ILRAM contents at `0xE5200840` are not a
  reliable copy of the boot-time PMB source table. Whether the boot stage
  placed the table there and whether a later MMCIF read overwrote it cannot be
  distinguished from the 16 MiB RAM image alone.

### Observed ILRAM contents `[HW]`

- Observed post-boot values at `0xE5200840..0xE520088F` (20 longwords) have
  high entropy and decode through the PMB layout as invalid entries: most have
  `V=0` or inconsistent V bits, some have `VPN[31:30] != B'10`, and all have
  reserved bits set. No entry matches the firmware image, stack anchor or
  framebuffer addresses.
- These words are not a valid PMB initialization table; they are consistent
  with overwritten/scratch content in the ILRAM range. The live PMB contents
  are recorded above and match the two valid P1/P2 512-MiB mappings to
  physical `0x00000000..0x1FFFFFFF`; ILRAM does not determine the live
  arrays.

### ILRAM access constraints `[DOC][STATIC]`

- ILRAM is 16 KiB at virtual/physical `0xE5200000..0xE5203FFF` in the SH-4A
  P4 on-chip-memory area (four 4 KiB pages on SH7724; SH7734 documents the
  same addresses). It is not translated by the PMB.
- Privileged mode (`SR.MD=1`, as at add-in entry) can access P4 ILRAM with
  8/16/32/64-bit operand accesses. `RAMCR.RMD` (bit 9) controls user-mode
  access; `RAMCR.RP` (bit 8) enables TLB protection checks on virtual-space
  IL-memory accesses when `MMUCR.AT=1`. The 16 MiB image contains no literal
  reference to RAMCR (`0xFF000074`/`0x1F000074`), so its runtime value is not
  established statically; reset value is `0x00000000`.
- SH-4A data address errors apply to unaligned word/longword/quadword
  accesses; a 32-bit access must be 4-byte aligned. The loader's table words
  are all longword-aligned (`0xE5200840 + 4*i`). ILRAM operand accesses use
  the cache/RAM internal bus; instruction fetch uses the instruction bus.

### Add-in loader state and on-demand TLB `[STATIC]`

The D01 loader (`0x8C03BD0E`, reached through the `0x8C0040A0` gateway)
maintains these globals:

| Global | Meaning |
|---|---|
| `0x8C61F6F8` | TEXT base (header `+0x2C` if nonzero, else `0x70000000`) |
| `0x8C61F6FC` | TEXT end (`base + text_size`) |
| `0x8C61F700` | TEXT backing pointer |
| `0x8C61F704` | DATA base (header `+0x30` if nonzero, else `0x74000000`) |
| `0x8C61F708` | DATA end (`base + data_size`) |
| `0x8C61F70C` | DATA backing pointer |
| `0x8C61F710` | invocation/loader state word (set to 0 by `0x8C03C362`) |
| `0x8C61F714` | invocation/loader state word (`0x0C010000` by `0x8C03C362`) |
| `0x8C61F718` | invocation/loader state word (`0x0C000000` by `0x8C03C362`) |

- `0x8C03BD0E` takes TEXT/DATA bases from header `+0x2C`/`+0x30` (defaulting
  to `0x70000000`/`0x74000000` when zero) and sizes from loader arguments;
  header `+0x34` is not read.
- `0x8C03BCF4(base, size, lo, hi)` is a range validator: it requires
  `lo <= base`, `base < hi`, `lo <= base + size` and `base + size < hi`.
  The loader applies it to the TEXT range with limits
  `0x70000000..0x74000000` and to the DATA range against literal limit
  `0x77FFFFFF` (upper range literal at `0x8C03BEA4`).
- The add-in CRT0 (`__copy_data`) copies `.data` from `_etext` to the DATA
  window and zeroes `.bss`; the loader itself does not initialize either.
- The image snapshot's loader backing pointers `0x8C61F700`/`0x8C61F70C`
  hold `0x8C9D8000`/`0x8C9D0000` (launcher file buffer and DATA backing).
  The nominal `0x20000`-byte file buffer starts at `0x8C9D8000` and overlaps
  OS scratch from `0x8C9E0000`; see `02-addin-abi.md` for the overlap caveat.
- `0x8C03C110` clears the loader state pointers and invalidates TLB entries
  for `0x70000000..0x80000000`.
- The TLB-miss dispatcher at `0x8C09E9CA` translates add-in pages on demand
  from the backing pointers:
  - TEXT address inside `[0x8C61F6F8, 0x8C61F6FC)`: takes page offset
    `(va - text_base) & 0x01FFE000` from the text backing pointer and maps
    through `0x8C09E40A` with `r6=1` (PTEA `0x2D20`).
  - DATA address inside `[0x8C61F704, 0x8C61F708)`: takes page offset
    `(va - data_base) & 0x001FE000` from the data backing pointer and maps
    through `0x8C09E40A` with `r6=0` (PTEA `0x3620`).
- Hardware observation `[HW]`: runtime reads of the loader globals gave
  DATA base `0x74000000` (`0x8C61F704`) and DATA backing `0x8C9D0000`
  (`0x8C61F70C`). DATA offsets therefore correspond to physical addresses
  `0x74002060 -> 0x0C9D2060` and `0x74000060 -> 0x0C9D0060`. Descriptors
  carrying these masked physical addresses passed source/destination
  validation and completed the GPU path, but CPU/GPU readback mismatched
  in both directions (`11-rgpvg-protocol.md`, section 5.1.2).
- These are firmware-internal loaders; the actual `0x70000000`/`0x74000000`
  mappings are created lazily by TLB faults, not by static page tables in the
  image.

## RAM and runtime regions `[STATIC][HW]`

- Image window: P1 `0x8C000000..0x8CFFFFFF` (16 MiB).
- Add-in stack: observed SP `0x8D1FFF78`. The current stack is in the P1
  block below an inferred top at `0x8D200000`; the 2 MiB range
  `0x8D000000..0x8D1FFFFF` has been treated as the stack block, but its lower
  boundary is unmeasured. No static stack-limit constant, stack guard word,
  or stack-bound check was found. The words at `0x8C268BBC`/`0x8C268BC0` hold
  `0x8D1FC000`/`0x8D1FFFF8`, but no code reference to those two words was
  located (only the adjacent `0x8C268BCC` scheduler/context table is
  referenced), so they are not established as stack bounds [HW]. Stack
  capacity is not established statically; the stack's lower pages are not a
  general buffer.
- Add-in invocation block: `0x8C7C61B4`.
- Dynamic/global data in the 16 MiB image occupies
  `0x8C5BE000..0x8CDAEFFF`; `0x8CDAF000..0x8CFFFFFF` is zero-filled in the
  image (the framebuffer pixels at `0x8CA00000` are the exception inside the
  preceding range).
- The firmware `0x60000000` window calculation reaches physical `0x10000000`;
  live PMB entries map the full P1/P2 512-MiB ranges to physical
  `0x00000000..0x1FFFFFFF`. P1 `0x8E070000..0x8FFFFFFF` (P2
  `0xAE070000..0xAFFFFFFF`) is the 505-page dictionary pager backing store;
  the `0x8E000600` source used by the memory-backed block copy path
  `0x8C02B384` lies just below it. These upper-SDRAM regions are not free
  memory.

### Large out-of-image buffers and clear routines `[STATIC]`

The 16 MiB snapshot ends at `0x8CFFFFFF`; the following regions are
referenced by firmware but are outside the dump. Boundaries not backed by an
explicit end constant are approximate literal-reference bounds. Absence of a
literal reference is not ownership or freedom.

| Region | Observed role / ownership evidence |
|---|---|
| `0x8D000000..0x8D1FFFFF` | current stack block below inferred top `0x8D200000`; no static limit found |
| `0x8D200000..0x8D29xxxx` | TTS/forms data referenced by TTS and menu paths (approximate end) |
| `0x8D2A0000..0x8D2A94E3` | UI/work buffer |
| `0x8D2A94E4..0x8D2FFFFF` | no direct literal references found; ownership not established |
| `0x8D300000`, `0x8D31C800` | page/data caches and boot/update scratch used by MMC/file paths |
| `0x8D324C00..0x8D326E80` | serial/USB transfer rings |
| `0x8D327000..0x8D35FFFF` | no direct literal references found; ownership not established |
| `0x8D360000..0x8D75FFFF` | shared 4 MiB work buffer; detailed below |
| `0x8D760000..0x8D9FFFFF` | lower reversible-arena head; all-zero in idle state, detailed below |
| `0x8DA00000..0x8DB9A720` | TTS workspace; cleared by `0x8C006A0C`; available only while TTS is idle |
| `0x8DB9A721..0x8DD1FFFF` | lower reversible-arena tail; all-zero in idle state |
| `0x8DE20000` | boot/update scratch (extent not established) |
| `0xD1000000` | boot0/MERAM/update scratch (`0x80000` bytes used by MERAM test) |
| `0x8E000000..0x8E06FFFF` | upper SDRAM below the pager window: `0x8E000600` memory-backed copy source; not free |
| `0x8E070000..0x8FFFFFFF` | 505-page dictionary pager backing store (P2 `0xAE070000`); detailed above |

- `0x8C005D72` zeroes `0x8D360000..0x8D760000` (`0x400000` bytes) via DMAC
  channel 4 using a 32-byte zero block in ILRAM at `0xE5200000`; it clears
  `DMAOR` before and after and polls `CHCR4.TE`, with no interrupt enabled.
- `0x8C006A0C` zeroes `0x8DA00000..0x8DB9A720` the same way; it is called from
  TTS/voice paths around `0x8C006280`/`0x8C0063E6`.
- `0x8C090550` snapshots and restores `0x4000` bytes of RSRAM
  (`0xFD800000..0xFD803FFF`) through `0x8C9E0000` and saves/restores
  `*0xFD803A04`; this is the INRAM/SHRAM check guard, and `0x8C9E0000`
  overlaps the nominal D01 file-buffer range.

### Shared 4 MiB work buffer `0x8D360000..0x8D75FFFF` `[STATIC]`

This is a static shared scratch block, not an allocated buffer: no allocator,
free routine, lease, or ownership flag for it was found. The state words below
track individual users but do not exclude other users.

| Function / state | Access and DMA behavior |
|---|---|
| `0x8C018862` (called from engine reset `0x8C016802`) | initializes capture state at `0x8C603454`: `+0=0`, `+4=0x8D360000` pointer, `+8=0x1FF400` 16-bit-sample capacity |
| `0x8C01802A` (capture start/adjust paths) | clears `2 × capacity` bytes at `0x8D360000` using DMAC channel 4 (`SAR4/DAR4/TCR4/CHCR4` at `0xFE008070..0xFE00807C`, `DMAOR=0xFE008060`), 32-byte auto-request transfers with fixed source `0xE5200000`; sets/clears `DMAOR` |
| `0x8C0189D0`, `0x8C018A3C` | set capture pointer/count fields in `0x8C603454` from rate/duration; count is in 16-bit samples, max `0x1FF400` samples (`0x3FE800` bytes, leaving `0x1800` bytes at the end) |
| `0x8C0180BA`, `0x8C019274` | capture/recording engine paths consume/produce samples through the pointer/count in `0x8C603454` |
| `0x8C005D72` (caller `0x8C006606` case `0x10`, PCM record settings UI) | clears the entire 4 MiB range via DMAC channel 4 and waits `TE`; toggles global `DMAOR` |
| `0x8C04DFF2` (via `0x8C04E106`/`0x8C04E1D2`) | uses up to four `0x52800`-byte slots (`0x14A000` bytes total) starting at `0x8D360000`, indexed by `0x8C60D21C & 3` with related words `0x8C60D214`/`0x8C60D218`; copies through DMAC channel 2 (`0x8C04DEB2`, `FE008040`/`FE008060`) and submits through `0x8C0CCD60` |
| `0x8C07F304`, `0x8C07F548` | factory `ROM DATA OUT`/`IN` use the first `0x100000` bytes as the `0x800`-sector raw chunk buffer |
| `0x8C06FA82`/`0x8C06FBD2`, `0x8C06FCAC` | device/board routines using the full `0x8D360000..0x8D760000` range through `0x8C06F95C`/`0x8C06F488` (DMAC channel 1/`0xFE008030`, `DMARS0=0xFE009000`); `0x8C06FBD2` is called from board init `0x8C04C41A` and `0x8C06FCAC` is referenced from the `0x8C178820` service table at `0x8C178868` |

- No reference to the buffer base was found in the interrupt/event descriptor
  tables; the identified accesses are main-context paths. The audio ISR
  `0x8C06BB68` services the separate audio rings around `0x8C77F000..0x8C793xxx`,
  not this 4 MiB block. DMA completion in the clear routines is polled, not
  interrupt-driven.
- Because the block is shared by capture (`0x8C603454` state), display/frame
  staging (`0x8C60D214..1C`), factory raw dump/restore, and device/board paths,
  and because the DMA clears toggle global `DMAOR`, it is not safe to treat
  any part as application RAM while those paths can run. No OS release signal
  for add-ins was found.

### Reversible RAM arenas `[HW]`

- Lower arena `0x8D760000..0x8DD1FFFF`: `0x5C0000` bytes (5.75 MiB) contiguous
  between the shared 4 MiB buffer (ends at `0x8D760000`) and the OS P2 heap
  base (`0xADD20000` P2 = `0x8DD20000` P1). The entire range reads zero in the
  idle state. Subranges:
  - `0x8D760000..0x8D9FFFFF`: `0x2A0000` bytes (2.625 MiB).
  - `0x8DA00000..0x8DB9A720`: `0x19A720` bytes TTS workspace, available only
    while TTS is idle and separable from the surrounding gap/tail.
  - `0x8DB9A720..0x8DD1FFFF`: `0x1858E0` bytes tail.
  Pattern writes across the arena remain intact while file I/O, asynchronous
  audio, LCDC/2D-DMAC and generated P2 code run; zero-filling restores the
  idle state and normal exit/repeated launches. The TTS workspace must not be
  included while TTS can run; `0x8C006A0C` clears it.
- Upper arena `0x8E070000..0x8FFFFFFF` (31.5 MiB, backing of the dictionary
  pager): a pattern over the first `0x1F50000` bytes (31.3125 MiB) remains
  intact while file I/O, asynchronous audio, LCDC/2D-DMAC and generated P2
  code run, with the last `0x40000` bytes available for I/O/code scratch.
  Reuse requires reconstructing the pager state before exit: clear the table
  and slab, reload every originally resident page through `0x8C09E73E`, and
  restore the original table entries. All 320 resident page hashes and the
  original table contents match after this reconstruction, and normal exit
  and repeated launches succeed. Clearing the table and zeroing the slab
  without reloading the resident pages causes a system reboot after add-in
  exit, so the backing store cannot be left destroyed.

### Read-only RAM page survey `[HW]`

Read-only page survey on XD-G4800 (4 KiB pages, no writes) measured:

- `0x8D760000..0x8D9FFFFF` (including `0x8D800000..0x8D87FFFF`) read as
  all-zero pages.
- `0x8D2AA000..0x8D2FFFFF`, `0x8D327000..0x8D35FFFF` and
  `0x8DA00000..0x8DB9AFFF` read as all-zero pages.
- Stack nonzero pages were confined to four pages near the top
  (`0x8D1F9000..0x8D1FF000`).
- `0x8D360000..0x8D75FFFF` had 73-79 nonzero pages across surveys
  (`0x8D40E000..0x8D5A0000`).
- `0x8DB9B000..0x8DE1FFFF` had 12 nonzero pages near `0x8DD20000`;
  `0x8DE20000..0x8DE2FFFF` was nonzero.
- `0x8E500000..0x8FF7FFFF` was nonzero on 6607-6784 of 6784 pages
  across surveys (first nonzero `0x8E500000`, last nonzero `0x8FF7F000`);
  this range lies inside the dictionary pager backing store described above.
  Its zero pages are non-resident pager backing pages, not free memory.

Zero pages do not establish ownership, no allocator or ownership flag was
found for the unreferenced ranges, and no public syscall exposes general
SDRAM allocation or bulk-buffer ownership. The TTS workspace
(`0x8DA00000..0x8DB9A720`), boot/update scratch (`0x8DE20000`, `0xD1000000`),
MMC/file caches, serial/USB rings, UI work buffer, shared 4 MiB block and
dictionary pager backing store are used by firmware paths and are not free
while those subsystems are active. Cross-model EX-word layouts are referenced
in `07-references.md`.

## Cache, SH-DMAC0 and on-chip RAM observations `[HW][DOC]`

### CPU memory throughput `[HW]`

Measured against the P1 cached/write-through mapping (`C=1`, `WT=1`) and the
P2 non-cacheable mapping (`C=0`) using a 1 MiB buffer in the lower arena
(`0x8D760000`, P2 alias `0xAD760000`), with timer ticks at the 32768 Hz TMU
rate (about 30.5 us per tick):

| Operation on 1 MiB | P1 ticks | P2 ticks |
|---|---:|---:|
| 32-bit copy loop | `0x89F` | `0x16FB` |
| 32-bit copy loop with `pref` 64 words ahead | `0x6F0` | — |
| 32-bit fill loop | `0x4F9` | `0x4F8` |
| `movca.l` fill loop | `0x4F8` | — |

- The P1 copy is about 2.7x faster than the P2 copy; `pref` reduces the P1
  copy time further (about 1.27x over the plain copy). P1/P2 fill and
  `movca.l` fill are effectively equal (`0x4F8..0x4F9`), consistent with
  write buffering / write-through traffic rather than read allocation.
- Smaller runs showed the same ordering: 4 KiB/64 KiB/256 KiB copies
  repeated 64/4/1/1 times had the same P1<PREF<P2 pattern, and fills were
  unchanged between P1/P2. All compared buffers matched (`MIS=0`).

### Store queue / UTLB `[DOC][HW]`

- A read-only scan of the 64 UTLB entries (address array at
  `0xF6000000 + (i << 8)`, data arrays at `0xF7000000`/`0xF7800000`) found
  38 valid entries (`[HW]`) and no entry whose VPN covers `0xE0000000`.
  Under the active MMU, the SH-4A store-queue region `0xE0000000` therefore
  has no translation until an entry covering it is installed.
- Memory-mapped UTLB array accesses must execute from the P1/P2 area
  `[DOC]`; P2-resident read/write helpers with `ICBI` read and updated a
  chosen invalid entry successfully, while P0-area accesses faulted
  `[HW]`. A representative unused entry had address-array value
  `0x74000200`, data-array values `0x0C9D006C` and `0x00003620`; after
  installing and restoring the temporary mapping, the entry was left
  invalid with the same stored values.
- With `AT=1`, the store-queue area `0xE0000000..0xE3FFFFFF` translates
  through a UTLB entry: VPN selects the SQ page, PPN selects the transfer
  destination and the low address bits select SQ0/SQ1 and the 32-byte
  offset `[DOC]`. A temporary 1 MiB page entry mapping virtual
  `0xE0000000` to physical `0x0D700000` (valid and dirty) was installed
  with interrupts masked from a P1/P2-resident path. Writes to
  `0xE0000000..0xE000001F` and `0xE0000020..0xE000003F` filled SQ0 and
  SQ1, and privileged reads at `0xFF001000` and `0xFF001020` returned the
  written patterns (`0x11110000` and `0xAAA10000` at index 0) `[HW]`.
  The entry needs `D=1`; writes with `D=0` raise an initial-page-write
  exception `[DOC]`.
- Issuing `PREF` for `0xE0060000` and `0xE0060020` with that mapping
  transferred both 32-byte queues to physical `0x0D760000`/`0x0D760020`,
  verified through the P2 alias (`0xAD760000`); all 64 bytes matched
  `[HW]`. The transfer destination combines the UTLB PPN with page-offset
  bits from the virtual prefetch address, as described in the SH7724
  manual `[DOC]`.
- Store-queue copy benchmark (32-byte chunks: eight longword stores per
  queue plus one `PREF` to drain it, then a `SYNCO`; the SQ-written
  destination was compared through P2, `MIS=0`):

  | Size | Store queue | P1 cached `pref` copy | P2 uncached `pref` copy | SH-DMAC0 ch1 |
  |---:|---:|---:|---:|---:|
  | 64 KiB | `0x07D` | `0x070` | `0x06F` | `0x162` |
  | 256 KiB | `0x1F0` | `0x1BC` | `0x1BB` | `0x587` |
  | 512 KiB | `0x3E1` | `0x377` | `0x377` | `0xB10` |

  In this eight-store-plus-prefetch form the store-queue path was slightly
  slower than the cached prefetch copy and about 2.8x faster than the
  SH-DMAC0 channel-1 copy. The P1 destination was invalidated with `OCBI`
  before each comparison copy.

### Cached write-back mappings `[HW][DOC]`

- A temporary 64 KiB UTLB page mapped virtual `0x50000000` to physical
  `0x0D800000` with cache enabled and copy-back mode (`C=1`, `WT=0`,
  writable, dirty). Filling physical memory with `0x11223344`, invalidating
  the virtual range, storing `0xA1B2C3D4` at virtual `+0x100` and executing
  `SYNCO` left the P2 physical alias at `0x11223344` (delayed write-back).
  `OCBWB` on that line followed by `SYNCO` made the P2 alias read
  `0xA1B2C3D4`, confirming explicit dirty-line flush behavior `[HW]`.
- A 16 KiB buffer filled and read 32 times through the virtual copy-back
  mapping, a P1 cached alias and a P2 uncached alias gave:

  | Access | Virtual copy-back | P1 cached | P2 uncached |
  |---|---:|---:|---:|
  | 32 x 16 KiB fill | `0x27D` | `0x27C` | `0x9CA` |
  | 32 x 16 KiB read-sum | `0x164` | `0x170` | `0x9CA` |

  The virtual copy-back mapping performed like the P1 cached mapping; P2
  uncached fill was about 3.9x slower and read-sum about 6.8x slower.
  The first and last words of both filled ranges matched after flush, the
  accumulated read checksum was `0x00BA0000`, and both boundary coherence
  checks passed `[HW]`.

### MERAM direct window `[DOC][HW]`

- Public SH7724 documentation places 128 KiB of MERAM at
  `0xE8080000..0xE809FFFF` (ICB control at `0xE8000000`) `[DOC]`.
- A snapshot/write/verify/restore test over the whole `0x20000` bytes at
  `0xE8080000` observed every write ignored: all `0x8000` longwords remained
  unchanged (`BAD=0x8000`) and the hash stayed `0xF3694F6F` before and after
  the attempted pattern writes `[HW]`.
- Setting `PASCR` bit 7 (`0xFF000070`, readback `0x80000080`), issuing
  `synco`, writing word 0 and re-reading returned `0`; the full-window test
  still reported `BAD=0x8000` and unchanged hash, then `PASCR` was restored
  `[HW]`. The direct `0xE8080000` MERAM window is therefore not writable in
  the observed OS/MMU state; access through the ICB/control path was not
  established.

### ILRAM contents `[HW]`

- The full 16 KiB ILRAM window `0xE5200000..0xE5203FFF` read as occupied:
  `0xFF8` of 4096 longwords were nonzero (8 zero words), FNV-style hash
  `0xDCCA0778`. Copying the 16 KiB range read-only to a P3 cached
  destination took `0x1C` ticks. The contents were not modified; the range
  is not free RAM in this runtime state.

### `0xE500E000` 16 KiB window `[HW][DOC]`

- The SH7734 documentation names `0xE500E000..0xE5011FFF` as OLRAM; the
  public SH7724 manual lists no OLRAM block `[DOC]`.
- On XD-G4800 this 16 KiB range responded as read/write RAM: it read
  `0xFF8` nonzero longwords (hash `0xA3D1C919`), accepted a full-window test
  pattern with zero verify errors, and after restoring the saved bytes its
  hash matched `0xA3D1C919` again; the test took `0xFF` ticks `[HW]`.
  Alias relationships to other on-chip memories were not tested, so the
  physical block identity beyond this usable 16 KiB window is not proven.

### SH-DMAC0 memory copies and bus blocking `[HW]`

- Live channel state before the copy tests: channels 0 and 3 held nonzero
  `SAR/DAR/CHCR` state (`CH0: 0xA4CA0034/0x0F560000/0x40004810`,
  `CH3: 0x0CA523E0/0x0CA52800/0x40105402`); channels 1, 2 and 5 read zero;
  channel 4 held stale `SAR=0xE5200000`, `DAR=0x0E000000`, `CHCR=0`;
  `DMAOR=0x0001`, `DMARS0..2=0x00CE/0/0`. Channel 1 was selected after
  confirming all other channels had `DE=0` and `DMAOR & 6 == 0`.
- Channel 1 programmed with physical source/destination addresses, auto
  request, incrementing source/destination, no interrupt, and restored
  after each test. All transfers matched source (`MIS=0`) at 4 KiB,
  64 KiB and 512 KiB for each transfer mode:

| Channel-1 mode | 4 KiB total (setup / wait) | 64 KiB total | 512 KiB total |
|---|---:|---:|---:|
| burst, longword | `0x16` (`0x16`/0) | `0x163` | `0xB11` |
| cycle-steal, longword | `0x19` (0/`0x19`) | `0x196` | `0xCB0` |
| burst, 8-byte | `0x10` (`0x10`/0) | `0x105` | `0x82A` |
| burst, 32-byte | `0x7` (`0x6`/0) | `0x63` | `0x31C` |

- Burst modes return from setup/polling only after completion: setup time
  equals total and the wait phase reads 0 (`TE` already set). Cycle-steal
  returns immediately from programming (`SU=0`), then completes
  asynchronously while polling (`W` equals total). For 512 KiB, the 32-byte
  burst is fastest (`0x31C`), followed by 8-byte burst (`0x82A`),
  cycle-steal longword (`0xCB0`) and burst longword (`0xB11`).
- CPU/bus interaction `[HW]`: a 256 KiB P1 fill alone took `0x13E` ticks.
  When issued immediately after starting a 512 KiB burst longword DMA, the
  same fill measured `0xC4E` ticks, while the DMA transfer itself took
  `0xB11` ticks. The total matches burst duration plus fill time
  (`0xB11 + 0x13E = 0xC4F`, within one tick), indicating the CPU was held
  off the bus during the burst rather than running concurrently at reduced
  bandwidth.

### Factory memory-test routines `[STATIC]`

These are test-menu routines, not public add-in APIs; all are destructive to
the tested region unless noted.

| Routine | Region / behavior |
|---|---|
| `0x8C090550` | INRAM/SHRAM check: tests `0x4000` bytes at `0xFD800000` (byte/word/loop patterns) and restores the RSRAM snapshot from `0x8C9E0000`. |
| `0x8C090828`, `0x8C0924D2` | SDRAM write/read and loop checks over 10 MiB at P2 `0xAD400000..0xADE00000` (`0x8C092392` returns base `0xAD400000`, `0x8C092398` returns size `0xA00000`). |
| `0x8C092842` | SDRAM self-refresh check 2: saves VBR to `0xFD80399C`, sets temporary VBR `0xAC002F00` (`0xAC003000 - 0x100`), manipulates RTC/KEYSC/timer/INTC state, calls blob mode 1 (`FD80369A`, which sets `0xFEC10044` bit 10 and enters standby) or falls back to `STBCR=0` + sleep, then verifies memory and restores state. Does not access SH7724 DBSC `FD000xxx`. |
| `0x8C090D3C` | Routine named as MERAM check: write/read/loop patterns over `0x80000` bytes at `0xD1000000`. That address is the P3 graphics-pool region, not the direct `0xE8080000` MERAM window; the direct window ignored writes in the hardware test above. |

The SDRAM test range aliases P1 `0x8D400000..0x8DE00000`, overlapping the
shared work-buffer region and other runtime areas; these routines are
factory-test-only and destructive.

## Memory controller, self-refresh and memory-path observations `[STATIC][DOC][HW]`

### SH7724 DBSC and the Linux reference sequence `[DOC]`

The commercial SH7724 has a DDR-SDRAM bus state controller (DBSC) at
`H'FD000008..H'FD000060`. The relevant registers are `DBEN` (`+0x10`,
`ACEN` bit 0), `DBCMDCNT` (`+0x14`, `CMD[2:0]`: `010` PALL, `100`
REF), and `DBRFPDN0` (`+0x40`: `ARFEN` bit 16, `PDN` bit 2, `DPDN`
bit 1, `SRFEN` bit 0). `DBCONF` (`+0x20`), `DBTR0..3` (`+0x30..0x3C`),
`DBRFPDN1/2` (`+0x44/+0x48`) and `DBMRCNT` (`+0x60`) configure memory
geometry, timings, refresh and mode-register commands. The DBSC uses a
fixed burst length of 4, sequential burst and CAS latency 3.

The SH7724 hardware manual self-refresh entry sequence is: stop SDRAM
accesses and mask interrupts; clear `DBEN.ACEN`; clear
`DBRFPDN0.ARFEN`; write `DBCMDCNT=010` (PALL); write
`DBCMDCNT=100` (REF); set `DBRFPDN0.SRFEN=1`. Cancellation restores the
configuration/timing registers, toggles `SRFEN` to cancel self-refresh,
enables `DBCKECNT.CKEEN`, waits 400 us, reissues PALL/EMRS/MRS with
burst length 4, issues PALL/REF, re-enables `DBEN.ACEN`, restores
refresh registers and finally sets `DBRFPDN0.ARFEN=1`.

Linux v2.6.32 `arch/sh/kernel/cpu/shmobile/sleep.S` implements the
SH7724 subset of that sequence:

| Phase | Writes |
|---|---|
| Self-refresh entry | `DBEN=0`; `DBRFPDN0=1`; `DBCMDCNT=2`; `DBCMDCNT=4`; `DBRFPDN0=1` |
| Self-refresh exit | `DBRFPDN0=0`; four `nop`s; `DBCMDCNT=2`; `DBCMDCNT=4`; `DBEN=1`; `DBRFPDN0=0x00010000` (`ARFEN`) |

### DY800 firmware does not reference the SH7724 DBSC `[STATIC]`

- The 16 MiB P1 image contains no literal reference to `DBEN`,
  `DBCMDCNT`, `DBRFPDN0` or any other `FD000008..FD000060` DBSC
  register. The only `FD00xxxx` literals are `FD001000` and
  `FD001240` in `0x8C06F26A` and `0x8C06F488`; those functions store
  the two values into RSRAM state words `0xFD803D54/0xFD803D58`
  (alongside `SH-DMAC0` and non-DBSC peripheral setup) and do not
  dereference them as MMIO.
- The relocated RSRAM blob (`0xFD800400..0xFD803993`) contains no
  `FD00xxxx` literal and no DBSC register access.
- No DY800 firmware path for DBSC initialization, self-refresh or
  recovery was found. No DY800 access to `FD000xxx` is documented.

### Firmware access to `FEC10044`/`FEC10048` `[STATIC][DOC]`

The firmware accesses a BSC-style SDRAM control interface at
`FEC10044`/`FEC10048`:

- `0xFD80392A` sets bit 10 (`0x400`) of `0xFEC10044`;
  `0xFD803938` clears it.
- `0xFD80317A` writes `0xFEC10048 = 0xA55A0000` and clears
  `0xFEC10044`, sets `PLLCR.CKOFF` (`0xA4150024` bit 1), and changes
  PFC registers `0xA4050158`/`0xA405010C`.
- `0x8C000F78` in the early image performs the same
  `0xFEC10048=0xA55A0000`, `0xFEC10044=0`, `PLLCR.CKOFF` and PFC
  sequence.

On SH7300/SH7305/SH7211-class BSC parts, `0xFEC10044` is `SDCR` with
bit 10 = `RMODE` (refresh mode: 1 = self-refresh when `RFSH`=1) and
`0xFEC10048` is `RTCSR`. The public SH7724 BSC register table omits
`0xFEC10044..0xFEC10050` and places DDR control in the DBSC instead.
The firmware does not reference the SH7724 DBSC range; the observed
SDRAM-control toggles are `0xFEC10044` bit 10 via `FD80392A`/`FD803938`
and the `0xFEC10048=0xA55A0000`/`0xFEC10044=0` sequence in
`FD80317A` and `0x8C000F78`. The bit semantics of `0xFEC10044` on
DY800 hardware have not been measured by register writes.

#### Factory SDRAM self-refresh test `0x8C092842`

`0x8C092842` performs the following sequence:

1. Saves and clears RTC/KEYSC/TMU/INTC-related registers and saves the
   original `VBR` at `0xFD80399C`; sets temporary `VBR=0xAC002F00`
   and masks interrupts (`SR` BL set).
2. Fills/checks the `10 MiB` SDRAM test window at P2
   `0xAD400000..0xADE00000` (`0x8C092392` returns base, `0x8C092398`
   returns size).
3. If `*0xFD803A04 & 0xFFFF0000 == 0xFD800000`, calls the blob entry
   with mode 1 (`FD80369A`). Otherwise it only writes `STBCR=0` and
   executes `SLEEP` (CPU sleep, not software standby).
4. Restores `VBR`, RTC/KEYSC/TMU/INTC state, clears the test window
   state and checks the pattern after wake.

No DBSC register is touched in this path.

#### Standby and recovery helpers `[STATIC]`

- **`0xFD80369A` (mode-1 entry / self-refresh wrapper):** masks
  interrupts and clears `FPSCR.PR/SZ`, switches to the RSRAM stack via
  `FD801E98(1)`, sets `FEC10044` bit 10 via `FD80392A`, calls
  `FD803614`, clears `FEC10044` bit 10 via `FD803938`, restores the
  caller stack and returns. It changes no PLL/S-clock divider.
- **`0xFD803614` (standby entry):** saves `VBR` at `FD803990` and
  installs a temporary `VBR`; if `FEC10044` bit 10 is set, sets
  `PLLCR.CKOFF`; clears bit 31 of `0xA4150028`; sets `STBCR.STBY=1`,
  clears `RSTBY`, executes `SLEEP` (software standby/context-retaining
  low-power state), then restores `0xA4150028` bit 31, clears
  `PLLCR.CKOFF`, clears `STBCR`, and restores `VBR`.
- **`0xFD8036F4` and `0xFD80384C` (standby/context paths):** both save
  `SR`/`VBR`, configure cache/VBR state, snapshot INTC registers to
  `0xFD803E00` (`FD802D34`), invoke the CPU/FPU/context save-and-sleep
  helper `FD801EDC` (restored at `FD801F30`), and run clock/PFC setup
  through `FD803134`/`FD8031F0`/`FD80317A`. `FD80384C` additionally
  brackets the path with `FD80392A` (set `FEC10044` bit 10) and
  `FD803938` (clear it).
- **`0xFD803134` (clock/power setup):** accesses CPG offsets
  `+0x44` (`A4150044=0x80000000`) and `+0x28` (`A4150028=0x07000000`
  then `0x87000000`, polling bit 31 clear), sets `A4150008=0x157`,
  `A415003C=0x183` and manipulates `PLLCR.PLLE`. Those offsets are not
  in the public SH7724 CPG map (they match SH7305 `SSCGCR`/`PLL2CR`
  addresses).
- **`0xFD80392A` / `0xFD803938`:** read-modify/write
  `0xFEC10044` bit 10; these are the set/clear primitives used around
  the standby paths.
- **`0xFD801FC4` (wake trampoline):** writes `A4520004=0xA507`
  (RWDT key `A5`, `TME=0`, `CKS=111`), sets `SP=0xE52007FC` (top of
  the ILRAM stack area) and jumps through `*0xFD8039AC` (normally
  `FD8033BC`). `FD801EDC` also programs `BAR` (`0xA4150040`) with
  `FD801F30` before `SLEEP`; `FD801F30` restores context, writes the
  same RWDT key/stop value and sets `BAR` to `0xA4800000`.
- **`0x8C04C41A` (main power/resume path):** calls blob mode 0/2/3
  services, and on the state-2 resume branch writes FRQCR
  `0x0F101203` (`IFC=1`, `SFC=1`, `BFC=2`, `P1FC=3`), polls
  `LSTATUS.FRQF`, runs board/device reinitialization steps including a
  `0xA00`-byte copy from `0x8C000000` through the memcpy wrapper, and
  restores FRQCR `0x0F202203`. It has no DBSC access and no general
  clock-switching API.

No syscall or gateway-table entry references these routines. They
read or write private VBR, INTC, cache, stack, MMC and board state.
The non-stock FRQCR value `0x0F101203` is written in the main resume
path `0x8C04C41A` and in RSRAM `0xFD8007B2`. At runtime with interrupts
masked and BFC/P1FC/PLL/BSC unchanged, writing `0x0F101203` read back
exact, cleared `LSTATUS.FRQF`, and set `IFC=1` (`Iphi` 98.304 MHz) and
`SFC=1` (`Sphi` 98.304 MHz from 49.152 MHz). A first short retention
check (16 KiB preloaded uncached read, 4 KiB uncached write/read)
completed with zero mismatches, stock `0x0F202203` was restored, and a
full 256 KiB memory/DMAC/store-queue test completed with zero mismatches
and zero integrity errors.

### SuperHyway arbitration `[DOC][STATIC]`

The SuperHyway packet router exposes priority control registers
`PRPRICR0..10` at `0xFF800028..0xFF800078` and `PRLCKCR` at
`0xFF800018`. Request resource 0 targets the DBSC and resource 1 all
other targets; both select the highest priority value, with full LRU
among equal priorities. Response resources use fixed priority:

`DBG > DMAC0 > DMAC1 > ICB > SH-X2 > RSRAM > HPB > HPB2 > DBSC > BSC > SPU`

Default initiator priority values are: `ICB = 0xF`; `SH-X2 = 0x8`
(or `0xC` when `SR.BL=1`); `2DG = 0x8` for command start / `0x9`
otherwise; `DBG = 0x8`; `DMAC0`, `DMAC1`, `SPU2`, `ATAPI` and `ETHER`
output fixed value `0x0`. `PRPRICR` `PRIEN=10` selects a register
priority `PRI[3:0]` instead of the initiator output (`PRIEN=01`
default, `00` normal, `11` prohibited). No DY800 firmware write to
`PRPRICR`/`PRLCKCR` was found.

### SDRAM burst and bus-contention observations `[DOC][HW]`

- SH7724 DBSC uses fixed burst length 4, sequential burst and CAS
  latency 3; `DBMRCNT` is a mode-register command register, not a
  runtime burst-length knob. A 32-byte SuperHyway request is issued as
  two DDR burst-of-4 commands separated by an idle cycle at 32-bit bus
  width. DY800 firmware does not expose DBSC initialization or timing
  changes.
- For SH-DMAC0, existing hardware measurements show a strong
  dependence on transfer size and mode: for a 512 KiB copy, 32-byte
  burst (`0x31C` ticks) is faster than 8-byte burst (`0x82A`),
  cycle-steal longword (`0xCB0`) and burst longword (`0xB11`), all
  with matching data. A burst transfer blocks concurrent CPU memory
  access for the burst duration (a 256 KiB CPU fill issued during a
  512 KiB burst took `0xC4E` ticks, equal to burst duration plus
  standalone fill). Manual `CHCR.LCKN` in cycle-steal mode releases
  the bus between read and write, but that combination has not been
  measured on DY800.
- Cache and bus measurements on DY800:
  - P1 cached/write-through PMB mapping (`C=1`, `WT=1`) is about 2.7x
    faster than P2 uncached (`C=0`) for a 1 MiB 32-bit copy; `pref`
    64 words ahead improves the P1 copy from `0x89F` to `0x6F0`.
  - A temporary P0/P3 UTLB mapping with `C=1`, `WT=0` (copy-back) gave
    fill/read-sum timing matching or slightly better than P1 cached
    (`0x27D/0x164` vs `0x27C/0x170` per 32 x 16 KiB) and required
    explicit `OCBWB` + `SYNCO` for write-back visibility.
  - Store-queue copies were slightly slower than P1 cached `pref`
    copies (`0x3E1` vs `0x377` ticks for 512 KiB); P2 uncached fills
    were about 3.9x slower and read-sums about 6.8x slower than P1.
  - Cached and uncached aliases of the same data were coherent after
    explicit `OCBWB`/`SYNCO`; without flush a copy-back store remained
    invisible through the P2 alias.

### Measured IFC/SFC memory-path scaling `[HW]`

Three profiles with unchanged PLL/BFC/P1FC/BSC/timings: stock
`0x0F202203` (`IFC=2,SFC=2`), `0x0F102203` (`IFC=1,SFC=2`) and
`0x0F101203` (`IFC=1,SFC=1`). All values are TMU5 ticks at 32768 Hz;
all data checks and copy/SQ/DMAC mismatch counts were zero, and RTC
seconds measured `0x8000` ticks at every profile.

| Workload (256 KiB unless noted) | Stock | IFC=1, SFC=2 | IFC=1, SFC=1 |
|---|---:|---:|---:|
| CPU loop, 1,000,000 iterations | `0x0A94` | `0x054B` | `0x054B` |
| Cached sequential read | `0x142` | `0x107` | `0x0F2` |
| Uncached sequential read | `0x4A5` | `0x450` | `0x38D` |
| Cached sequential write | `0x13E` | `0x13E` | `0x13E` |
| Uncached sequential write | `0x13E` | `0x13E` | `0x13E` |
| Cached copy | `0x227` | `0x212` | `0x203` |
| Uncached copy | `0x5C0` | `0x57D` | `0x4B4` |
| Random uncached loads (4,096) | `0x74` | `0x58` | `0x4D` |
| First-touch line misses (8,192) | `0x119` | `0x0F1` | `0x0DC` |
| Cache hits (4,096, 16 KiB set) | `0x1F` | `0x0F` | `0x0F` |
| SH-DMAC burst longword | `0x588` | `0x588` | `0x49D` |
| SH-DMAC cycle-steal longword | `0x587` | `0x588` | `0x4A4` |
| SH-DMAC burst 8-byte | `0x415` | `0x415` | `0x3A3` |
| SH-DMAC burst 32-byte | `0x18E` | `0x18D` | `0x15A` |
| Store-queue `PREF` copy | `0x1F1` | `0x19E` | `0x187` |

- `IFC=2 -> 1` doubles the CPU loop (`0x0A94 -> 0x054B`); changing
  `SFC=2 -> 1` at `IFC=1` leaves the CPU loop unchanged.
- At `IFC=1`, changing `SFC=2 -> 1` reduces cached/uncached read and copy
  ticks, random/miss latency, all four SH-DMAC modes (12-20%), and the
  store-queue copy (6%); sequential writes remain at `0x13E`.
- Integrity pattern over 384 KiB and short gate checks remained error-free;
  final `FRQCR` returned to `0x0F202203`, BSC/DMAC difference counts were
  zero, and `MSTPCR2` returned to `0xD7DFF78C`.

## Allocators and static tables `[STATIC]`

### File objects `[STATIC]`

- Static table: `0x8C81EEA0..0x8C8218A0` (128 entries × 84 bytes = `0x2A00`).
- File descriptors are 1-based slot indices.
- `0x8C4AA88A`: fd lookup; validates fd 1..128 and matches the first object
  word.
- `0x8C4AA8CE`: object acquisition; scans the 128-entry table, compares mode
  bits, invokes a callback at `entry+20`, reuses a matching entry or
  initializes the first free slot with a 1-based id.
- File open/close paths do not allocate file objects from a general heap.

### K heap `[STATIC]`

- Descriptor table: 8 entries × `0x3C` bytes at `0x8C6B2684..0x8C6B2863`.
- Active descriptor 0:
  - valid = 1
  - pool base `0x8C6AE7C0`
  - pool size `0xFFC` bytes (`0x8C6AE7C0..0x8C6AF7BB`)
  - block size 8 bytes
  - lock/context pointer `0x8C6B2958`
- Heap initializer: `0x8C2A2D9E`; wrapper `0x8C2A34D0`; startup caller
  `0x8C2A02B6` passes pool `0x8C6AE7BC`, size `0x1000`, block size 8.
- Global state fields: `0x8C6B2864`, `0x8C6B2868`, `0x8C6B286C`.
- This is a fixed small kernel heap, not the add-in heap. The add-in
  `libdataplus` `sbrk` region ending at `0x74008000` is a linker/library
  layout, not a proven OS memory limit.

### OS P2 heap allocator `[STATIC][HW]`

- Public entry points used by graphics and UI code:
  - `0x8C0B0CF0(size, unused)` allocates; `size==0` or
    `size>0x7FFFFFFF` returns null. Requested size is rounded to
    `((size-1)&~3)+4` before allocation.
  - `0x8C0B0C48(ptr)` frees a non-null block; it writes 0 to the first
    user word and coalesces with adjacent free-list blocks when the
    addresses touch. It never returns memory to the backing bump
    pointer (the break never shrinks).
- Internal state:
  - `0x8C0B0DD4=0x7FFFFFFF` maximum request guard;
    `0x8C0B0DD8=0x8C6B4228` free-list head pointer;
    `0x8C0B0DDC=0xFFE7FFFF` FPSCR mask; `0x8C0B0DE0=0x8C0B0C48`.
  - `0x8C6B4220` bump break, `0x8C6B4228` free-list head.
  - `0x8C04FAF4` backing allocator adds the block size to the break
    and returns `-1` when it would exceed the literal limit
    `0xADE20000` at `0x8C04FB14`.
  - `0x8C0B0D92` rounds new bump blocks using the multiplier at
    `0x8C1CE3D0` and the divide helper `0x8C0B0024`; it stores
    `size-4` in a 4-byte header immediately before the returned
    pointer (`ptr-4`). The free-list head is a block header storing
    `[0]=size` and `[1]=next`.
  - The same heap supplies the 0x10-byte free-list nodes and 0x14-byte
    allocation records used by the P3 pool allocator (`0x8C171F04` /
    `0x8C171F38`), so pool metadata lives in the P2 heap.
- Hardware-observed behavior `[HW]`:
  - Live `*0x8C1CE3D0=0x400`, limit `0xADE20000`, break
    `0xADD86000`, free head `0xADD20400`, `0x8C6B4224=2`.
  - Requests `0`, `0x80000000` and `0x100000` returned null with the
    break unchanged.
  - 14 requests from 1 through 8192 bytes all succeeded with 4-byte
    alignment and zero read/write errors. Small requests were served
    from existing free-list fragments at 4-byte alignment with headers
    equal to the rounded request (e.g. 1/3/4 -> header 4 at
    `ADD20404`; 7 -> header 8 at `ADD25C04`; 16 -> header `0x10` at
    `ADD2D4A0`; 256 -> header `0x100` at `ADD2E2FC`).
  - New bump blocks consumed `round_up(request,0x400)+0x400` bytes and
    returned 0x400-aligned pointers with 0x400-granular headers: 1023
    bytes -> `ADD86400`, header `0x400`, break delta `0x800`; 4095 ->
    `ADD86C00`, header `0x1000`, delta `0x1400`; 8191 -> `ADD88000`,
    header `0x2000`, delta `0x2400`. Repeating the same size reuses
    the freed block with zero break delta. The sweep moved the break
    from `0xADD86000` to `0xADD8A000`.
  - Free/reuse: freeing a block and reallocating its size returns the
    same address (`RB=1`, `RA=1` for 0x100-byte blocks); blocks that
    were not adjacent in the fragmented heap do not coalesce.
  - A large `0x4B000` request returned `0xADD3B000` (physical
    `0x0DD3B000`) and read/write passed; freeing left the break at
    `0xADD8A000`.
  - Executable-code use `[HW]`: generated big-endian SH-4A code executed
    directly from an OS P2 heap block (for example a `0x40000`-byte block at
    P2 `0xADDD3400`, P1 alias `0x8DDD3400`). Register-argument add, PC-relative
    literal load, load+add, buffer-end and cache-line-crossing functions all
    passed; 4096 patch + sync + call iterations with
    `OCBWB+SYNCO+ICBI` took 579 timer ticks (~4.3 us/iteration) with zero
    mismatches. P2 execution also observed immediate updates with no flush,
    `SYNCO` only, `ICBI` only, and `SYNCO+ICBI`, consistent with non-cached
    P2 instruction fetch; the architectural SMC sequences remain required.
    P1-alias execution (`0x8DDD3400`) also works with the full
    `OCBWB+SYNCO+ICBI` sequence for writes made through either P2 or P1;
    an earlier P1-alias fault occurred without the `SYNCO` barrier.
    P3 pool code execution is not viable under the current non-executable
    EPR mapping (`PTR=0x3670`, EPR `0x36`).
  - Runtime heap capacity state `[HW]`: after reuse/large sweeps with limit
    `0xADE20000`, live state read break `0xADE13400`, remaining bump `0xCC00`,
    free head `0xADD20400`, 10 free blocks, total free `0xD9280` and largest
    free block `0xD8800`. A `0x100000` request failed; one-at-a-time
    alloc/free requests `0x98000`, `0x96000`, `0x95C00`, `0x94000`,
    `0x90000`, `0x80000` and `0x40000` all succeeded and passed first/last
    byte read/write; `0x98000` was the largest observed contiguous allocation.

### R-GPVG work/surface pool `[STATIC][HW]`

- `0x8C023494` initializes a dedicated memory-manager region with
  `0x8C171FC0(base=0xD1000000, size=0xA0000)` before initializing the
  graphics library (`0x8C26C674`). The pool spans
  `0xD1000000..0xD10A0000` in P3; the TLB path above maps P3 identity,
  1-MiB, non-cacheable pages. The pool teardown is reached from
  `0x8C02365C` through `0x8C17200A`.
- Addressing note `[DOC][HW]`: the TLB miss handler `0x8C09E46E`
  creates 1-MiB entries for `0xD0000000..0xD10FFFFF` with `PTEL =
  page | 0x104` and `PTEA = 0x3670`. In the DY800 32-bit physical
  address extended configuration, P3 `0xD1000000` addresses the pool
  as physical `0xD1000000` (identity), not the cleared-top-3-bit 29-bit
  alias `0x11000000`: a pattern written at P3 `0xD1002000` did not
  appear at P2 `0xB1002000` or P1 `0x91002000`, and 2D-DMAC read the
  P3 source at `0xD1000000` correctly while `0x11000000` read other
  memory. The graphics pool is therefore ordinary SDRAM backing, not
  the on-chip 128-Kbyte Media RAM (MERAM). In the SH7724 manual, MERAM
  (section 41) occupies only `0xE8080000..0xE809FFFF` directly, with
  ICB control registers at `0xE8000000`; Linux `sh_mobile_meram`
  addressing mode 1 encodes the associated-module ICB aperture for
  index 17 as `0xD1000000`, but that is not the backing of the
  CPU/2D-DMAC P3 pool. MERAM is also too small for a 480x320 RGB565
  buffer (`0x4B000` bytes > 128 KiB).

- Runtime manager globals: `0x8C6B428C = 0xD1000000` (base),
  `0x8C6B4290 = 0xA0000` (size), `0x8C6B4294` (free-list head) and
  `0x8C6B4298` (allocated-list head). The list heads and allocator
  metadata live in the P2 OS heap (`0xADD2xxxx` in the 16 MiB image), not
  in the P3 data pool. `[HW]` On XD-G4800 the initialized globals read
  `0x8C6B428C=0xD1000000`, `0x8C6B4290=0x000A0000`,
  `0x8C6B4294=0xADD203F0` and `0x8C6B4298=0xADD20C40`;
  `0x8C6B46E4` and `0x8C6B46E8` both read `0`. The latter two are raw
  fields, not established occupancy counters. A runtime allocation of
  `0x800` bytes with `0x20` alignment returned `0` with record pointer
  `0xADD2D5B0`, base `0xD104A380` and span `0x800`; release returned `0`
  and restored the free/allocated list heads to
  `0xADD203F0`/`0xADD20C40`. A runtime surface creation through
  `0x8C27248A` allocated `0x800` bytes from the same pool at `0xD104A380`
  (record pointer `0xADD2D548`) and moved the raw `USED`/`MAX` fields from
  `0`/`0` to `0x800`/`0x800`; after surface destruction `USED` returned to
  `0` while `MAX` remained `0x800` as the peak, and the list heads returned
  to `0xADD203F0`/`0xADD20C40`.
- Direct allocator observations with no user surfaces live `[HW]`:
  requests `0x1000`, `0x4000`, `0x10000`, `0x20000`, `0x30000` and
  `0x40000` succeeded (`32`-byte alignment); for example `0x40000`
  returned base `0xD100AB80`. Requests `0x4B000` and `0x50000` failed
  with `0xFFFFFF06`. The returned bases place the top of the largest
  free block at `0xD104AB80`, so the idle free region is
  `0xD1000000..0xD104AB80` (`0x4AB80` bytes) and the upper `0x55480`
  bytes of the `0xA0000` pool are held by initialized graphics
  allocations. With a 240x160 surface (`0x12C00`) live, requests through
  `0x30000` succeeded and `0x40000` failed; with 240x160 and 320x240
  (`0x25800`) live, requests through `0x10000` succeeded and `0x20000`
  failed. The `0x4B000` backing store required by a 480x320 RGB565
  surface exceeds the largest idle free block.
- Runtime P3 allocator list snapshot `[HW]`: with the 240x160 and 320x240
  observed surfaces live, the free list had `D1000000..D1012780`
  (`0x12780`). The allocated list was `D1012780` (`0x25800`, 320x240
  surface), `D1037F80` (`0x12C00`, 240x160 surface), `D104AB80`
  (`0x1000`), `D104BB80` (`0x1000`), `D104CB80` (`0x31000`, default
  448x224 context target backing), `D107DB80` (`0x4000`), `D1081B80`
  (`0x60`), `D1081BE0` (`0x2420`), `D1084000` (`0xE000`) and `D1092000`
  (`0xE000`). The two `0x1000` blocks at `0xD104AB80..0xD104CB80` are
  separate live allocations, not free space (all words nonzero), and
  form the `0x2000` gap below the default target backing.
- The pseudo source descriptor built by `0x8C271340` (selector 61)
  stores `ptr & 0x5FFFFFFF` in descriptor `+0x1C` (GPU address A) and
  the unmodified pointer in `+0x20` (CPU row base). For P1/P2 aliases
  this maps `0x8Cxxxxxx`/`0xACxxxxxx` to the low `0x0Cxxxxxx` masked
  address; the selector-61 hardware transfer path has not been verified
  to reach app-RAM or LCD memory from the masked address.
- `0x8C17207A(size, alignment, unused, out)` is a top-down first-fit
  allocator over the pool. It scans the free list for a block that can
  hold `size` bytes aligned to `alignment`, takes the aligned start from
  the high end of that block, and splits the free-list node. The accepted
  alignments are powers of two from `1` through `0x8000`. It returns `0`
  on success and writes a 20-byte record through `out`:
  - `+0x00 = base` (aligned address)
  - `+0x04 = span including alignment padding`
  - `+0x08 = base`
  - `+0x0c = base`
  - `+0x10 = base`
  Error returns in the allocator path are `0xFFFFFF03` for `size <= 0` or
  an unsupported alignment, `0xFFFFFF06` when no free block can satisfy
  the request, and `0xFFFFFF04` when the P2 heap cannot allocate an
  internal 16-byte list node or the 20-byte record.
- Additional hardware observations `[HW]`: `0x8C17207A(0x1000,16,0,&out)`
  returned `0xD1011780`, `(0x8000,0x1000)` returned `0xD100A000`, and
  `(0x2000,0x8000)` returned `0xD1010000`, all aligned and read/write
  verified, while `(0x20000,0x1000)` failed with `0xFFFFFF06` when the
  two live surfaces occupied `0x38400` bytes. All frees restored the
  free/alloc list heads (`0xADD203F0`/`0xADD2D4CC`) and `USED/MAX`
  (`0x38400/0x38400`). The direct call needs all four arguments; the
  record pointer is returned through the fourth (`r7`) argument.
- Resource-slot table `[STATIC][HW]`: `0x8C1724C0` initializes two
  16-bit entries at `0x8C6AD900` to `0xFFFF` when `0x8C6B429C==0`,
  sets `0x8C6B429C=1`, and populates a 64-entry table at
  `0x8C6AD904` (20-byte stride containing index/mask-derived words for
  the 64 resource bits) used with the 2-bit slot array and companion
  routines around `0x8C172538..0x8C1726F0`. Live values read
  `0x8C6AD900=0x0020FFFF` and first record words `0,1,0,1,0`. The
  table is a 64-resource tracking structure, not a general memory
  pool.
- `0x8C17224A(record)` frees the allocation by looking up the record's
  `+0x00` base in the allocated list. It returns `0` on success or
  `0xFFFFFF03` if the base is not in that list. It dereferences `record`
  before any null check, so callers pass a non-null validated record.
  Wrappers `0x8C29FB34(size, alignment, ignored, out)` and
  `0x8C29FB60(record)` call alloc/free; the allocator wrapper takes a
  `void **` at `out`, stores the record pointer only on success, and
  returns the same `0`/error code. Its third argument is ignored by the
  allocator (some callers pass a count there). Accessors `0x8C1722F6`,
  `0x8C1722FA`, `0x8C1722FE` and `0x8C172302` return fields `+8`, `+12`,
  `+0`, `+16` respectively. Thus the two address accessors used by bitmap
  descriptors (`0x8C1722F6` and `0x8C1722FE`) always return the same
  base address.
- Neither `0x8C17207A` nor `0x8C17224A` takes a lock, waits on an event,
  masks interrupts or calls an OS service. Their only external calls are
  the non-blocking P2 heap helpers `0x8C0B0CF0` (allocate) and
  `0x8C0B0C48` (free). Actual firmware allocation paths call these
  routines before taking the graphics state locks (`0x8C26DAA2` /
  `0x8C26DB8E`); the pool has no internal synchronization, so callers
  must serialize access so alloc/free do not execute concurrently.
- Pool users include the five graphics pools allocated by `0x8C26D01A`
  (sizes `0xE000` ×2, `0x2404`, `0x54`, `0x4000`), the `0x3080`-byte
  work/template block from `0x8C26D41C`, display-list arenas carved from
  the `0x4000` pool, and bitmap/mask backing storage from `0x8C27248A`.
  Allocation alignment is 32 bytes for surfaces, 64 bytes for the first
  two pools, and 32/64 bytes for work buffers as validated by callers.
  The allocator itself supports 1/2/4/8/16/32/64/128/256/512/1024/2048/
  4096/8192/16384/32768-byte alignments.

### Other runtime data `[STATIC]`

- Audio work buffers: 8 × 8 KiB at P1 `0x8C7830C0..0x8C7930C0` (P2 addresses
  `0xAC7830C0..0xAC7930C0`).
- Module headers:
  - `0x8C60DCC8`: `CASIOPVOS800`
  - `0x8C60DEC8`: `CASIODICS06A`
  - `0x8C60E0C8`: `CASIODICS06B`
  - `0x8C60E2C8`: `CASIODICS06F`
