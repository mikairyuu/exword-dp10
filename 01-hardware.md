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
| FPU | SH-4A on-chip FPU, single and double precision; 16x32-bit registers x 2 banks, `FPUL`, `FPSCR`; PVR VER `0x30` includes `FPCHG`/`FSCA`/`FSRRA` |

FPU arithmetic, conversions, graphics instructions, state preservation and
benchmark results are in `12-toolchain.md`. Observed entry `FPSCR` is
`0x00040001` (`FR=0`, `SZ=0`, `PR=0`, `DN=1`, `RM=1`) and `FPUL` is
`0x00004000`. `[HW]`

The SoC exposes an SH7724-compatible peripheral layout for most documented
blocks (`A4xxxxxx` peripherals, `FExxxxxx` on-chip modules), plus
device-specific blocks such as `0xA44C0000`. Its CPG and memory-controller
paths also contain CASIO-specific/legacy register behavior at
`0xA4150028`, `0xA4150044` and `0xFEC10044/48`; see `03-memory-mmu.md`.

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
- `FRQCRA` (`A4150000`) layout: `KICK` bit 31, `STC[5:0]` bits 29:24,
  `IFC[3:0]` bits 23:20, `SFC[3:0]` bits 15:12, `BFC[3:0]` bits 11:8 and
  `P1FC[3:0]` bits 3:0 (`[DOC]`). The corrected SH7724 Rev.2.00 divider
  table and Linux `arch/sh/kernel/cpu/sh4a/clock-sh7724.c` use (`[DOC]`):

  | Encoding | `IFC` | `SFC` / `BFC` / `P1FC` |
  |---:|---:|---:|
  | `0000` | `/2` | prohibited |
  | `0001` | `/3` | prohibited |
  | `0010` | `/4` | `/4` |
  | `0011` | `/6` | `/6` |
  | `0100` | `/8` | `/8` |
  | `0101` | `/12` | `/12` |
  | `0110` | `/16` | `/16` |
  | `1000` | `/24` | `/24` |
  | `1001` | `/32` | `/32` |
  | `1010` | `/36` | `/36` |
  | `1011` | `/48` | `/48` |
  | `1101` | `/72` | `/72` |

  Linux uses validity masks `0x2F7D` for `IFC` and `0x2F7C` for
  `SFC`/`BFC`/`P1FC`; its `IFC` mask excludes encoding `0001` even
  though the Rev.2.00 manual lists it as `/3`. Revision 1.00 of the
  hardware manual misprinted the `SFC` table using `0000: ×1/4` and
  omitted `IFC: 0010: ×1/4`.
- DY800 clock calculations `[DOC][HW]`: `FLLFRQ=0x000042EE` has
  `FLF=0x2EE` (750) and `SELXM=1` (halved to 375), giving a 12.288 MHz
  FLL output (`32768 * 375`). `STC=0x0F` uses the SH7724 multiplier
  `(STC + 1) * 2 = 32`, giving a 393.216 MHz PLL output. Measured IFC
  scaling from IFC `2 -> 1 -> 0` is 2x and 4x, and stock core frequency
  is 49.152 MHz, which matches the SH7305 power-of-two divider model
  (`2^(field+1)`) rather than the SH7724 `/4,/3,/2` table:
  - stock `0x0F202203` (`IFC/SFC/BFC=2` = `/8`): Iphi/Sphi/Bphi
    49.152 MHz;
  - `0x0F102203` (`IFC=1` = `/4`, `SFC=2` = `/8`): Iphi 98.304 MHz,
    Sphi/Bphi 49.152 MHz;
  - `0x0F101203` (`IFC=1` = `/4`, `SFC=1` = `/4`): Iphi/Sphi
    98.304 MHz, Bphi 49.152 MHz.
  `P1FC=3`, PLL, BFC and voltage are unchanged by the IFC/SFC tests; timer
  channel 5 remains 32768 ticks per RTC second at all three profiles.
- Firmware writes the FRQCR value **`0x0F101203`**
  (`IFC=1`, `SFC=1`, `BFC=2`, `P1FC=3`) (`[STATIC]`):
  - the main path `0x8C04C41A` writes it at
    `0x8C04C87A..0x8C04C888`, restores `0x0F202203` at
    `0x8C04C8DE..0x8C04C8EC`, and polls `LSTATUS.FRQF` (bit 0) after
    each KICK;
  - RSRAM `0xFD8007B2` writes the same value and polls the same bit.
  - This encoding sets `SFC=1`, which the commercial SH7724 table
    prohibits.
