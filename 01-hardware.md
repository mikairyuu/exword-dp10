# Hardware architecture: XD-G4800 / DY800

> Scope: CASIO EX-word XD-G4800, DATAPLUS 10, firmware family DY800,
> BIOS 01.00 (2016-12-09), OS 01.00 (2016-12-16). Addresses and runtime
> values are firmware-version-specific.

Device: **CASIO EX-word XD-G4800**, DATAPLUS 10 platform, firmware family
**DY800**.

## Identity `[HW][DOC]`

- Model: `XD-G4800`.
- Platform: DATAPLUS 10.
- Firmware identifier in the OBEX `_Model` response: `DY800`.
- Host-visible identifiers reported by libexword: `gy131,ON,0100` and sub-ID
  `gy999`; the raw response also contains `DY800`.
- USB device: VID/PID `07cf:6101`, manufacturer/product strings `CESG502`,
  USB 2.0, 512-byte bulk endpoints, 8-byte interrupt endpoint, self-powered.
- System version strings: BIOS `01.00 2016/12/09`, OS `01.00 2016/12/16`.

## CPU and execution state `[HW][DOC]`

| Item | Value |
|---|---|
| PVR (`0xFF000030`) | `0x10300B00` (SH-4A family, VER `0x30`, CUT `0x0B`) |
| CVR (`0xFF000040`) | `0x33440400`: FPU present, DSP absent, 32 KiB I-cache and 32 KiB D-cache, 4-way, 32-byte lines, no L2 |
| PRR (`0xFF000044`) | `0x00004E00` (Linux identifies `(PRR >> 4) & 0xFF = 0xE0` as SH7734-class) |
| PASCR (`0xFF000070`) | `0x80000000` (`SE=1`, 32-bit address extended mode) |
| MMUCR (`0xFF000010`) | AT=1; values observed: `0xA4004181` in firmware and `0x78009981` in user mode |
| CCR (`0xFF00001C`) | `0x00000105` (OCE+ICE enabled, copy-back) |
| Add-in entry SR | `0x40000100` (privileged, Q=1, interrupts enabled, FPU enabled) |

The SoC exposes an SH7724-compatible peripheral layout for most documented
blocks (`A4xxxxxx` peripherals, `FExxxxxx` on-chip modules), plus
device-specific blocks such as `0xA44C0000`.

## Clocks and timing `[HW][DOC]`

Verified CPG (`0xA4150000`) register values:

| Register | Offset | Value |
|---|---:|---|
| FRQCR | `+0x00` | `0x0F202203` |
| FCLKACR | `+0x08` | `0x00000157` |
| PLLCR | `+0x24` | `0x00005000` |
| FLLFRQ | `+0x50` | `0x000042EE` |
| LSTATUS | `+0x60` | `0x00000000` |

- Measured core clock: **49.152 MHz**.
- Decoding FRQCR `0x0F202203` with the public SH7724 field layout (`[DOC]`)
  gives PLL multiplier x32, F/S/B dividers `/4` and P1 divider `/6`:
  PLL 196.608 MHz, Iphi/Sphi/Bphi 49.152 MHz, Pphi 32.768 MHz. This matches
  the measured core clock and the 32768 Hz-class timer input. The FLL
  fields (`SELXM=01`, `FLF=0x2EE` in FLLFRQ `0x42EE`) are not decoded by
  the public SH7724 tables and remain `[HYP]`.
- Timer channel 5 uses a nominal **32768 Hz** input (32.768 MHz peripheral
  clock divided by 1000); measured 32762 ticks per RTC second.
- Measured instruction throughput at 49.152 MHz:
  - integer `add #1`: ~1 cycle/op;
  - `fadd`: 3.05 cycles/op (SH7734 FADD latency 3);
  - `fmul`: 5.08 cycles/op (SH7734 FMUL latency 5).

### Module-stop register access map `[STATIC]`

CPG module-stop registers are `MSTPCR0=0xA4150030`,
`MSTPCR1=0xA4150034` and `MSTPCR2=0xA4150038`; a set bit stops the
module clock and a cleared bit enables it (`[DOC]`). The 16 MiB image and
the relocated RSRAM blob contain no access to `MSTPCR1`. The tables below
list the recovered `MSTPCR0`/`MSTPCR2` accesses, including computed-base
and pointer-based accesses. "Set" means bit value 1 (module stop);
"clear" means bit value 0.

#### MSTPCR2 accesses `[STATIC]`

