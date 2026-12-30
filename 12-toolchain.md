# Toolchain, ABI and compiler configuration

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). The target configuration is big-endian SH-4A
> without hardware FPU.

## Confirmed configuration `[HW][DOC]`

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

An add-in compiles and links with explicit SDK pieces:

```sh
sh-elf-gcc -mb -m4a-nofpu -mno-renesas -O2 -ffreestanding -fno-builtin \
  -ffunction-sections -fdata-sections -c source.c -o source.o
sh-elf-gcc -mb -m4a-nofpu -mno-renesas -nostdlib -Wl,--gc-sections \
  -T addin.ld -Wl,-Map,addin.elf.map -o addin.elf \
  addin_crt0.o objects... -Wl,--start-group -lc -lgcc -Wl,--end-group
```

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