- The clock helpers also access CPG offsets `+0x28` (`A4150028`) and
  `+0x44` (`A4150044`), which are not in the public SH7724 CPG register
  map (the same offsets hold `PLL2CR` and `SSCGCR` on SH7305-class
  parts) (`[STATIC][DOC]`). `0xFD803134` and early-image
  `0x8C000F2C` write `A4150044=0x80000000`, manipulate `PLLCR.PLLE`,
  write `A4150028=0x07000000` then `0x87000000` and poll bit 31 clear,
  and write `FCLKACR=0x157` and `SPUCLKCR=0x183`.
- Timer channel 5 uses a nominal **32768 Hz** input; measured 32762-32768
  ticks per RTC second across runs.
- Measured instruction throughput at 49.152 MHz:
  - integer `add #1`: ~1 cycle/op;
  - `fadd`: 3.05 cycles/op (SH7734 FADD latency 3);
  - `fmul`: 5.08 cycles/op (SH7734 FMUL latency 5).

#### Runtime CPU divider profiles `[HW]`

- Writing `FRQCR` with the KICK bit while interrupts were masked (keeping
  `PLLCR=0x5000`, `FRQCRB=0x00020002`, `FCLKACR=0x157`,
  `SPUCLKCR=0x183`, the S/B/P dividers and voltage unchanged) accepted IFC
  values `2`, `1` and `0`: `0x0F202203`, `0x0F102203` and `0x0F002203`.
  Each write read back exactly, `LSTATUS` cleared immediately, and
  `PLLCR`/`FCLKACR`/`SPUCLKCR` stayed at their boot values.
- A fixed 1,000,000-iteration `add #1`/`dt`/`bf` loop took `0xD3A` ticks
  at IFC=2, `0x69D` at IFC=1 and `0x34F` at IFC=0 (about 2x and 4x
  faster). A 4,000,000-iteration loop executed from an OS P2 heap buffer
  changed only from `0x3EC8F` to `0x3A956` and `0x3993C` ticks (about
  1.09x faster), consistent with instruction-fetch/bus limitation.
- The same profiles left data-memory, accelerator and peripheral timing
  essentially constant: 1 MiB P1/P2 copies were `0x8A0/0x16FB`,
  `0x858/0x15F0` and `0x83B/0x1508`; fills stayed `0x4F7..0x506`; a
  240x160 BEU copy stayed `0x46`; a 240x160 2D-DMAC copy stayed `0x19F`;
  RTC seconds measured `0x8000` timer ticks at IFC=2 and IFC=0.
- The public SH7724 divider table maps IFC `2/1/0` to `/4`, `/3`, `/2`
  `[DOC]`, predicting only 1.33x and 2x core-clock changes. The measured
  integer-loop scaling is 2x and 4x, so the effective Iphi response on
  this device is larger than that table predicts. If stock Iphi is
  49.152 MHz, the tested IFC=0 effective rate is about 196.6 MHz, below
  the documented 500 MHz maximum. No PLL/STC, bus, peripheral or voltage
  setting was changed; `FRQCR` was restored to `0x0F202203` and
  `MSTPCR2` returned to `0xD7DFF78C`.
- The firmware-used `0x0F101203` profile (`IFC=1`, `SFC=1`) was accepted
  at runtime, read back exactly, and cleared `LSTATUS` immediately; the
  first transition was followed by a memory-integrity check and immediate
  stock restore. `PLLCR`, `FLLFRQ`, `FCLKACR`, `FRQCRB`, `SPUCLKCR`, BSC
  and DMAC state were unchanged, and stock `0x0F202203` was restored after
  each profile. No `SFC=0` access or measurement exists.

### Module-stop register access map `[STATIC]`