| Bit | Access sites | Operation |
|---:|---|---|
| 31 | `0x8C03417C`, `0x8C0341A2`; `0x8C171AE4`, `0x8C171B7A` | `0x8C03417C` clears bit31 and polls until 0; `0x8C0341A2` sets bit31 and polls until 1. `0x8C171AE4` clears and `0x8C171B7A` sets bit31 through the pointer at `0x8C6B426C` (`0xA4150038`); `0x8C26A4A4` is a duplicate pointer word. The graphics/font service state machine and R-GPVG library usage are described in `11-rgpvg-protocol.md`. |
| 29 | `0x8C0284E0`, `0x8C028504`; blob `0xFD800DCC`, `0xFD80333C`, `0xFD803390` | `0x8C0284E0` clears and `0x8C028504` sets (MMC clock enable/disable). Blob `0xFD800DCC` reads bit29, returns the old value and clears it; `0xFD80333C` sets and `0xFD803390` clears bit29. |
| 27 | `0x8C00426E` (site `0x8C004300`) | Clears bit27 (`0xF7FFFFFF`). |
| 26 | `0x8C006BB0`, `0x8C006BCC`; test in `0x8C04C074` | `0x8C006BB0` clears and polls until 0; `0x8C006BCC` sets and polls until 1. `0x8C04C074` tests bit26 after bit21. |
| 25 | sites `0x8C037874`, `0x8C0378B0` | Clears (`0xFDFFFFFF`) and sets (`0x02000000`). |
| 24 | sites `0x8C0AFBCC`, `0x8C0AFBD8` | Clears (`0xFEFFFFFF`) and sets (`0x01000000`). |
| 22 | sites `0x8C0AF9DE`, `0x8C0AF9EA`; test in `0x8C0AFC60` | Clears (`0xFFBFFFFF`) and sets (`0x00400000`); `0x8C0AFC60` tests bit22. |
| 21 | `0x8C03EAE8` (sites `0x8C03EBB6`, `0x8C03EC0C`); test in `0x8C04C074` | Clears (`0xFFDFFFFF`) and polls until 0; sets (`0x00200000`) and polls until 1. |
| 20 | `0x8C04CC5C`, `0x8C0A6C40`, `0x8C0A7518` clear; `0x8C0A70C8`, `0x8C0A71C0`, `0x8C0A7410`, `0x8C0A75D0` set; test in `0x8C04BFF6` | Computed through base `0xA4150014 + 0x24`. These functions also access `0xA4150014` bit8 and other USB/PFC state. |
| 19, 10 | `0x8C06F6EC`, `0x8C06F700` | Clears both (`0xFFF7FBFF`) and sets both (`0x00080400`). |
| 19, 14, 13, 6, 5 | `0x8C035104` (called by `0x8C0350D0`) | Sets `0x00086000` (bits 19,14,13) then clears `0x00000060` (bits 6,5) in MSTPCR2; also sets `0x000E2000` (bits 19,18,17,13) in MSTPCR0. |
| 16 | `0x8C0636C0`, `0x8C0636D0` | Sets (`0x00100000`) and clears (`0xFFFEFFFF`). |
| 14 | `0x8C0010CC`, `0x8C0010FE`; blob `0xFD8032FA`, `0xFD80334C` | Boot/init-table paths clear bit14 using the sign-extended word mask `0xBFFF`. Blob helpers also set bit12, clear bit14, write `0xA4600004`, and touch PFC and `0xA4CC009C` registers. |
| 12 | blob `0xFD8032FA`, `0xFD80334C` | Sets bit12 (`0x1000`) together with clearing bit14. |
| 11 | `0x8C034F08`, `0x8C034F16` | Sets (`0x0800`) and clears (`0xF7FF` sign-extended). |
| 9 | `0x8C069156`, `0x8C069170`; test in `0x8C04C02C` | Computed through base `0xA4150008 + 0x30`. `0x8C069156` clears and `0x8C069170` sets bit9 while updating `FCLKACR` (`0xA4150008`) and `SPUCLKCR` (`0xA415003C`); `0x8C04C02C` tests bit9. |
| 2 | `0x8C01CD3C`, `0x8C01CD56`; used by `0x8C01CEBC`, `0x8C01D10C` | `0x8C01CD3C` clears and polls until 0; `0x8C01CD56` sets bit2. |

#### MSTPCR0 accesses `[STATIC]`

