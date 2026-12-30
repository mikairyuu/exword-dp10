# Add-in ABI and OS interface

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses and syscall/table offsets are specific to
> this firmware version.

## `.d01` container layout `[HW][STATIC][DOC]`

- File header: 128 bytes.
- Windows:
  - TEXT base `0x70000000`; header occupies `0x70000000..0x7000007F`,
    executable image starts at `0x70000080`.
  - DATA base `0x74000000`; the first `0x4C` bytes are reserved, with
    `*(uint32_t *)0x74000000` storing the OS syscall dispatcher address.
  - Default linker DATA window is `0x00008000` bytes (`0x74000000..0x74007FFF`);
    the header `+0x34` field holds `0x00008000` in built images, but loader
    `0x8C03BD0E` does not read it.

Header fields:

| Offset | Size | Contents |
|---:|---:|---|
| `+0x00` | 16 | magic `CASIODICPLUGIN10` |
| `+0x10` | — | module name (up to 6 characters from build `-m`) |
| `+0x20` | 4 | observed bytes `01 00 00 00`; loader requires the 16-bit word at `+0x22` to be zero |
| `+0x28` | 4 | ASCII `L000` |
| `+0x2C` | 4 | u32 TEXT base `0x70000000` (big-endian in built images); loader uses this field |
| `+0x30` | 4 | u32 DATA base `0x74000000` (big-endian in built images); loader uses this field |
| `+0x34` | 4 | u32 DATA length `0x00008000` (big-endian in built images); not read by loader `0x8C03BD0E` |

- The default linker layout places `.text` at `0x70000080`, `.data` at
  `0x7400004C`, and `.bss` after `.data`. Linker limits are ROM
  `0x70000080` length `0x1FF80` (ends `0x70020000`) and RAM `0x7400004C`
  length `0x7FB4` (ends `0x74008000`).
- Loader base selection and range checks (`0x8C03BD0E` / `0x8C03BCF4`):
  header bases at `+0x2C`/`+0x30` replace zero values with
  `0x70000000`/`0x74000000`; sizes come from load arguments, not header
  `+0x34`. The validator requires `lo <= base`, `base < hi`,
  `lo <= base + size` and `base + size < hi`. TEXT is checked against
  `[0x70000000, 0x74000000)`; DATA is checked against a literal upper limit
  `0x77FFFFFF`. Thus the validator itself admits large TEXT/DATA bases, but
  the standard loader state observed in the image uses TEXT
  `0x70000000..0x7001FFFF` (`0x20000` bytes), DATA
  `0x74000000..0x74007FFF` (`0x8000` bytes), TEXT backing `0x8C9D8000`, and
  DATA backing `0x8C9D0000` (`0x8C61F6F8..0x8C61F70C`) `[STATIC]`.
- Loader backing buffers are fixed in the image: the D01 file buffer at
  `0x8C9D8000` has a nominal `0x20000`-byte span but overlaps OS scratch at
  `0x8C9E0000..`; the conservative overlap-free file limit is `0x8000` bytes,
  and DATA backing `0x8C9D0000` is `0x8000` bytes. No public add-in call
  relocates or enlarges either backing buffer. The TLB fault handler maps
  TEXT pages from the file-backing pointer with offset mask `0x01FFE000`
  and DATA pages from the DATA-backing pointer with mask `0x001FE000`;
  addresses outside the loader-recorded `[base, end)` ranges are not mapped
  by this path.
- Public `elf2d01` build tooling warns when TEXT + DATA exceeds `0x20000` or
  BSS + DATA exceeds `0x8000`; Dataplux cross-model documentation reports
  hardware boot tests only for `.d01` images under 16 KiB and does not
  establish larger load behavior (`07-references.md`).
- Initialized `.data` is stored in the add-in image and copied from `_etext`
  to the DATA window by the add-in CRT0 (`__copy_data`), which also zeroes
  `.bss`; the loader does not initialize `.data` or `.bss`.
- Add-in `sbrk` in libdataplus additionally caps the heap at `0x74008000`;
  this is a library convention, not an independently enforced OS limit.
- Practical limit consequence: standard D01 loading gives `0x20000` bytes of
  TEXT and `0x8000` bytes of DATA backed by the fixed buffers above. Exceeding
  those sizes cannot be done safely by changing header bases alone: the load
  size arguments and backing buffers remain the ones used by the launcher,
  and no supported add-in API changes loader state, TLB mappings, or the
  backing-buffer layout. Keeping code/data within the standard windows and
  placing large data buffers in a separately validated P1 RAM region is the
  only non-loader-modifying route currently identified; P1 RAM ownership is
  unestablished (`03-memory-mmu.md`).