CPG module-stop registers are `MSTPCR0=0xA4150030`,
`MSTPCR1=0xA4150034` and `MSTPCR2=0xA4150038`; a set bit stops the
module clock and a cleared bit enables it (`[DOC]`). The recovered module
control accesses target `MSTPCR0`/`MSTPCR2`, including computed-base and
pointer-based accesses. "Set" means bit value 1 (module stop); "clear" means
bit value 0.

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
| 20 | `0x8C0636C0` | Sets bit20 using `OR 0x00100000` (read-modify-write, no poll). |
| 16 | `0x8C0636D0` | Clears bit16 using `AND 0xFFFEFFFF` (read-modify-write, no poll). |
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
which are unassigned in that public SH7724 table. `MSTPCR2` bit31
controls the R-GPVG module clock: with bit31 set the live GPU registers
read zero, and clearing bit31 makes them readable (`[HW]`; see
`11-rgpvg-protocol.md`). On DY800, `MSTPCR2` bit 22 gates VEU
(`0xFE920000`) and bit 24 gates BEU (`0xFE930000`); VEU and BEU stay gated
with bits 2, 4, 12, or 15 cleared (`[HW]`). Firmware accesses
matching bits 22/24 are at `0x8C0AF9DE`/`0x8C0AF9EA` and
`0x8C0AFBCC`/`0x8C0AFBD8` (`[STATIC]`). P3 pool addresses are passed
directly (`0xD...`) to VEU/BEU and 2D-DMAC.

#### Runtime module-stop and R-GPVG readback `[HW]`

On XD-G4800 hardware (DY800, BIOS/OS 01.00), while `MSTPCR2` read
`0xD7DFF78C` (bit31 set), `FRQCR=0x0F202203`,
`MSTPCR0=0x000E3086`, `MSTPCR1=0`, `STBCR=0`, and direct reads matched
firmware helper `0x8C1724AC` reads for `FRQCR` and `MSTPCR2`. The state
was unchanged across log-file create/write and screen refresh. In that
state the live R-GPVG register reads `FE604010`, `FE604014`,
`FE604018` and `FE604024` all returned zero (both directly and through
`0x8C1724AC`), while cached driver version `[0x8C6ADF48]=0x10052821`,
graphics service state `[0x8C603BF0]=3`, `[0x8C6B42E4]=1`,
`[0x8C6B46C0]=1`, `[0x8C6B42CC]=1`, ISR handler `[0x8C6B42D0]=0x8C26CE40`,
`[0x8C6B4708]=1` and `[0x8C6B426C]=0xA4150038` remained initialized.

Clearing bit31 with a bounded read-modify-write
(`0xD7DFF78C -> 0x57DFF78C`) made the live registers readable:
`FE604010=0x10052821`, `FE604014=0x0000074F`, `FE604018=0x00000000`
and `FE604024=0x00000047`, with direct and helper reads in agreement.
`FRQCR` stayed `0x0F202203`. On hardware, clearing bit31 also left the
cached driver version, graphics service state, guards, allocator,
event, work-slot and arena state, and `SR`/`VBR` unchanged. Restoring
bit31 (`0x57DFF78C -> 0xD7DFF78C`) returned the live GPU reads to zero
and restored `MSTPCR2` exactly. Three consecutive clear/restore cycles in
one session produced the same live values and poll behavior; `FE604024`
stayed `0x47` across cycles, and all cached, allocator, event, work-slot,
arena, and `SR`/`VBR` state remained unchanged. `[HW]`

Across repeated snapshots and display refreshes, raw CPU identity
fields vary while their invariants hold: `MMUCR` changed raw value on
every sample (observed values include `0x78009581`, `0x78002D81`,
`0xA4004981`, `0x7800E181`, `0xE0004581`, `0xE0007981`, `0xE0003D81`,
`0x18006981` and `0x1800B981`) while `AT` (bit 0) remained set; `SR` kept
`MD` (bit 30) set and showed a transient low-bit change (`0x40000101` ->
`0x40000100` -> `0x40000101`) during the blit sequence; `PASCR` kept bit
31 set; `VBR`, the display pointer, `PVR`, `PRR` and the dispatcher
literal table stayed constant. Identity checks therefore require
predicates for `SR`, `PASCR` and `MMUCR` and exact values for the other
fields. `[HW]`

`FE604024` read `0x47` while the clock was enabled and stayed `0x47`
across three consecutive enable/restore cycles and the blit run. The init
sequence clears bits 4..7 and then sets bits 4/5/6 in sequence without a
final readback; the write sequence does not establish whether bits 4/5
are self-clearing pulses or persistent bits. `0x70` is not required by
the observed sequence. `[HW][STATIC]`

