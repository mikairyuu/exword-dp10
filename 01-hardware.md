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
- Timer channel 5 uses a nominal **32768 Hz** input (32.768 MHz peripheral
  clock divided by 1000); measured 32762 ticks per RTC second.
- Measured instruction throughput at 49.152 MHz:
  - integer `add #1`: ~1 cycle/op;
  - `fadd`: 3.05 cycles/op (SH7734 FADD latency 3);
  - `fmul`: 5.08 cycles/op (SH7734 FMUL latency 5).

## Display `[HW][STATIC]`

- Framebuffer window: P2 `0xACA00000`.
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
  channels 0–4 are stopped at add-in entry.
- RTC at `0xA413FEC0`, 2-byte register spacing:
  - `R64CNT` `+0x00`
  - `RSECCNT` `+0x02`
  - `RMINCNT` `+0x04`
  - `RHRCNT` `+0x06`
  - `RCR1` `+0x1C`
  - `RCR2` `+0x1E`
- `R64CNT` exposes divider outputs: bit 0 = 64 Hz square wave (128 edges/s),
  bit 6 = 1 Hz.

## Peripheral address map `[STATIC][DOC]`

| Base / block | Function | Notes |
|---|---|---|
| `0xA4050000` | PFC pin function controller | SH7724 layout |
| `0xA4080000` | INTC IPR/IMR/IMCR | SH7724 layout |
| `0xA413FEC0` | RTC | 2-byte register spacing |
| `0xA4150000` | CPG | clocks and module stop control |
| `0xA4470000` | I2C0 | `+00` ICDR0, `+04` ICCR0, `+08` ICSR0, `+0C` ICIC0 |
| `0xA44A0000` | CMT compare-match timer | SH7724 layout |
| `0xA44B0000` | KEYSC | key matrix |
| `0xA44C0000` | Audio volume/control block | not part of SH7724 manual |
| `0xA44D0000` | 6-channel 32-bit timer | `+0x30` channel base |
| `0xA4CA0000` | MMCIF | internal eMMC controller |
| `0xA4D00000` | SDHI | microSD host, 16-bit register spacing |
| `0xFD800000` | RSRAM / custom service-control area | firmware references slots at `+0x320..+0x3D6C`; runtime contents are outside the 16 MiB P1 image, but the `0x3594`-byte startup blob at image `0x8C322AD8` is copied to `0xFD800400` and is recoverable statically (`10-rsram-services.md`) |
| `0xFE000000` | SH-DMAC0 | channel registers at `0xFE008020..`; `DMAOR=0xFE008060`, `DMARS0=0xFE009000` |
| `0xFE2FFC00` | SPU2 system registers | DSP control at `0xFE2FFD00` / `0xFE3FFD00`; DSP DMA windows `0xFE2FFE00` / `0xFE3FFE00`; DSP memories `0xFE200000..0xFE280000` and `0xFE300000..0xFE380000` |
| `0xFE3C0000` | FSI serial audio interface | SH7724 §45 layout |

## Interrupt sources used by documented subsystems `[STATIC][DOC]`

- MMCIF: `MMCI2` INTEVT `0x5A0`, `MMCI3` INTEVT `0x5C0`, IPRD bits 11:8.
- FSI: `FSII` INTEVT `0xF80`.
- SPU: `SPUI0` `0xCC0`, `SPUI1` `0xCE0`.
