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
| PTEA | `0xFF000034` | page table entry assistance register in some SH-4A documentation; use on DY800 is not confirmed |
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
- `0x8C09E40A` / `0x8C09E440`: write `PTEH`/`PTEL`, write `0xFF000034` with
  values `0x3620`, `0x2D20`, or `0x2440`, then execute `ldtlb`.
  `0xFF000034` is identified as PTEA in some SH-4A documentation; its exact
  role in the DY800 MMU sequence has not been confirmed `[HYP]`.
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

- `0x8C2ADB10` loops over 10 entries (`i=0..9`, stride `0x100`).
- It reads 10 `(address_value, data_value)` dword pairs from ILRAM
  `0xE5200840` (`i*8` and `i*8+4`).
- It writes the first dword to `0xF6100000 + i*0x100` and the second to
  `0xF7100000 + i*0x100`.
- The ILRAM source table is not part of the 16 MiB P1 image, so the actual PMB
  entries and full physical RAM capacity are not established by the image.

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
