# Audio architecture: FSI, SPU2, I2C codec and volume control

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses, table offsets and call targets are specific
> to this firmware version.

## Component map `[STATIC][DOC]`

| Block | Base / registers | Role |
|---|---|---|
| FSI | `0xFE3C0000` | SH7724 FIFO-buffered serial interface; serial audio clocks/data |
| SPU2 | `0xFE2FFC00` global; `0xFE2FFD00` DSP0, `0xFE3FFD00` DSP1; DMA `0xFE2FFE00` / `0xFE3FFE00`; memories `0xFE200000..0xFE280000` and `0xFE300000..0xFE380000` | two-DSP audio processor and internal DMA |
| I2C0 | `0xA4470000` | codec control channel |
| A44C | `0xA44C0000`, `+0x02`, `+0x08`, `+0x20` | undocumented volume and control block |
| Audio contexts | `0x8C608D78` (2 contexts) | playback/clock/IRQ state |
| Audio buffers | P1 `0x8C7830C0..0x8C7930C0` (P2 `0xAC7830C0..`) | 8 × 8 KiB buffers |

## FSI `[STATIC][DOC]`

Initialisation routine `0x8C06919C` configures FSI port A:

- `CLK_RST = 1`
- `SOFT_RST`: `0x11 → 0x111 → 0x110 → 0x111` with delays
- `A_DO_FMT = 0x20`, `A_DI_FMT = 0x20`
- `A_CKG1 = 0x1111`, `A_CKG2 = 0x1100`

Decoded from SH7724 FSI register definitions:

- PCM format, 2 channels
- master mode in both directions
- audio clock `256 fs`
- bit clock `64 bit/fs`
- master LR and bit clocks inverted

Alternate mode selected by `0x8C06920C(1)`:

- `A_DO_FMT = 0` (MONO)
- `A_DI_FMT = 0x10` (MONO Delay)
- `A_CKG1 = 0x1011`
- `A_CKG2 = 0x0100` (bit clock inverted, LR not inverted)

Clock divider selection:

- `0x8C0692DC` writes the FSI clock-A divider to `FCLKACR` (`0xA4150008`)
  bits 5:0 after checking `CKSTP`.
- `0x8C0170C2` selects divider values `0x11`, `0x0F`, `0x0B`, `0x08`,
  `0x07`, or `0x17` by playback rate class.

## SPU2 `[STATIC]`

- `0x8C0692FA` initializes SPU2 registers at `0xFE2FFC00`.
- `0x8C0696EC` initializes DSP0/DSP1 and loads three blocks per DSP through
  SPU2 DMA:
  - DSP0:
    - `0x8C17EEDC` → `0xFE200000`, size `0x2CC5`
    - `0x8C18A1F0` → `0xFE240000`, size `0x7729`
    - `0x8C1A7E94` → `0xFE280000`, size `0x794`
  - DSP1:
    - `0x8C1A9CE4` → `0xFE300000`, size `0x2A6A`
    - `0x8C1B468C` → `0xFE340000`, size `0x5F8`
    - `0x8C1B5E6C` → `0xFE380000`, size `0x1E68`
- The size fields are the values programmed into the SPU2 DMA transfer-count
  register. The SH7724 hardware manual marks SPU2 register details NDA, so the
  exact field semantics are not independently documented here `[DOC]`.

## I2C0 codec/control interface `[STATIC][DOC]`

### Bus and write sequence `[STATIC][DOC]`

- I2C0 registers used:
  - `0xA4470000` ICDR0
  - `0xA4470004` ICCR0
  - `0xA4470008` ICSR0
  - `0xA447000C` ICIC0
- I2C control helpers:
  - `0x8C034D8A`: enable interface and configure clock/status
  - `0x8C034EBE`: issue start (`0x94` to ICCR0)
  - `0x8C034DB2(byte, flag)`: write one byte to ICDR0; flag 1 issues stop
    (`0x90` to ICCR0)
  - `0x8C034E5E`, `0x8C034D9C`: transaction completion
- Codec table writer `0x8C01B34E(table, count)` sends each 16-bit table entry
  as:

  ```text
  [0x34] [high byte] [low byte]
  ```

  The first byte is the I2C write-address byte, corresponding to 7-bit address
  `0x1A`. The high byte is the register/command byte and the low byte is the
  data byte.

### Register tables `[STATIC]`

- Mode 4 and mode 5 of `0x8C01B526` use short tables:
  - `0x8C17722E` (12 words)
  - `0x8C177246` (4 words)
  - Register numbers are in `0x00..0x24`, matching the layout of an
    AK464x-style direct control register map.
