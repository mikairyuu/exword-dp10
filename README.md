# CASIO EX-word XD-G4800 (DATAPLUS 10 / DY800) architecture notes

Technical reference for the hardware and firmware architecture of the
CASIO EX-word XD-G4800, DATAPLUS 10 platform, firmware family **DY800**.

The notes cover static architecture and observed runtime interfaces: SoC
core and clocks, memory translation, add-in ABI, OS dispatch tables, storage,
audio, graphics/LCDC/R-GPVG, and firmware image layout. Values are
hexadecimal (`0x...`) and addresses are virtual unless marked physical.

## Version scope

Unless stated otherwise, all addresses, function offsets, register tables and
runtime observations refer to:

- device: CASIO EX-word XD-G4800 (DATAPLUS 10)
- firmware family: DY800
- BIOS: 01.00 (2016-12-09)
- OS: 01.00 (2016-12-16)

Other firmware versions and other DATAPLUS 10 models can use different code
addresses, table locations and service implementations.

## Evidence labels

- `[HW]` — experimentally observed on XD-G4800 hardware or runtime.
- `[STATIC]` — derived from static analysis/disassembly of the DY800 P1 RAM
  image or its data structures.
- `[DOC]` — taken from Renesas/SH documentation or public platform
  documentation.
- `[SDK]` — public Renesas SH7268/SH7269 RGA/RGAH SDK materials, not DY800
  firmware.

Section headings and individual statements carry these labels. The notes
contain observed and statically established architecture information;
every entry states what is observed or derived. Cross-model
documentation is marked `[DOC]` and is not presented as a measurement of
XD-G4800.

## Contents

1. [`01-hardware.md`](01-hardware.md) — device identity, CPU/core, clocks
   and CPG decode, display/framebuffer alias, keyboard, touch panel,
   timers/RTC, power management, peripheral map, interrupt sources.
2. [`02-addin-abi.md`](02-addin-abi.md) — `.d01` format, entry/exit contract,
   data/text windows, loader buffers and size limits, syscall dispatcher,
   verified syscalls, gateway stubs, exception entry.
3. [`03-memory-mmu.md`](03-memory-mmu.md) — address spaces, physical layout
   and aliases, SH-4A MMU/PMB registers, PMB constraints, firmware MMU and
   `0x60000000` P0-window code, out-of-image buffers, factory memory tests,
   runtime allocator tables.
4. [`04-storage.md`](04-storage.md) — file API layer, static file objects,
   MMCIF/eMMC controller, DMA, interrupts, cached CID/CSD/EXT_CSD and
   geometry, raw-block helper behavior, backup/read-only limits, SDHI.
5. [`05-audio.md`](05-audio.md) — FSI, SPU2, I2C0 codec control, register
   tables, A44C volume/control block, PCM staging/non-blocking paths, file
   I/O interaction, cancellation limits, audio call graph, internal gateway
   ABI.
6. [`06-firmware-image.md`](06-firmware-image.md) — 16 MiB P1 image layout,
   executable/data regions, dispatch tables, module headers, subsystem entry
   points, image scope limits.
7. [`07-references.md`](07-references.md) — direct links to Dataplux,
   libdataplus, DOOM-DP9, Renesas manuals and other comparison sources.
8. [`08-graphics.md`](08-graphics.md) — syscall `0x01`, LCDC driver and
   partial/async updates, graphics accelerator apertures, OS graphics
   syscalls, internal OS graphics APIs and evidence limits.
9. [`09-syscall-table.md`](09-syscall-table.md) — resolved 586-entry syscall
   address index, verified named syscalls, thunk resolution, subsystem and
   reachability notes.
10. [`10-rsram-services.md`](10-rsram-services.md) — relocated `0xFD800400`
    RSRAM blob, low-power/MMCIF functions, 18 service slots, 17 P1 gateway
    tables/wrappers, priority-interface cross-reference and PMB update.
11. [`11-rgpvg-protocol.md`](11-rgpvg-protocol.md) — R-GPVG low-level
    protocol, packet/FIFO framing, register blocks, pixel/vertex shader
    words, display-list encoding, surface descriptors, hardware-verified
    surface/clock lifecycle, rendering paths, capability audit and direct
    MMIO contract.
12. [`12-toolchain.md`](12-toolchain.md) — upstream `sh-elf` toolchain
    build, soft-float and hard-float compiler/configuration flags, runtime
    libraries, SH calling convention and firmware-boundary ABI, verified
    FPU capabilities, state preservation and benchmarks.

## License

Original documentation text and tables in this directory are licensed under
the **Creative Commons Attribution-ShareAlike 4.0 International** license
(CC BY-SA 4.0). See [`LICENSE`](LICENSE).

Third-party trademarks, referenced manuals, and quoted register or interface
descriptions remain subject to their respective owners' terms. No endorsement
by CASIO, Renesas, AKM or the referenced projects is implied.
