# Toolchain, ABI and compiler configuration

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). The baseline target configuration is big-endian
> SH-4A without hardware FPU; a hardware-FPU configuration is also
> supported.

## Soft-float configuration `[HW][DOC]`

Add-ins can be built with unmodified upstream GNU Binutils 2.47,
GCC 16.2.0 (C front end), and newlib 4.6.0.20260123 configured for
`sh-elf`:

- Architecture and ABI flags: `-mb -m4a-nofpu -mno-renesas`.
- Code generation: big-endian SH-4A without FPU instructions; ELF
  `e_flags = 0x11` (`sh4a-nofpu`); preprocessor defines include
  `__BIG_ENDIAN__`, `__SH4A__`, and `__SH4_NOFPU__`.
- Floating point: soft-float helpers from the matching `libgcc`; no
  FPU registers or FPU instructions are used by add-in code.
- Calling convention: standard GCC SH ABI (`-mno-renesas`).
- Runtime libraries: `libgcc` and newlib `libc` built with the same
  architecture and ABI settings as the add-in objects.
- No target-specific compiler option, startup file, linker script or
  runtime library patch is required. CASIO-specific startup, linker
  layout, D01 packaging and syscall wrappers belong to the add-in SDK.
- The legacy `-m3`, `-mrenesas`, and `-mexword` options are not used.
  `-mexword` is only a downstream driver convenience for default
  include/library paths and a project linker-script link spec; explicit
  `-nostdlib`, startup object, linker script, and library arguments
  provide the same link behavior without patching GCC.

Hardware verification used an add-in built with this configuration and
standard ABI. It completed integer, 64-bit, data, inline-assembly,
libc, and soft-float arithmetic checks and issued firmware file and
display syscalls (`0x01`, `0x34`, `0x35`, `0x37`, `0x38`, `0x3D`). `[HW]`

## Hardware FPU configuration `[HW][DOC]`

The DY800 CPU has a working SH-4A FPU: PVR `0x10300B00` (VER `0x30`),
CVR `0x33440400` (FPU present), and entry SR has `FD=0`. With unmodified
upstream GCC `sh-elf`, hard-float add-ins can be built in either of
two precision-default configurations:

| Configuration flags | Default mode | Preprocessor defines | ELF `e_flags` | Startup FPSCR |
|---|---|---|---|---|
| `-mb -m4a-single -mno-renesas` | single precision (`PR=0`) | `__SH4_SINGLE__`, `__SH4A__`, `__SH_FPU_ANY__`, `__SH_FPU_DOUBLE__` | `0x0c` (`sh4a`) | `0x00040000` (`PR=0,DN=1,RM=0`) |
| `-mb -m4a -mno-renesas` | double precision (`PR=1`) | `__SH4__`, `__SH4A__`, `__SH_FPU_ANY__`, `__SH_FPU_DOUBLE__` | `0x0c` (`sh4a`) | `0x000C0000` (`PR=1,DN=1,RM=0`) |

- `-m4a-single` is the recommended default hard-float configuration. It
  matches the firmware's single-precision entry state (`FPSCR.PR=0`) and
  still lets GCC emit `FPCHG` around operations that require the other
  precision mode.
- `-m4a` assumes the program starts in double-precision mode; the
  hard-float startup must set `FPSCR.PR=1` before any C code runs.
- Both configurations generate big-endian SH-4A FPU instructions and use
  the standard GCC SH calling and register ABI (`-mno-renesas`).
- `-m4a-single-only` is not used because it removes double-precision
  support and does not match the double-capable runtime configurations.

The hard-float startup must save the firmware `FPSCR`, `FPUL` and both
16-word FPU register banks using safe 32-bit `FMOV` transfers, establish
the mode default in `FPSCR`, and restore the saved state after `main`
and libc cleanup. Both defaults clear `FR` and `SZ`, set `DN=1`, and
select rounding to nearest (`RM=0`); the firmware's original `FPSCR`
(observed with `RM=1`) is restored on exit. The soft-float startup
(`-m4a-nofpu`) must remain available as the fallback.

## Hardware FPU verification `[HW]`