- Modes 2, 3 and 6 use larger 16-bit word tables:
  - `0x8C176D9C`, `0x8C176DDC`, `0x8C176E1A`, `0x8C176E60`,
    `0x8C176F14`, `0x8C176F46`, and `0x8C176F78..0x8C176FAA`.
  - Observed register numbers and data values include blocks at `0x29..0x4F`,
    `0x50..0x6F`, `0x70..0x7D`, and `0x80..0xAF`.
- `0x8C01B756(words, count)` adjusts selected words from board configuration
  in `0x8C603460` before sending:
  - high byte `0x73`: low byte replaced by lookup
    `0x8C17724E[*(uint16_t *)(0x8C603460 + 0x0C)]`
  - high byte `0xDB`: bit 0 cleared, set if
    `*(uint16_t *)(0x8C603460 + 0x2A) == 1`
  - high byte `0x69`: bit 1 cleared, set if
    `*(uint16_t *)(0x8C603460 + 0x08) == 1`
  - high byte `0x5B`: bits 5–6 selected by
    `*(uint16_t *)(0x8C603460 + 0x0C)` (value 3 sets bit 5, 4 sets bit 6)
- Mode 4/5 tables and the long mode 2/3/6 tables use the same I2C write
  address byte `0x34`.

### Register-table interpretation and codec identity `[HYP]`

Observed static facts `[STATIC]`:

- The long tables contain register numbers and patterns matching the public
  AKM AK4675/AK4678/AK4679 audio-block register layout: filter/EQ
  coefficients around `0x29..0x4F`, 5-band EQ around `0x50..0x6F`,
  noise-suppression controls around `0x70..0x7D`, and dynamic-volume-curve
  controls around `0x80..0xAF`.
- The mode 4/5 tables use low direct register numbers `0x00..0x24`.
- The write address used by the firmware is I2C byte `0x34` (7-bit `0x1A`).
- The firmware contains the string `\\crd0\\akmcmd.txt` at `0x8C1C62A4`.
  Routine `0x8C0894DE` reads it, parses `0xHHHH` tokens into buffer
  `0x8C9F10A8` with count at `0x8C9F1170`, and closes the file via
  `0x8C030402`. The parsed buffer is read by audio test routines
  `0x8C087338`, `0x8C088888`, and `0x8C088AF4`.

Hypothesis `[HYP]`:

- The register numbering is consistent with the AKM AK4675/AK4678/AK4679
  register-map family. This is a register-layout resemblance only and is not
  an identification of the installed audio chip.

Constraints against a simple identification:

- Public AK4675/AK4678/AK4679 audio blocks use a 7-bit address `0x12`
  (write byte `0x24`), while the firmware writes byte `0x34` (7-bit `0x1A`).
- The AK4679 DSP block can use write byte `0x34` (`00110 CAD1 CAD0 R/W`),
  but its protocol uses command codes and a different command/register format
  from the direct register/value writes emitted by `0x8C01B34E`.
- Some mode 2/6 table words use register bytes above the AK4678 `0xAF`
  register limit: `0xDB`, `0xDF`, `0xE9`, `0xEB`.

Current status: exact codec part, I2C address decoding, and extended-register
semantics are not established.

## A44C volume/control block `[STATIC]`

- `0x8C00AFD8(coarse 0..6, fine 1..256)` runs when
  `(0x8C070C9C() & 2) == 0`.
  It computes:

  ```text
  v = (coarse << 11) | 0x4000 | ((fine - 1) * 8)
  ```

  and writes `v | 1` to `0xA44C0000`, `v` to `0xA44C0002`.
- `0x8C00AE2C(volume 0..0x2000)` maps a 13-bit volume value through:
  - threshold table `0x8C175CDC`: `0x2000, 0x1000, ..., 0x80`
  - step table `0x8C175CF8`: `1, 2, 4, ..., 0x40`
  to a 7 × 256 coarse/fine pair and calls `0x8C00AFD8`.
- `0x8C00B13C` / `0x8C00B19C`:
  - when `0x8C070C9C() & 2 == 0`, set or clear bits 0/1 of `0xA44C0020`
  - otherwise start/stop the SPU audio context via `0x8C069914` /
    `0x8C069AA6`.
- `0x8C035330` is a timer callback driven by the 16-bit pattern at
  `0x8C60DA94`:
  - pattern 0 calls `0x8C00B0E8`
  - nonzero pattern calls `0x8C00B13C` or `0x8C00B19C` by bit 0
  - shifts the pattern right; if `0x8C60DA96 == 1`, wraps bit 15.

## Audio call graph `[STATIC]`