- Add-in package metadata consists of `diction.htm`, `infodp3.htm` through
  `infodp15.htm`, `infogt3.htm` through `infogt15.htm`, empty `fileinfo.cji`,
  and one `<name>.d01`. `infogt*.htm` references the add-in payload with
  `addin="ON,<name>.d01"`. Keep `<name>` to 8.3-compatible length
  (≤8 characters before `.d01`); longer names have been observed to exit
  immediately `[HW]`; the exact device-side check is not documented.

## Entry, exit and runtime state `[HW]`

- Entry point is called with the invocation block pointer in `r4`.
- Invocation block word 0 selects the invocation type:
  - `1`: initialization call; return `-1`.
  - `2`: normal invocation.
- Normal completion returns `-2`. Other return values can cause relaunch or
  hang.
- At add-in entry:
  - `SR = 0x40000100`: privileged mode, interrupts enabled, FPU enabled
    (`FD=0`).
  - Observed FPU state: `FPSCR = 0x00040001` (`FR=0`, `SZ=0`, `PR=0`,
    `DN=1`, `RM=1`) and `FPUL = 0x00004000`; these are runtime values,
    not guaranteed constants.
  - `SP` is in the P1 stack region (`0x8D1FFF78` during normal invocation).
  - Invocation block resides at `0x8C7C61B4`.
  - Dispatcher pointer at `0x74000000` resolves to `0x8C5381C4`.
- Files in the `drv0` root with the `.bin` extension are interpreted by the
  OS as update packages.

## Calling convention `[DOC][HW]`

- Add-in code can use the standard GCC SH calling convention
  (`-mno-renesas`) with `-mb -m4a-nofpu`; scalar 32-bit integer and pointer
  syscall arguments/result match the firmware convention. Verified syscalls
  with integer/pointer signatures work from standard-ABI add-in code.
- Firmware boundaries using by-value aggregates, narrow `char`/`short`
  parameters/returns, or `double` parameters under `-m4a-nofpu` use
  `__attribute__((renesas))`; struct types using Renesas bitfield layout also
  carry that attribute.
- Hard-float add-ins (`-m4a-single` or `-m4a`) pass `float`/`double` scalar
  arguments and results in FPU registers/`DR` pairs rather than general
  registers. Keep firmware calls on integer/pointer interfaces; no
  floating-point firmware function boundary has been hardware-validated.
- Hard-float startup must save and restore `FPSCR`, `FPUL`, and both FPU
  register banks and set the mode-appropriate default `FPSCR`; details,
  capabilities and benchmarks are in `12-toolchain.md`.

## D01 loader entry points `[STATIC]`

The internal P1 gateway stub `0x8C0040A0` uses table `0x8C17EB8C` with six
entries:

| Entry | Address | Observed role |
|---:|---|---|
| 0 | `0x8C03BE16` | load/validate D01 file (header checks, section checks, loader-state setup) |
| 1 | `0x8C03BE12` | returns 0 |
| 2 | `0x8C03C110` | clear loader state and invalidate `0x70000000..0x80000000` TLB range |
| 3 | `0x8C03C160` | file/header load path |
| 4 | `0x8C03C362` | invocation-state setup and launch path |
| 5 | `0x8C06D0B8` | helper entry |

Header validation performed by `0x8C03BDE4` (called from the load path):

- first 16 bytes must equal `CASIODICPLUGIN10`;
- a 16-bit check at header `+0x22` must be zero.

Other observed loader facts:

- Text/data base fields at header `+0x2C` / `+0x30` are replaced by
  `0x70000000` / `0x74000000` when zero; `0x8C03BD0E` writes the resulting
  window bounds and backing pointers into the loader-state globals listed in
  `03-memory-mmu.md`.
- The loader searches for the strings `sys0` and `data` with helper
  `0x8C032F40` during the load path.
- `0x8C03C160` calls `0x8C0B027C` (a small-size `memcpy` dispatch helper) with
  length `0x80`, transferring the 128-byte header.
- Launcher buffers: file contents are placed at `0x8C9D8000` with a nominal
  maximum of `0x20000` bytes (`0x8C9D8000..0x8C9F7FFF`); DATA backing is
  `0x8C9D0000` with `0x8000` bytes. The nominal file buffer overlaps OS
  scratch/working references at `0x8C9E0000..0x8C9F1174` (for example the
  `akmcmd.txt` parse buffer at `0x8C9F10A8` and count at `0x8C9F1170`).
  Without an established mutual-exclusion guarantee, the conservative
  overlap-free add-in file limit is `0x8000` bytes
  (`0x8C9D8000..0x8C9DFFFF`).
- Add-in pages are mapped lazily by the TLB-miss dispatcher at `0x8C09E9CA`
  rather than by static page tables in the image (see `03-memory-mmu.md`).

These entries are internal P1 gateways; the public add-in interface remains
the dispatcher in `0x74000000`.

## Syscall dispatcher `[STATIC][HW]`

`0x8C5381C4` implements the public syscall entry:

```asm
mov.l  @(0x0c,pc), r2   ; literal = 0x8C5B6DC0
shll2  r0
mov.l  @(r0,r2), r0
jmp    @r0
nop
```