The same deterministic arithmetic and conversion workload was built
with `-m4a-single`, `-m4a`, and `-m4a-nofpu` using matching runtime
libraries. All three produced identical results:

- single-precision arithmetic hash `0xEA69E8F7`
- double-precision arithmetic hash `0x56830641`
- conversion hash `0x050DD88A`
- first single value `0x3FBC7564`
- first double value `0x400C6A63E7B72170`

Raw instructions were verified directly on hardware:

| Instruction | Test | Observed result |
|---|---|---|
| `FMAC FR0,FR1,FR2` | `2 * 3 + 4` | `10.0` (`0x41200000`) in `FR2` |
| `FIPR FV4,FV8` | `{1,2,3,4}` · `{5,6,7,8}` | `70.0` (`0x428C0000`) in `FR11`; `FR8..FR10` retained `5,6,7` |
| `FTRV XMTRX,FV0` | matrix `1..16`, vector `{1,2,3,4}` | `{90,100,110,120}` (`0x42B40000`, `0x42C80000`, `0x42DC0000`, `0x42F00000`) |
| `FSCA FPUL,DR0` | `FPUL=0` and `FPUL=0x4000` | `(sin,cos)` = `(0,1)` and `(1,0)` |
| `FSRRA FR0` | `1/sqrt(4.0)` | `0.5` (`0x3F000000`) |
| `FPCHG`/`FRCHG`/`FSCHG` | toggling `PR`/`FR`/`SZ` | `0x00040000` -> `0x000C0000` / `0x00240000` / `0x00140000` and back |
| Single `FABS`, `FNEG`, `FSQRT`, `FCMP` | sign/root/compare cases | expected bit patterns and comparison flags |
| Double `FABS`, `FNEG`, `FSQRT` | `-4.0`, `3.5`, `9.0` | `0x40100000:00000000`, `0xC00C0000:00000000`, `0x40080000:00000000` |

FPU mode details confirmed from the manuals and hardware:

- `FR0..FR15` are 16x32-bit registers in the selected bank; `FRCHG`
  swaps the active bank with the background `XF0..XF15` bank.
- `FPSCR.PR=0` selects single-precision arithmetic; `PR=1` selects
  double-precision arithmetic in `DR` pairs. `FPSCR.SZ=1` selects
  64-bit `FMOV` pair transfers; `SZ=1` with `PR=1` is reserved.
- For big-endian double transfers with `PR=1, SZ=0`, GCC uses two
  32-bit `FMOV` transfers into/from the `DR` register pair.
- `FPUL` is the 32-bit CPU/FPU transfer register used by `LDS`/`STS`,
  conversions and `FSCA`.
- `FIPR`, `FTRV`, `FSCA`, `FSRRA`, `FMAC`, `FLDI0` and `FLDI1` are
  single-precision (`PR=0`) operations.
- `FPCHG`, `FSCA` and `FSRRA` are SH-4A additions and are present on
  this PVR/CVR.

### Hardware FPU benchmark `[HW]`

Fixed workloads with identical output hashes across all three builds
(`-ffp-contract=off`; timer channel 5, nominal 32768 ticks/s):

| Workload | Iterations | Soft `-m4a-nofpu` | Hard `-m4a-single` | Hard `-m4a` | Output hash |
|---|---:|---:|---:|---:|---|
| single add/mul mix | 32768 | 9166 ticks | 355 ticks | 355 ticks | `0x45FFF036` |
| double add/mul mix | 8192 | 3524 ticks | 194 ticks | 194 ticks | `0x17C2E90E` |
| single divide mix | 8192 | 1622 ticks | 116 ticks | 117 ticks | `0x452EC8C3` |
| double divide mix | 2048 | 688 ticks | 69 ticks | 70 ticks | `0x4DC04488` |

Hard-float speedups over soft-float in these workloads are about
25.8x for single add/mul, 18.2x for double add/mul, 14.0x for single
divide, and 9.9x for double divide. The two hard-float default modes
measured within one timer tick of each other on these loops.

## Upstream build procedure `[DOC]`

Build binutils, GCC, `libgcc`, and newlib with a single `sh-elf`
prefix. The source trees are the unmodified upstream release tarballs.
Using a separate build directory for each package:

```sh
PREFIX=/path/to/sh-elf-toolchain

# GNU Binutils 2.47
../binutils-2.47/configure \
  --target=sh-elf --prefix="$PREFIX" \
  --disable-nls --disable-shared --disable-werror \
  --enable-plugins --enable-lto --with-gnu-as --with-gnu-ld \
  --with-gcc --disable-dependency-tracking
make -j"$(nproc)"
make install

# GCC 16.2.0; C front end and target libraries only
CFLAGS_FOR_TARGET="-mb -m4a-nofpu -mno-renesas -O2" \
LDFLAGS_FOR_TARGET="" \
../gcc-16.2.0/configure \
  --target=sh-elf --prefix="$PREFIX" \
  --enable-languages=c --enable-lto \
  --with-gnu-as --with-gnu-ld --with-newlib --without-headers \
  --enable-threads=single --disable-shared --disable-multilib \
  --disable-nls --disable-win32-registry --disable-libstdcxx-pch \
  --disable-dependency-tracking \
  --with-gmp=/usr --with-mpfr=/usr --with-mpc=/usr
make -j"$(nproc)" all-gcc
make install-gcc
make -j"$(nproc)" all-target-libgcc
make install-target-libgcc

# newlib 4.6.0.20260123
PATH="$PREFIX/bin:$PATH" \
CC_FOR_TARGET="$PREFIX/bin/sh-elf-gcc" \
CFLAGS_FOR_TARGET="-mb -m4a-nofpu -mno-renesas -O2" \
LDFLAGS_FOR_TARGET="" \
../newlib-4.6.0.20260123/configure \
  --target=sh-elf --prefix="$PREFIX" \
  --disable-newlib-supplied-syscalls --disable-multilib
PATH="$PREFIX/bin:$PATH" make -j"$(nproc)" all-target-newlib
PATH="$PREFIX/bin:$PATH" make install-target-newlib
```

`CFLAGS_FOR_TARGET` must be set at GCC configure time; changing it only
for a top-level `make` does not rebuild `libgcc` with the target flags.
For SH, newlib selects a generic syscall directory by default;
`--disable-newlib-supplied-syscalls` prevents linking newlib's SH
`trapa #34` syscall stubs, since DY800 firmware uses the syscall
dispatcher at `0x8C5381C4`.

For hard-float add-ins, build matching `libgcc`, newlib `libc`/`libm`,
and startup objects with the same architecture, ABI, and FPU-mode flags.
For `-m4a-single`, use `CFLAGS_FOR_TARGET="-mb -m4a-single -mno-renesas -O2"`;
for `-m4a`, use `CFLAGS_FOR_TARGET="-mb -m4a -mno-renesas -O2"`. Keep the
resulting archives per mode (`-m4a-single`, `-m4a`, and the soft-float
baseline) and link an add-in against the matching set; do not mix objects
or runtime libraries built for different FPU modes.

An add-in compiles and links with explicit SDK pieces:

```sh
sh-elf-gcc -mb -m4a-nofpu -mno-renesas -O2 -ffreestanding -fno-builtin \
  -ffunction-sections -fdata-sections -c source.c -o source.o
sh-elf-gcc -mb -m4a-nofpu -mno-renesas -nostdlib -Wl,--gc-sections \
  -T addin.ld -Wl,-Map,addin.elf.map -o addin.elf \
  addin_crt0.o objects... -Wl,--start-group -lc -lgcc -Wl,--end-group
```

For hard-float, substitute `-m4a-single` (or `-m4a`) in the compile,
assembly, and link commands, link against the matching runtime archives,
and use the FPU-state-preserving startup object instead of the
soft-float startup.

The linker script starts executable code at `0x70000080` and RAM at
`0x7400004C`, defines `_stext`, `_etext`, `_sdata`, `_edata`, `_sbss`,
and `_ebss`, and aligns `_etext` to 4 bytes before the initialized-data
load address in ROM. Startup code copies `.data` from `_etext` to
`_sdata`, zeroes `.bss`, and calls `main` with the invocation block in
`r4`. D01 packaging adds the 128-byte `CASIODICPLUGIN10` header and
stores TEXT followed by DATA with the TEXT/DATA bases `0x70000000` and
`0x74000000` and DATA length `0x00008000`; the name field is truncated
to 6 ASCII characters.

