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
    - `0xD0000000..0xD0FFFFFF`: dispatches to `0x8C09E46E`.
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
`0x0E070000..0x0FFFFFFF` (`0x01F90000` bytes). This is a firmware translation
calculation; the actual TLB/PMB state is not independently established by the
16 MiB image.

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
  caller/literal pointer to `0x8C2ADB10` was found in the 16 MiB image. A
  full-image review found no other instruction or routine that accesses
  PMB address/data arrays through another path. Other ILRAM references use
  `0xE5200000..0xE520001F` as a 32-byte zero/pattern scratch source or
  destination for DMAC helpers (DMAC channel 4 registers at
  `0xFE008070..0xFE00807C`), not the PMB table.
- The ILRAM source table is not part of the 16 MiB P1 image. Its initial
  contents are therefore not established by the image, and the loader would
  read it only as initialization data; it is not proof of the current PMB array
  contents. Which outside-image boot code populated it and whether the loader
  was actually executed are likewise not established by the image.

### PMB research update `[STATIC][DOC]`

- A full-image search found no alternative PMB initialization routine:
  `0x8C2ADB10` is the only PMB-array writer in the image, and no caller is
  known for it.
- The public SH7734 manual (`[DOC]`, section 2.7.9) documents the 32-bit
  boot reset state as two valid 512-MiB entries: P1 VPN `0x80` → PPN `0x00`
  with C=1/WT=1, and P2 VPN `0xA0` → PPN `0x00` with C=0; entries 2..15
  have V=0. This is a reset-default description, not a measurement of the
  live DY800 PMB.
- A read-only live PMB probe must execute from privileged P1/P2 code on a
  page whose PMB `C` bit is 0. No current page is independently established
  to satisfy that in the available static/hardware evidence; the P2 alias
  (`0xACxxxxxx` for image addresses `0x8Cxxxxxx`) is only a candidate if the
  reset P2 C=0 entry is still in effect (`[HYP]`). Reading the PMB arrays
  cannot bootstrap that proof without risking a PMB-access exception.
- Therefore no live PMB-array read (which would be read-only, with no PMB
  writes) is claimed here. If hardware work resumes, first establish an
  uncached `C=0` P1/P2 execution page without changing mappings, then read
  `0xF6100000 + i*0x100` and `0xF7100000 + i*0x100` for `i=0..15` and issue
  no PMB writes.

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

### ILRAM probe result `[HW]`

- Two post-boot read-only probes (PMB01/PMB02) passed all entry gates
  (`SR.MD=1`, `PASCR.SE=1`, `MMUCR.AT=1`, `RAMCR.RP=0`) and read
  `0xE5200840..0xE520088F` (PMB02 read all 20 longwords). The values have high
  entropy and decode through the PMB layout as invalid entries: most have
  `V=0` or inconsistent V bits, some have `VPN[31:30] != B'10`, and all have
  reserved bits set. No entry matches the firmware image, stack anchor or
  framebuffer addresses.
- These words are therefore not a valid recovered PMB initialization table;
  they are consistent with overwritten/scratch content in the ILRAM range.
  The actual PMB arrays were not accessed, so the live mapping remains
  unverified by direct register reads; the SH7734 32-bit-boot initial entries
  (P1/P2 512-MiB mappings to physical `0x00000000..0x1FFFFFFF`) are consistent
  with the observed physical anchors (`0x8C000000`/`0x8CA00000` P1 and
  `0xACA00000` P2) if the boot stage left or restored that mapping.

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

- `0x8C03BCF4(base, size, lo, hi)` is a range validator: it requires
  `lo <= base`, `base < hi`, `lo <= base + size` and `base + size < hi`.
  The loader applies it to the TEXT range with limits `0x70000000`..`0x74000000`
  and to the DATA range against a literal limit `0x77FFFFFF` (upper range
  literal at `0x8C03BEA4`).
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
- These are firmware-internal loaders; the actual `0x70000000`/`0x74000000`
  mappings are created lazily by TLB faults, not by static page tables in the
  image.

## RAM and runtime regions `[STATIC][HW]`

- Image window: P1 `0x8C000000..0x8CFFFFFF` (16 MiB).
- Add-in stack: P1 region around `0x8D1FFF78` (outside the 16 MiB image).
- Add-in invocation block: `0x8C7C61B4`.
- Dynamic/global data in the 16 MiB image occupies
  `0x8C5BE000..0x8CDAEFFF`; `0x8CDAF000..0x8CFFFFFF` is zero-filled in the
  image.
- The firmware `0x60000000` window calculation reaches physical `0x10000000`;
  actual PMB mapping beyond the calculated window is not verified.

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

### Other runtime data `[STATIC]`

- Audio work buffers: 8 × 8 KiB at P1 `0x8C7830C0..0x8C7930C0` (P2 addresses
  `0xAC7830C0..0xAC7930C0`).
- Module headers:
  - `0x8C60DCC8`: `CASIOPVOS800`
  - `0x8C60DEC8`: `CASIODICS06A`
  - `0x8C60E0C8`: `CASIODICS06B`
  - `0x8C60E2C8`: `CASIODICS06F`