- `r0` selects the syscall; arguments are passed in `r4..r7`; result is
  returned in `r0`.
- The dispatcher does not bounds-check `r0`.
- Targets return to the caller's `PR` because dispatch uses `jmp @r0`.
- Syscall table: `0x8C5B6DC0`, 586 unique 32-bit entries (`0x00..0x249`),
  `0x928` bytes, ending at `0x8C5B76E8`. Entry addresses fall in
  `0x8C40717E..0x8C55BFFE`.
- Add-in code obtains the dispatcher through `*(0x74000000)`, not a hardcoded
  address.
- The full resolved syscall address index and verified named entries are in
  `09-syscall-table.md`.

### Verified syscalls `[HW][STATIC]`

| Number | Interface | Observed behavior |
|---:|---|---|
| `0x01` | screen refresh | `r4=-48`, `r5=0`, `r6=528`, `r7=320` refreshes the 528×320 panel |
| `0x34` | `sys_create(path, mode)` | returns 0 on success; fails if path exists; `mode=1` = file, `mode=5` = directory |
| `0x37` | `sys_open(path, accmode)` | `accmode=1` read, `2` write; returns file descriptor or negative |
| `0x38` | `sys_close(fd)` | closes descriptor |
| `0x3C` | `sys_read(fd, buf, len)` | returns bytes read |
| `0x3D` | `sys_write(fd, buf, len)` | returns bytes written |
| `0x67` | `sys_strlen(const char *)` | returns string length |

- Native path syntax uses `\\drv0\name`. In USB Library mode `drv0` is
  `\_INTERNAL_00\`.
- Static target resolution for the file API:
  - `0x34` → `0x8C4AA120`
  - `0x37` → `0x8C4AA1B8`
  - `0x38` → `0x8C4AA346`
  - `0x3A` → `0x8C4AA4F8`
  - `0x3C` → `0x8C4AA5F0`
  - `0x3D` → `0x8C4AA70A`
- `0x3A` (`get_filesize`) is present in the table; its runtime behavior is
  not documented here.

## Internal P1 gateway stubs `[STATIC]`

- 17 stubs occupy `0x8C004000..0x8C00410F`, one every 16 bytes.
- Stub format:

  ```asm
  mov.l  <table>, r2
  shll2  r0
  mov.l  @(r0,r2), r0
  jmp    @r0
  nop
  ```

- Stubs are internal P1 dispatch gates with no bounds metadata; all 17
  tables have been resolved to in-image rodata and code targets. The
  logical table total is 546 entries (`10-rsram-services.md`).
- Stub assignment is through the RSRAM service-slot table
  `0xFD800320..0xFD800364`, initialized by `0x8C01C154`; it has 18 words,
  with slot `0xFD80034C` left unset. Slot order is not the same as stub
  order (for example, stub `0x8C004020` is slot `0xFD800320`, and
  `0x8C004010` is slot `0xFD800324`).
- Table for stub `0x8C004010`: `0x8C175D14`; its seven entries form the
  system-sound/volume control interface documented in `05-audio.md`.
- Table lengths must stop at adjacent data/tables: `0x8C17EB3C` has 20
  entries and is followed by the separate 6-entry D01-loader table
  `0x8C17EB8C`; `0x8C1CCBA0` has 6 code targets followed by four
  exception-message string pointers.
- Other gateways dispatch to display/UI/LCDC, file API, drive access,
  font/text rendering, image codecs, USB host, board/battery utilities and
  middleware routines; per-slot roles and complete mappings are in
  `10-rsram-services.md`.

## Exception and interrupt entry `[STATIC][DOC]`

- `VBR` in firmware: `0x8C0B2808`.
- General handlers at `0x8C0B2908` and `0x8C0B2C08` save `SSR`, `SPC`,
  `FPSCR`, `PR` and banked integer registers, and restore them through the
  epilogue at `0x8C0B2E92`; they do not save or restore the FPU register
  banks `FR0..FR15`/`XF0..XF15`. They read `TRA` (`0xFF000020`) and
  `EXPEVT` (`0xFF000024`), handle exception code `0x160` (`TRAPA`) by using
  `TRA` as an index, adjust `SPC`/`SSR`, and return via `RTE`. `[STATIC]`
- Multiple firmware file, display, audio and memory service paths save the
  caller `FPSCR`, mask it with `0xFFE7FFFF` (clearing `PR` and `SZ`) during
  internal work, and restore the original value afterward. `[STATIC]`
- Hardware tests with patterned `FPSCR`, `FPUL`, and both FPU banks observed
  bit-identical state after a firmware file open/close call and across an
  interrupt-enabled spin in both hard-float configurations; because the
  interrupt path does not save the FPU banks, add-ins should save/restore
  full FPU state around firmware calls that may use FPU instructions. See
  `12-toolchain.md`. `[HW][STATIC]`