## SH calling convention and firmware boundaries `[DOC][HW]`

Upstream GCC for `sh-elf` defaults to the standard SH calling
convention; `-mno-renesas` makes that choice explicit. For interfaces
using 32-bit integer or pointer arguments and returns, the standard
and Renesas conventions use the same argument registers `r4..r7`,
stack argument slots, and return register `r0`. Verified DY800
syscalls use only these scalar interfaces and work with the standard
ABI. `[HW]`

The two conventions are not interchangeable for every C type under
`-m4a-nofpu`:

| Interface type | Compatibility with firmwares Renesas ABI | Handling |
|---|---|---|
| 32-bit integer, pointer, 64-bit integer | Compatible register/stack assignment | Declare normally |
| `float` scalar | Compatible soft-float scalar passing | Declare normally |
| `char` / `short` parameters and returns | Extension rules differ between caller and callee | Mark boundary `__attribute__((renesas))` |
| `double` parameter under `-m4a-nofpu` | Standard passes in general registers; Renesas passes in memory | Mark boundary `__attribute__((renesas))` |
| `struct` / `union` by value or return | Standard uses register/`r2` result passing; Renesas uses memory | Mark boundary `__attribute__((renesas))`; mark struct type if it uses bitfields |

`__attribute__((renesas))` is an upstream SH function/struct
attribute and can be applied to a firmware function declaration (and,
where needed, to a struct definition) without enabling Renesas ABI for
the rest of the add-in. The Renesas struct attribute also selects the
Renesas bitfield layout, which can change field offsets and object
size compared with the standard layout. Use the standard convention
for all add-in code and runtime libraries, and use the per-boundary
attribute only when a firmware prototype requires the Renesas ABI.

Under hard-float (`-m4a-single` or `-m4a`), the standard SH ABI passes
`float` and `double` scalar arguments and results in FPU registers and
`DR` pairs rather than general registers. The soft-float compatibility
rows above therefore do not apply to functions that exchange floating
types with firmware. Keep firmware calls on integer/pointer interfaces
where possible; any firmware prototype using floating-point arguments,
results, or aggregates crossing the boundary must be treated as an
explicit ABI boundary and checked separately. No floating-point firmware
function boundary has been hardware-validated.

## FPU state across firmware boundaries `[STATIC][HW]`

- Firmware exception handlers at `0x8C0B2908` and `0x8C0B2C08` save and
  restore `FPSCR` (`sts.l fpscr`/`lds.l fpscr`, via the epilogue at
  `0x8C0B2E92`) along with `SSR`, `SPC`, `PR` and the banked integer
  registers. They do not save or restore the 16-word FPU register banks
  `FR0..FR15`/`XF0..XF15`. `[STATIC]`
- Multiple firmware file, display, audio, and memory service paths save
  the caller `FPSCR`, mask it with `0xFFE7FFFF` (clearing `PR` and `SZ`)
  during internal work, and restore the original value afterward; they
  do not enumerate FPU bank registers. `[STATIC]`
- At add-in entry, firmware enables the FPU (`SR.FD=0`); observed entry
  `FPSCR` was `0x00040001` (`FR=0,SZ=0,PR=0,DN=1,RM=1`) and `FPUL` was
  `0x00004000`. These are runtime values, not guaranteed constants;
  hard-float startup must save whatever state is present. `[HW]`
- With a patterned `FPSCR=0x00040000`, `FPUL=0xA5A5A5A5`, and distinct
  values in both 16-word FPU banks, a firmware file open/close call
  completed and left `FPSCR`, `FPUL`, and both banks bit-identical. An
  interrupt-enabled spin of `0x400000` loop iterations likewise left
  all patterned FPU state unchanged in both `-m4a-single` and `-m4a`
  builds. `[HW]`
- Because the exception-handler path does not save the FPU register
  banks, hard-float add-ins should save and restore `FPSCR`, `FPUL`,
  and both `FR` banks around any call into firmware or library code
  that may execute FPU instructions or change `FPSCR`; the startup
  state save/restore protects the firmware context at add-in entry and
  exit. `[HW][STATIC]`