- Board init `0x8C04C41A` → audio init `0x8C0690D8`:
  - `0x8C069122`: reset two contexts at `0x8C608D78`, pin setup
  - `0x8C069156`: clock enable
  - `0x8C06919C`: FSI port A setup
  - `0x8C0692FA`: SPU2 init
  - `0x8C0696EC`: SPU2 DSP microcode loading via `0x8C069580` /
    `0x8C069630`
  - `0x8C069170`: clock stop/park
  - `0x8C06B29C` → `0x8C06827A(1)`
- Playback start `0x8C0170C2(mode)`:
  - selects FSI divider via `0x8C0692DC`
  - calls `0x8C069450(mode)`:
    - sets context active flag `0x200000`
    - enables clocks (`0x8C069156`)
    - configures FSI (`0x8C06920C`)
    - mode 2: `0x8C01B506` → `0x8C01B526(6)`
    - other modes: `0x8C01B4FA` → `0x8C01B526(2)`
    - enables interrupt/routing via `0x8C06904E`
- Playback stop `0x8C01719E` → `0x8C0694C8`:
  - clears context active flags
  - calls `0x8C01B512` → `0x8C01B526(3)`
  - `0x8C069002`
  - FSI reset `0x8C06920C(0)`
  - clock park `0x8C069170`
- Codec byte writer chain:
  `0x8C01B34E` → `0x8C034D8A` → `0x8C034EBE` → three `0x8C034DB2`
  writes → `0x8C034E5E` → `0x8C034D9C`.
- Rate constants 8k, 11.025k, 16k, 22.05k, 24k, 32k, 44.1k and 48k appear
  in audio rate helpers (`0x8C0188F6`, `0x8C0F2B0C`, `0x8C0F91C8`,
  `0x8C0FB2FC`).

## Internal system-sound gateway `0x8C004010` `[STATIC]`

Entry `0x8C004010` indexes table `0x8C175D14` with `r0`. This interface
controls system sound/beeps/volume; it is not a PCM streaming API.

| Entry | Address | Signature | Behavior |
|---:|---|---|---|
| 0 | `0x8C00B13C` | `void f(void)` | if `0x8C070C9C() & 2 == 0`, set bits 0/1 of `0xA44C0020`; else start SPU context via `0x8C069914()` |
| 1 | `0x8C00B19C` | `void f(void)` | if status bit 1 clear, clear bits 0/1 of `0xA44C0020`; else stop SPU context via `0x8C069AA6()` |
| 2 | `0x8C00B026` | `void f(uint16_t mask)` | call `0x8C00B0E8()`, store mask in `0x8C60DA94`, set wrap flag `0x8C60DA96 = (mask & 0x8000) != 0`; if `0x8C070C9C() & 2`, call `0x8C06BB56(39)`, else set volume `(coarse=1, fine=1)` via `0x8C00AFD8(1,1)`; call `0x8C00B13C()`, `0x8C01D91E(3)` |
| 3 | `0x8C00B0E8` | `void f(void)` | cleanup: `0x8C00B1C6()`, `0x8C01D974(3)`, `0x8C00B19C()` |
| 4 | `0x8C00ACCC` | `void f(void)` | call `0x8C00B1C6()`, schedule callback `0x8C035330` on context 3 with period 75 (`0x8C01D85E`), call `0x8C00B19C()`; if status bit 1 clear, write PFC `0xA4050180` / `0xA4050100` and `A44C0000=0x4800`, `A44C0002=0x4801` |
| 5 | `0x8C00B10A` | `int f(void)` | if status bit 1 clear return `(0xA44C0020 & 3) != 0`; else return `0x8C0698D4()` |
| 6 | `0x8C00AD28` | `void f(uint32_t coarse, uint32_t n, int wait)` | requires `1<=n<=16`; call `0x8C00AE2C(coarse)`; build a 16-bit pattern by `n-1` shift-left/OR-1 steps and write it to `0x8C60DA94`; call `0x8C00B13C()`, `0x8C01D91E(3)`; if `wait`, poll until pattern is 0 and `0x8C00B10A()==0` |

Internal variant `0x8C00ADAC(coarse, fine, n, wait)` applies the same
pattern/timer sequence using direct coarse/fine volume.

## Add-in audio interface limits `[STATIC]`

- Among the 586 public syscall-table targets, none lies directly in the audio
  driver clusters (`0x8C068000..0x8C06BFFF`, etc.).
- The P1 gateway `0x8C004010` exposes system-sound/volume control only.
- Direct P1 calls to `0x8C0170C2`, `0x8C01719E`, `0x8C069450`, and
  `0x8C0694C8` exist in firmware but are not documented public add-in
  contracts and operate on shared audio contexts, I2C0, and interrupt state.
- A public PCM streaming API was not identified in the analysed image; this
  does not establish that no audio-related service exists through other
  wrappers or outside-image service slots.
