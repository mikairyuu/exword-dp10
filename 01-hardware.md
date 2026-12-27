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