### Hardware-verified R-GPVG paths `[HW]`

With `MSTPCR2` bit31 cleared and the live registers verified
(`FE604010=0x10052821`, `FE604014=0x0000074F`, `FE604018=0`,
`FE604024=0x47`), the internal R-GPVG library path produced pixel-exact
RGB565 output in the following operations:

- Selector-65 surface-to-surface blits at 32x32, 96x96 and 160x120
  (fresh `S3`, `+0xBCC=1`, `COST=0x26`). A sustained run of 50 bursts of
  four 160x120 blits (200 total) with bounded `S3` wait and software
  credit reset to `0x104` only after each confirmed completion had zero
  mismatches and averaged about 712.6 fps (1403 us per blit).
- Direct solid fill through `0x8C2747BC`: full-surface red/green and a
  32x32 blue rectangle at `(16,16)` over green were pixel-exact; each
  fill consumed `0x1A` credit words. With integer parameter
  `0x1104=0x2001`, a 64x64 fill with `0xFF000080` over green wrote
  opaque `0xF800` (no alpha blend observed in the direct fill path).
- Context state: selector 4 stored matrix mode `0x1401` and blend mode
  `0x2001`; selectors 21/26/23 returned the exact scale(2,2) matrix;
  selectors 21/28/23 confirmed selector 28 uses degrees; paint selectors
  51..57 round-tripped a paint handle/colour and managed pattern
  reference count and active fill slot correctly.
- A positive-stride descriptor starting at the last source row produced
  a pixel-exact vertical flip. Drawing a 240x160 source into a 320x240
  rectangle filled the extra area by source-coordinate clamping/edge
  extension but did not perform nearest-neighbour scaling.
- Selector-66 (`0x271A5C`) image draw was pixel-exact in normal image
  mode: drawing a 240x160 RGB565 pattern to the context's embedded
  448x224 P3 target (`ctx+0xB88`, backing span
  `0xD104CB80..0xD107DB80`) matched the source (`MIS=0`), and applying
  image matrix scale(2,2) produced pixel-exact nearest-neighbour 2x
  output over the target's 448x224 clipped viewport (`MIS=0`). The LCD
  framebuffer and a separately created destination surface were unchanged,
  confirming the context target is the embedded 448x224 surface rather
  than the LCD.
- The context target descriptor can be redirected to a 480x32 P3 slice
  at `0xD1000000`; selector 66 with scale(2,2) fills all `0x3C00`
  pixels pixel-exactly (`MIS=0`) with target stride `-0x3C0` and row
  base `0xD1007440`. A direct LCDC config submission (`0x8C03D260`)
  with 480-pixel stride (`MLDMLSR=0x3C0`) and 480x32 dimensions
  completes one-shot (`0x8C604DEC=1`, `0x60` ticks); a 528x320
  LCD-framebuffer config restores the normal 528x320 timing (`0x20E`
  ticks, about 16 ms). Redirecting the selector-66 target to LCD
  framebuffer or add-in BSS aliases leaves all tested pixels unchanged,
  so the verified writable image-draw target is P3.
- A 32-bit-store CPU 2x nearest-neighbour scaler from 240x160 to
  480x320 centred on the LCD is pixel-exact at about 41.9 fps
  (23.9 ms/frame); a full-screen `sys_refresh` takes 31.1 ms and
  returns `1`.