| Bit | Access sites | Operation |
|---:|---|---|
| 19, 18, 17, 13 | `0x8C035104` | Sets `0x000E2000` together with the MSTPCR2 updates above. |
| 14 | `0x8C01BCAE`; blob `0xFD8008A4` (site `0xFD8008D0`) | `0x8C01BCAE` records whether bit14 was set, clears it while using CMT (`0xA44A0000`/`0xA44A0060`), and restores bit14 at `0x8C01BDA6` if it was originally set. Blob `0xFD8008A4` performs the same bit14 clear around an `A44A` timer sequence. |
| 7 | `0x8C06D08E`, `0x8C06D09C` | Clears (`0xFF7F` sign-extended) and sets (`0x80`). |

#### Computed and pointer-based CPG accesses `[STATIC]`

- Base `0xA4150008` is used by `0x8C069156`/`0x8C069170`; offsets `+0x30`
  and `+0x34` reach `MSTPCR2` (`0xA4150038`) and `SPUCLKCR`
  (`0xA415003C`).
- Base `0xA4150014` is used by `0x8C04CC5C`, `0x8C0A6C40`,
  `0x8C0A70C8`, `0x8C0A71C0`, `0x8C0A7410`, `0x8C0A7518`,
  `0x8C0A75D0` and `0x8C070FA6`. Offset `+0x24` reaches `MSTPCR2`;
  offset `+0x18` reaches `0xA415002C`. `0x8C070FA6` reads
  `0xA4150014` bit8.
- The pointer word at `0x8C6B426C` and its duplicate at `0x8C26A4A4`
  hold `0xA4150038`; only `0x8C171AE4`/`0x8C171B7A` dereference these
  pointers to modify `MSTPCR2` bit31.

Public SH7724 clock tables assign MSTPCR2 bit29 to MMC, bit26 to ATAPI,
bit25 to TPU, bit24 to IrDA, bit21 to USB1, bit20 to USB0, bit19 to 2DG,
bit10 to 2DDMAC, bit9 to SPU, bit6 to JPU, bit5 to VOU and bit2 to VEU0
(`[DOC]`). DY800 firmware also accesses bits 31, 16, 14, 12 and 11,
which are unassigned in that public SH7724 table. The R-GPVG clock-gate
candidate is `MSTPCR2` bit31 (`[HYP]`; see `11-rgpvg-protocol.md`).

## Display `[HW][STATIC]`

- Framebuffer window: P2 `0xACA00000`.
- The P2 window aliases P1/physical `0x8CA00000`. The 16 MiB
  `0x8C000000..0x8CFFFFFF` image therefore contains the `0x52800`-byte
  framebuffer region at `0x8CA00000..0x8CA527FF`; it is not a separate
  RAM block (`03-memory-mmu.md`).
- Format: 528 × 320, RGB565, big-endian, stride 528 pixels, frame size
  `0x52800` bytes.
- Full-screen refresh service: syscall `N=0x01` with arguments
  `(r4=-48, r5=0, r6=528, r7=320)`.
- Direct writes to the framebuffer at `0xACA00000` become visible after the
  `N=0x01` refresh.

## Keyboard `[HW][DOC]`

- Controller: SH7724-compatible KEYSC at `0xA44B0000`.
- Key matrix: six 16-bit words at `+0x00..+0x0A`; word `k` bit `j` represents
  a matrix position, active-high (pressed = 1).
- `POWER` is word 0 bit 0; `BACK` is word 2 bit 14.
- Initialisation sequence used by firmware/add-in code:

  ```text
  write16 0x0C = 0x0000
  delay ~100 us
  write16 0x0C = 0x8000
  write16 0x14 = 0x00ff
  write16 0x14 = 0x7e00
  write16 0x1A = 0x0fff
  write16 0x1C = 0x00ff
  write16 0x10 = 0x0200
  ```

- `0xA44B0014` low byte contains write-1-to-clear flags.

## Timers and RTC `[HW][DOC]`

- Six-channel 32-bit timer block at `0xA44D0000`; channels start at
  `0xA44D0030`, stride `0x20`:
  - `+0x00` CTRL
  - `+0x04` TCOR
  - `+0x08` TCNT
  - `+0x0C` INT
- Channel 5 is a free-running time base (`CTRL=3`, `TCOR=0xFFFFFFFF`);
  channels 0–4 are stopped at add-in entry. Its registers at
  `0xA44D00D0` and counter `0xA44D00D8` are used by firmware timeout code.