- The SH7724 2D-DMAC scales RGB565 240x160 to 480x320 pixel-exactly
  (`MIS=0` over 153,600 pixels): a P3 source at `0xD1000000` scales
  into centered LCD physical `0x0CA00030` (24-pixel margins, 1056-byte
  row stride) in `0xA0`-`0xA6` ticks (~4.9-5.1 ms) standalone and
  232-250 ticks (~7.1-7.6 ms) during concurrent LCDC scanout. A second
  full 528x320 RGB565 framebuffer (`0x52800` bytes, stride 1056) is
  available from the OS P2 heap (`0x8C0B0CF0(0x52800 + alignment,0)`;
  `0x8C0B0C48` frees it) and is CPU-, 2D-DMAC- and direct-LCDC-accessible.
  Continuous LCDC double-buffering requires identical format, timing and
  stride on both register sides (SH7724: only `MLDSA1R`/`MLDSA2R` may
  differ); each side's scan start points at the buffer base while the
  centered 2D-DMAC destination is base `+0x30`. An earlier layout scanned
  side A from `0x0CA00030` and used a 480x320/stride-960 side B: flips
  completed and RAM readback was pixel-exact, but the panel visibly rolled
  and wrapped. The corrected layout with per-frame `MRS` switching
  (`LDRCNTR.MRC=0`, polling `LDSR.MRS`) produces a stable non-rolling image
  (verified in EX-Boy). Direct LCDC one-shot 480x320 transfers take
  477-485 ticks (~14.7 ms) in steady state with occasional completion
  latency to 697-958 ticks, and tear because one-shot starts asynchronously
  to panel scan; a two-half partial-window pipeline shows a visible seam.
  The panel-window command must be sent once for 528x320 before continuous
  scanout, not every frame. See `08-graphics.md`.
- VEU and BEU become accessible with `MSTPCR2` bit 22 and bit 24
  cleared respectively. Both accept direct P3 addresses and perform
  pixel-exact 240x160 RGB565 P3-to-P3 copies: VEU in `0x1F` ticks (31,
  quadrants `F800/07E0/001F/FFFF`) and BEU in `0x22` ticks (34,
  `EV=0x00010001`). VEU also scales 240x160 to 480x320 in ordinary
  SDRAM in 164 ticks and 320x240 in 59 ticks, with LPF, deblocking and
  median filters; BEU performs fixed-alpha, three-layer, ROP2 and
  transparency-keyed RGB565 compositing, and an 8bpp OSD CLUT path.
  Direct 2D-DMAC copies and direct external BLT/Cmod2A 1bpp
  expansion/fill register access were also verified. See
  `08-graphics.md` for detailed measurements and the BLT/Cmod2A
  register/behavior results.

Surface teardown releases and destroys surfaces, leaving pool `USED=0`
(`MAX=0x38400`) and object allocator current `0xF040`/peak `0xF1D0`;
`MSTPCR2` restores `0x57DFF78C -> 0xD7DFF78C` with live GPU reads zero
and post-restore state delta 0, and identity predicates hold. A
480x320 RGB565 R-GPVG target create is rejected because the largest
idle free P3 pool block is `0x4AB80` bytes (`< 0x4B000`). Hand-built
physical-address descriptors for the LCD framebuffer and add-in DATA
validate and complete the GPU path but do not produce matching CPU/GPU
readback; selector-79 colour-matrix pixel output and the non-normal
paint modes of `0x270FAA` remain pixel-unverified (normal-mode image
draw, 2x scaling, P3 target redirect and direct LCDC 480-stride scanout
are verified above). Detailed timings, credit costs and capability
evidence are in [`11-rgpvg-protocol.md`](11-rgpvg-protocol.md). `[HW]`

## Display `[HW][STATIC]`

- Framebuffer window: P2 `0xACA00000`.
- The P2 window aliases P1/physical `0x8CA00000`. The 16 MiB
  `0x8C000000..0x8CFFFFFF` image therefore contains the `0x52800`-byte
  framebuffer region at `0x8CA00000..0x8CA527FF`, within the same RAM
  block (`03-memory-mmu.md`).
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

## Touch panel `[HW][STATIC]`

- Controller: ROHM touch converter (BU21029-like) on I2C0 (`0xA4470000`),
  7-bit address `0x40`; hardware ID registers `0x0E`/`0x0F` read
  `0x02`/`0x49`.
- Firmware register/command helpers:

  | Address | Signature | Role |
  |---|---|---|
  | `0x8C0A487C` | `(page, reg, value, flag)` | write converter register |
  | `0x8C0A4948` | `(page, reg, &out)` | read converter register |
  | `0x8C0A4A2A` | `(byte)` | write command (`0x80` starts/restarts scan) |
  | `0x8C0A4C68` | `(buf[14])` | read 14 bytes from converter |

- Firmware-configured registers: `CFR0=0x20`, `CFR1=0xA6`, `CFR2=0x5A`,
  `CFR3=(low nibble of old value) | 0x50` (observed `0x52`), `LDO=0x77`.
- Pen state is converter status register `0x0D` bit 2 (`0x04`): observed
  `0x44` while touching and `0x40` when idle. `INTREQ00` at `0xA4140024`
  read `0` while touching in both 8-bit and 32-bit accesses.
- Reading register `0x0D` changes the converter's register pointer. Send
  command `0x80` again before reading the coordinate block.
- Coordinate block: first 8 bytes of the 14-byte read hold 12-bit
  left-aligned `X`, `Y`, `Z1`, `Z2` in big-endian 16-bit words:
  `raw = (b[2k] << 4) | (b[2k+1] >> 4)`. Converter `X` is panel vertical,
  `Y` is panel horizontal; no inversion. Mapping to the 528x320 panel
  (Dataplux DP10 calibration, verified against five targets on XD-G4800):

  ```text
  x = 0.15346 * rawY - 28.17    (clamp 0..527; rawY 184..3618)
  y = 0.09043 * rawX - 26.58    (clamp 0..319; rawX 294..3822)
  ```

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
  The standby/self-refresh path toggles `0xFEC10044` bit 10 (legacy BSC
  `SDCR.RMODE` position); see `03-memory-mmu.md`. Sleep/wake is an internal
  OS path: direct STBCR writes or sleep entry race OS interrupt, cache,
  clock and RTC state (`[STATIC]`).

## Peripheral address map `[STATIC][DOC]`

| Base / block | Function | Notes |
|---|---|---|
| `0xA4050000` | PFC pin function controller | SH7724 layout |
| `0xA4080000` | INTC IPR/IMR/IMCR | SH7724 layout |
| `0xA413FEC0` | RTC | 2-byte register spacing |
| `0xA4150000` | CPG | clocks, module stop and `STBCR` at `+0x20` |
| `0xA4410000` | serial/SCIF-style transport window | offsets `+0x00..+0x1C` used by the `FD800338` service functions |
| `0xA4470000` | I2C0 | `+00` ICDR0, `+04` ICCR0, `+08` ICSR0, `+0C` ICIC0; touch converter at 7-bit `0x40` |
| `0xA44A0000` | CMT compare-match timer | SH7724 layout |
| `0xA44B0000` | KEYSC | key matrix |
| `0xA44C0000` | Audio volume/control block | DY800-specific block |
| `0xA44D0000` | 6-channel 32-bit timer | `+0x30` channel base |
| `0xA4CA0000` | MMCIF | internal eMMC controller |
| `0xA4CD0000` | external BLT/Cmod2A accelerator | 1bpp expansion/fill registers; `MSTPCR2` bit 2 gate `[STATIC][HW]` |
| `0xA4D00000` | SDHI | microSD host, 16-bit register spacing |
| `0xFEC10000` | SH-4 BSC window | SH7724 public BSC fields at `+0x00..+0x40` plus legacy `FEC10044/48` (`SDCR`/`RTCSR`-style) used by firmware standby paths (`03-memory-mmu.md`) |
| `0xFD800000` | RSRAM / custom service-control area | firmware references slots at `+0x320..+0x3D6C`; runtime contents are outside the 16 MiB P1 image, but the `0x3594`-byte startup blob at image `0x8C322AD8` is copied to `0xFD800400` and is recoverable statically; `[HW]` range `0xFD803B00..0xFD803D33` (564 bytes) was directly readable by an add-in (`10-rsram-services.md`) |
| `0xFE000000` | SH-DMAC0 | channel registers at `0xFE008020..`; `DMAOR=0xFE008060`, `DMARS0=0xFE009000` |
| `0xFE2FFC00` | SPU2 system registers | DSP control at `0xFE2FFD00` / `0xFE3FFD00`; DSP DMA windows `0xFE2FFE00` / `0xFE3FFE00`; DSP memories `0xFE200000..0xFE280000` and `0xFE300000..0xFE380000` |
| `0xFE3C0000` | FSI serial audio interface | SH7724 §45 layout |

## Interrupt sources used by documented subsystems `[STATIC][DOC]`

- MMCIF: `MMCI2` INTEVT `0x5A0`, `MMCI3` INTEVT `0x5C0`, IPRD bits 11:8.
- FSI: `FSII` INTEVT `0xF80`.
- SPU: `SPUI0` `0xCC0`, `SPUI1` `0xCE0`.