- Timer helper family: `0x8C01D370` returns channel register pointers;
  `0x8C01D3EA` programs related INTC priority/mask state; `0x8C01D4F4`,
  `0x8C01D618` and `0x8C01D6B0` arm/stop channels. `0x8C02845C` reads
  `0xA44D00D8`; `0x8C02846A`/`0x8C02848C` perform masked rollover-safe
  timeout arithmetic. `0x8C01BE0E`/`0x8C01BE38` initialize/clear channel 5
  and `0x8C01BFDC` synchronizes the channel-5 read.
- RTC at `0xA413FEC0`, 2-byte register spacing:
  - `R64CNT` `+0x00`
  - `RSECCNT` `+0x02`
  - `RMINCNT` `+0x04`
  - `RHRCNT` `+0x06`
  - `RCR1` `+0x1C`
  - `RCR2` `+0x1E`
- `R64CNT` exposes divider outputs: bit 0 = 64 Hz square wave (128 edges/s),
  bit 6 = 1 Hz.

## Power management `[STATIC]`

- CPG standby control uses `STBCR = 0xA4150020`; firmware bit positions are
  `STBY` bit 7, `RSTBY` bit 5 and `USTBY` bit 4. Blob paths around sleep/wake
  write `0xA4150020` and `0xA4150040` and save/restore VBR, SR, cache, INTC
  and CPU/FPU context.
- Sleep, wake and self-refresh handlers live in the relocated RSRAM blob
  (`0xFD8036F4`, `0xFD80384C`, `0xFD801EDC`, `0xFD801F30`) and are entered
  from the main power/board path `0x8C04C1D4` and factory self-refresh tests.
  No documented safe add-in sleep/wake API was identified; direct STBCR
  writes or sleep entry would race OS interrupt, cache, clock and RTC state
  (`[STATIC]`; hardware behavior unverified `[HYP]`).

## Peripheral address map `[STATIC][DOC]`

| Base / block | Function | Notes |
|---|---|---|
| `0xA4050000` | PFC pin function controller | SH7724 layout |
| `0xA4080000` | INTC IPR/IMR/IMCR | SH7724 layout |
| `0xA413FEC0` | RTC | 2-byte register spacing |
| `0xA4150000` | CPG | clocks, module stop and `STBCR` at `+0x20` |
| `0xA4410000` | serial/SCIF-style transport window | offsets `+0x00..+0x1C` used by the `FD800338` service functions; exact external block identity unresolved `[HYP]` |
| `0xA4470000` | I2C0 | `+00` ICDR0, `+04` ICCR0, `+08` ICSR0, `+0C` ICIC0 |
| `0xA44A0000` | CMT compare-match timer | SH7724 layout |
| `0xA44B0000` | KEYSC | key matrix |
| `0xA44C0000` | Audio volume/control block | not part of SH7724 manual |
| `0xA44D0000` | 6-channel 32-bit timer | `+0x30` channel base |
| `0xA4CA0000` | MMCIF | internal eMMC controller |
| `0xA4D00000` | SDHI | microSD host, 16-bit register spacing |
| `0xFD800000` | RSRAM / custom service-control area | firmware references slots at `+0x320..+0x3D6C`; runtime contents are outside the 16 MiB P1 image, but the `0x3594`-byte startup blob at image `0x8C322AD8` is copied to `0xFD800400` and is recoverable statically; `[HW]` range `0xFD803B00..0xFD803D33` (564 bytes) was directly readable by an add-in (`10-rsram-services.md`) |
| `0xFE000000` | SH-DMAC0 | channel registers at `0xFE008020..`; `DMAOR=0xFE008060`, `DMARS0=0xFE009000` |
| `0xFE2FFC00` | SPU2 system registers | DSP control at `0xFE2FFD00` / `0xFE3FFD00`; DSP DMA windows `0xFE2FFE00` / `0xFE3FFE00`; DSP memories `0xFE200000..0xFE280000` and `0xFE300000..0xFE380000` |
| `0xFE3C0000` | FSI serial audio interface | SH7724 §45 layout |

## Interrupt sources used by documented subsystems `[STATIC][DOC]`

- MMCIF: `MMCI2` INTEVT `0x5A0`, `MMCI3` INTEVT `0x5C0`, IPRD bits 11:8.
- FSI: `FSII` INTEVT `0xF80`.
- SPU: `SPUI0` `0xCC0`, `SPUI1` `0xCE0`.
