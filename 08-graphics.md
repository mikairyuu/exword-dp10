# Graphics subsystem: LCDC, GPVG/R-GPVG, 2DG and OS graphics interfaces

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses and firmware-specific command encodings
> are specific to this firmware image.
>
> Evidence labels: `[STATIC]` = read from disassembly/data of the DY800 P1
> image; `[HW]` = observed on XD-G4800 hardware or runtime; `[SDK]` = static
> analysis of the public Renesas SH7268/SH7269 RGA SDK (`RGA.lib`/`RGAH.lib`,
> headers, application note), not DY800 firmware; `[DOC]` = public
> Renesas/SH documentation, not a DY800 measurement. On this DATAPLUS 10
> firmware, the image contains both an SH7724-style LCDC (at `0xFE940000`)
> and the R-GPVG/OpenVG software stack; the device is not an off-the-shelf
> SH7724 or SH7734. See `01-hardware.md` for the CPU/core identification.

## Summary `[STATIC]`

- Syscall `0x01` is a thin rectangle-refresh wrapper: entry `0x8C530EB4`
  validates display state, converts `(x,y,w,h)` to the rectangle
  `(x+0x30, y, x+0x30+w-1, y+h-1)` (width masked with `0x0FFF`) and
  tail-calls wrapper `0x8C57E860` (`*(0xFD800328)`, service index `0x14`
  (20)). That slot holds in-image gateway stub `0x8C004030`, which indexes
  in-image table `0x8C177FD8[20]` = `0x8C01F3BC`. The rectangle-refresh
  implementation is therefore inspectable statically; see
  `10-rsram-services.md`.
- The LCDC driver is a table-driven internal driver (`0x8C178FC8`) using the
  SH7724 LCDC register layout at `0xFE940000` with a side-B mirror at
  `0xFE941000`. It supports one-shot, partial-screen, double-buffered side
  A/B updates, frame-end and user-line interrupts, and asynchronous
  callback/commit paths.
- On DY800 the LCDC interrupt is registered at event slot `0x480`, with
  priority in `IPRD[7:4]` and interrupt mask `IMR8` bit 5 / clear
  `IMCR8=0x20`. Public SH7724 maps `0x480` to IrDA and LCDC to `0xF40`;
  the DY800 mapping is a DP10-specific layout (also used by the public
  DP10 Linux port) and is consistent across the firmware's table and
  register setup.
- Graphics accelerator `0xFE600000` is the GPVG/R-GPVG (OpenVG) block used
  by the in-image Renesas `Cepheus5 R-GPVG` libraries. Its command FIFO is
  written at `0xFE604000`; a command packet is
  `0xA0000000 | ((payload_count-1)<<16) | opcode` followed by
  `payload_count` 32-bit words (helper `0x8C26E0A4`).
- Interrupts `0x780`, `0x7A0` and `0x7C0` all route through
  `0x8C172F36 -> 0x8C26CE40`, the GPVG/R-GPVG interrupt callback. Public
  SH7724 assigns those three codes to 2DG TRI/INI/CEI and public SH7734
  assigns `0x760` to R-GPVG and `0x780`/`0x7A0`/`0x7C0` differently; the
  firmware uses a DP10-specific mapping.
- The observed 2D hardware command stream is the GPVG command stream.
  Public SH7734 2DG (`0xFFE80000`) display-list format is comparison
  material `[DOC]`.
- The in-image OpenVG/EGL/RGL libraries expose OpenVG `VG_*` and internal
  `VG_GPU_*` API names (`0x8C299BCC`, table `0x8C29A56C` and mirror
  `0x8C6B42E8`); public add-in graphics uses the framebuffer, syscall
  `0x01` and the OS UI syscalls.
- Hardware-observed `[HW]`: the internal R-GPVG library path produces
  pixel-exact RGB565 output for surface blits (32x32 through 160x120),
  direct solid fills, vertical-flip descriptors, context matrix/paint
  state, and selector-66 image draw in normal image mode. Selector-66
  scale(2,2) produces pixel-exact nearest-neighbour 2x output into the
  context's embedded 448x224 RGB565 P3 target (`ctx+0xB88`); the target
  descriptor can be redirected to raw positive-stride P3 strips such as
  480x32 or 480x80. Redirecting selector-66 to LCD framebuffer or
  add-in BSS aliases leaves all tested pixels unchanged. Direct LCDC
  config (`0x8C03D260`) supports custom stride (480 pixels), partial
  windows and full-frame updates. The 2D-DMAC scales RGB565 240x160 to
  480x320 pixel-exactly into centered LCD physical `0x0CA00030` (24-pixel
  margins; about 5.0 ms standalone and 7.1-7.6 ms concurrently with LCDC
  scanout). `0x0CA00030` is the 2D-DMAC destination offset, not the LCDC
  scan start. For continuous LCDC double-buffering both register sides
  must use the same full 528x320 geometry and 1056-byte stride (only
  `MLDSA1R`/`MLDSA2R` may differ), with `MLDSA1R` pointing at each buffer's
  base and the centered image written at base `+0x30`; switching sides at
  frame end (`LDRCNTR.MRC=0`, pending `MRS`, `LDSR.MRS` as the frame
  boundary) then gives a stable non-rolling image (verified in EX-Boy).
  An earlier layout that scanned from `0x0CA00030` and mixed a 480x320
  960-byte-stride side B completed flips and read back pixel-exact in RAM
  but rolled/wrapped visibly on the panel. The older direct one-shot
  path sustained 485 ticks/frame free-running or 547 ticks/frame with
  546-tick pacing but tears at both edges because its start is not
  panel-scan aligned. VEU and BEU are accessible with `MSTPCR2` bits 22
  and 24 cleared: VEU copies 240x160 RGB565 in 31 ticks, scales 2x to
  ordinary SDRAM in 164 ticks and 4/3 in 59 ticks with exact quadrant
  interiors, and implements LPF/deblock/median filters; BEU copies in
  34 ticks and performs fixed-alpha, three-layer, transparency-keyed
  and `AMUX` compositing. VEU and 2D-DMAC large-frame transfers
  serialize on SDRAM bandwidth, while BEU and 2D-DMAC small-copy
  transfers overlap modestly. A 32-bit-store CPU 2x nearest-neighbour
  scaler is pixel-exact at about 41.9 fps and a full-screen
  `sys_refresh` takes about 31.1 ms. Hand-built descriptors targeting
  masked physical framebuffer/add-in RAM addresses validate and complete
  on other GPU paths but do not produce matching CPU readback; see
  `11-rgpvg-protocol.md` for commands, registers, surface details and
  negative results.

- For an add-in, the usable graphics surface without a custom driver is:
  write RGB565 pixels to the framebuffer (`P2 0xACA00000`), then call the
  public syscall dispatcher entry `0x01` with `(r4=-48,r5=0,r6=528,r7=320)`
  to refresh the whole panel, or pass a sub-rectangle. Syscalls `0x00..0x12`
  are the OS's internal UI/rectangle APIs; their names and semantics are
  documented below.

A detailed low-level companion covering the R-GPVG packet protocol, pixel
and vertex program words, display-list encoding, surface descriptors,
observed rendering paths and direct MMIO constraints is in
[`11-rgpvg-protocol.md`](11-rgpvg-protocol.md).

## Syscall `0x01` and display service call tree `[STATIC][HW]`

### Entry and guard

- Syscall table: `0x8C5B6DC0`; entry `0x01` at `0x8C5B6DC4` contains
  `0x8C530EB4`.
- `0x8C530EB4(r4=x, r5=y, r6=w, r7=h)`:
  1. Refuses to run if `*(int *)0x8C810C1C != 0`.
  2. Refuses to run if `*(int *)0x8C810BDC` is one of
     `{1,2,3,4,5,6,7,0xC,0xD,0xE}`.
  3. Builds a stack rectangle:
     ```text
     x0 = x + 0x30
     y0 = y
     x1 = (w & 0x0FFF) + x0 - 1
     y1 = y + h - 1
     ```
     (The width mask is `0x0FFF` stored at `0x8C531098`.)
  4. Calls `0x8C57E860(&rect)`.
- `0x8C57E860` is an 8-byte indirect service gateway:
  ```asm
  mov.l  @(pc), r1      ; literal = 0xFD800328
  mov.l  @r1, r1        ; gateway stub pointer
  jmp    @r1
  mov    #0x14, r0      ; service index 20
  ```
  Because it uses `jmp`, the service returns directly to the syscall
  caller. At startup `0x8C01C154` installs gateway stub `0x8C004030` at
  `0xFD800328`; the stub dispatches through table `0x8C177FD8` to index
  20 = `0x8C01F3BC`. `0x8C01F3BC` clips the requested rectangle to the
  panel bounds (`0x140` rows, `0x210`-pixel stride), calls LCDC helper
  `0x8C01F746`, programs window/framebuffer transfer state, and pushes
  RGB565 scanlines. The slot area is outside the 16 MiB image, but the
  stub, table, and implementation are all in the image.

Call tree:

```text
add-in / firmware caller
  -> syscall dispatcher 0x8C5381C4 (r0=0x01)
    -> table[0x01] = 0x8C530EB4
      -> 0x8C57E860 (index 20)
        -> slot 0xFD800328 -> stub 0x8C004030
          -> table 0x8C177FD8[20] = 0x8C01F3BC
             -> LCDC rectangle refresh path (0x8C01F746, framebuffer 0xACA00000)
```

- Hardware-verified public use: `(r4=-48, r5=0, r6=528, r7=320)` produces
  `x0=0, y0=0, x1=527, y1=319`, i.e. the full 528×320 panel refresh
  `[HW]`.
- The `+0x30` (48-pixel) x offset is also present in all OS drawing
  syscalls (`0x8C530B9C`, `0x8C530DDE`, `0x8C530CCE`, `0x8C530D2C`,
  `0x8C530ADE`, `0x8C5305CC`, `0x8C530FBE`, `0x8C531928`, ...), so the
  OS UI coordinate origin is 48 pixels to the right of the LCDC
  framebuffer/panel origin. Passing `x=-48` addresses physical x=0.
- Callers inside firmware: literal references to `0x8C530EB4` occur at
  229 literal-pool sites; graphical UI, dictionary and text routines call it
  after rendering (for example `0x8C429548`, `0x8C44D3CE`, `0x8C479AB8`,
  `0x8C480C38`, `0x8C487D50`, `0x8C4A2F82`, `0x8C4BEF6E`). These are
  ordinary internal callers; add-ins normally reach it through the
  syscall dispatcher.

### Related display-state helper (syscall `0x00`)

`0x8C530E38` is table entry `0x00`:

- Clears `*(int *)0x8C810C1C` if set.
- Calls `0x8C534FB6`, `0x8C4291F0`, `0x8C5324EE`, `0x8C5304A4`, and
  finishes with wrapper `0x8C57E854` (`*(0xFD800328)` index `23`).
- `0x8C534FB6` is a display/update dispatcher calling many `0x8C533xxx`
  helpers and `0x8C5324EE`/`0x8C5304A4`; it reads screen geometry through
  service wrapper `0x8C57E7D0` (`FD800328[52]`) and consumes a parameter
  block at `0x8C7B0504`. The exact UI meaning of `0x8C530E38` (flush vs
  present vs mode sync) is only partly resolved; its callee set and
  service index `23` are confirmed `[STATIC]`.
- `0x8C5304A4` reads `*0x8C810C04`, passes 0 for value 0, 1 for value 1
  and 2 for value 2 (all other values map to 1) to wrapper `0x8C57E8E4`
  (`FD800328[82]`), then copies `*0x8C810C04` to `*0x8C810C08`.

## LCDC driver and partial/asynchronous update `[STATIC]`

### Register map and sides

The driver uses the SH7724 LCDC register layout `[DOC]` at base
`0xFE940000`, with double-buffered registers mirrored at side B
`0xFE941000`. The public SH7724 manual's mirror for a third side is
`+0x2000`; the firmware only references side A and side B addresses.

| Address (side A) | Side-B mirror | Register (public name) | Observed DY800 use |
|---:|---:|---|---|
| `0xFE940000..0xFE9403FC` | — | `LDPR00..LDPRFF` palette | SH7724 palette layout from manual |
| `0xFE940400` | — | `MLDDCKPAT1R` | panel setup `0x8C03F8BE` references `0xFE940400` |
| `0xFE940404` | — | `MLDDCKPAT2R` | manual layout |
| `0xFE940410` | — | `LDDCKR` | manual layout |
| `0xFE940414` | — | `LDDCKSTPR` | `0x8C03C81A` sets/clears bit 0 around reconfiguration |
| `0xFE940418/41C/420` | `+0x1000` | `MLDMT1R/2R/3R` | `0x8C03F8BE` writes side-B `0xFE941418` |
| `0xFE940424` | `0xFE941424` | `MLDDFR` | `0x8C03E4DC` writes both sides from config bytes |
| `0xFE940428` | `0xFE941428` | `MLDSM1R` | `0x8C03E4DC` updates `OS` bit0 and high byte/`PRD` bit8 on both sides |
| `0xFE94042C` | — | `MLDSM2R` | `0x8C03E4DC` waits for `OSTRG` bit0 clear, then writes 1 to start one-shot frame |
| `0xFE940430` | `0xFE941430` | `MLDSA1R` | written both sides by `0x8C03E4DC` from config `+4`; committed by ISR from queued layer `+0x2C/+0x30` |
| `0xFE940434` | `0xFE941434` | `MLDSA2R` | written both sides by `0x8C03E4DC` from config `+8`; committed with `MLDSA1R` |
| `0xFE940438` | `0xFE941438` | `MLDMLSR` | written by `0x8C03E4DC` (line/stride configuration) |
| `0xFE940448` | `0xFE941448` | `MLDHCNR` | timing recomputation in `0x8C03E4DC`; width/horizontal character count |
| `0xFE94044C` | `0xFE94144C` | `MLDHSYNR` | timing recomputation in `0x8C03E4DC` |
| `0xFE940450` | `0xFE941450` | `MLDVLNR` | timing recomputation in `0x8C03E4DC` |
| `0xFE940454` | `0xFE941454` | `MLDVSYNR` | timing recomputation in `0x8C03E4DC` |
| `0xFE940458` | `0xFE941458` | `MLDHPDR` | partial horizontal window, written on both sides by `0x8C03E4DC` |
| `0xFE94045C` | `0xFE94145C` | `MLDVPDR` | partial vertical window, written by `0x8C03E4DC` (via base+0x458 offsets) |
| `0xFE940460` | — | `MLDPMR` | power on/off via `0x8C03E942`; setup in `0x8C03F8BE` |
| `0xFE940464` | — | `LDPALCR` | manual layout |
| `0xFE940468` | — | `LDINTR` | `0x8C03E7AE` sets/clears masks; ISR reads/clears status bits; `0x8C03CDEC` writes `UILN[10:0]` at bits 31:16 |
| `0xFE94046C` | — | `LDSR` | read by ISR; bit8 `MRS` selects inactive register side; ISR also extracts bit10 (reserved in SH7724 manual; see limits) |
| `0xFE940470` | — | `LDCNT1R` | `0x8C03C81A` checks `DE` bit0 |
| `0xFE940474` | — | `LDCNT2R` | `0x8C03E4DC` writes `MD` bit3 from config and tests `DO/ME` bits to choose frame-end interrupt/power state |
| `0xFE940478` | — | `LDRCNTR` | ISR sets/clears `MRS` bit1 to select prepared side |
| `0xFE94047C` | — | `LDDDSR` | `0x8C03E4DC` writes input data swap controls |
| `0xFE940484` | — | `LDRCR` | manual layout |
| `0xFE940800..0xFE94083C` | — | `LDDWD0R..LDDWDFR` | 16 panel data/command registers indexed by `0xFE940800 + index*4` in `0x8C03E7F8`/`0x8C03E838` (and directly in `0x8C03DA3E`) |
| `0xFE940840` | — | `LDDRDR` | `0x8C03DAC8` reads panel data |
| `0xFE940900` | — | `LDDWAR` | flush sequence in `0x8C03E8C2` |
| `0xFE940904` | — | `LDDRAR` | `0x8C03DAC8` panel read control |

- `0xFE940424` is used as a base literal by `0x8C03E4DC`; offsets
  `+0x24`, `+0x28`, `+0x2C`, `+0x30` reach `MLDHCNR`..`MLDVSYNR`, and
  the second base literal `0xFE940458` reaches `MLDHPDR` (`+0`),
  `MLDVPDR` (`+4`), `MLDPMR` (`+8`), `LDPALCR` (`+0xC`), `LDINTR`
  (`+0x10`), `LDSR` (`+0x14`), `LDCNT1R` (`+0x18`), `LDCNT2R` (`+0x1C`),
  `LDRCNTR` (`+0x20`), `LDDDSR` (`+0x24`), `LDRCR` (`+0x2C`).
- Side-B mirrors are addressed explicitly (`0xFE941418`, `0xFE941424`,
  `0xFE941430`, `0xFE941448`, `0xFE941458`); the driver keeps both sides
  consistent when programming timing/format/partial-window registers.

### Driver registration and function-pointer table `[STATIC]`

- Immediately before the function table, the descriptor block at
  `0x8C178FB4..0x8C178FC4` contains `0x8C03DDA0` (LCDC ISR), followed by
  `0x00000000`, `0x00010001`, `0x00010001`, `0x00000000`.
- Driver API table starts at `0x8C178FC8` (34 pointers, through
  `0x8C17904C`), followed by a small metadata/parameter block at
  `0x8C179050`:
  - `0x04200000` (`param_1[0]=4`, `param_1[1]=0x20` bytes in firmware
    setup: shift `4`, mask/clear byte `0x20`)
  - `0x00000480` (handler table event slot / INTEVT `0x480`)
  - `0xFF0F0000` (16-bit priority mask `0xFF0F`)
  - `0x00000100` (additional value read as `PTR_DAT_8c03c9c8[1]`,
    used with `IPRD`/`IMCR8` setup)
- Setup path `0x8C03C582` (API entry 1) implements:
  - sets global state pointer `0x8C604D30 -> 0x8C604D38`;
  - zeroes `0xB4` bytes of state through `0x8C0B14C8`;
  - stores and invokes optional enable callback at `state+0xA4`;
  - registers the LCDC ISR via service call `0x8C2695AC+0x30`
    (`0x8C173160`) with event `0x480` and record
    `{0, 0x8C03DDA0, flags}`; `0x8C173160` jumps through
    `0x8C0B5B54/0x8C0B3402`, which writes the 8-byte record
    `{handler,flags}` into `0x8C68E520 + (0x480>>2)` = `0x8C68E640`
    (`handler=0x8C03DDA0, flags=0x40000090` in the snapshot);
  - programs `IPRD (0xA408000C)` bits 7:4 from the first byte of the
    caller descriptor and writes `IMCR8 (0xA40800E0) = 0x20` (clears
    `IMR8` bit 5);
  - obtains panel geometry through a callback object and initializes
    layer state to `1`.
- Teardown `0x8C03C730` clears the interrupt-table entry via
  `0x8C2695AC+0x30` with `r4=0x480, r5=0`, masks the interrupt, and
  dispatches optional shutdown callbacks.

Main function-table entries (index/offset from `0x8C178FC8`):

| Index | Address | Observed role |
|---:|---|---|
| 0 | `0x8C03C4CA` | layer enable helper (`r4=layer`, `r5=0` calls `state+0xA4(layer,1)` and sets `state+0xA0+layer*4=1`; `r5=1/2` calls `(layer,0)` and clears it; returns 0 or -1) |
| 1 | `0x8C03C582` | driver/global init, register ISR, initial state = 1 |
| 2 | `0x8C03C730` | driver/global shutdown, unregister ISR |
| 3 | `0x8C03C81A` | panel/plane configuration; state 1 -> 2; programs panel geometry (`MLDHCNR`, side-B timing), stops/starts dot clock |
| 4 | `0x8C03CC78` | suspend/blank layer; state 2 -> 1 |
| 5 | `0x8C03CCE2` | read current layer state into `*r5`; returns 0, or `0xFFFFFFC0` if state is null or equal to 1 |
| 6 | `0x8C03CD18` | resume/activate layer; state 2 -> 3; calls `0x8C03F612` (panel command sequence 0x29) |
| 7 | `0x8C03CD82` | deactivate/suspend layer; state 3 -> 2; calls `0x8C03F634` (panel command 0x28) |
| 8 | `0x8C03D260` | submit/copy an update rectangle; validates buffers, computes geometry, programs LCDC and starts display |
| 9 | `0x8C03D984` | release layer/state 4 -> 3; power-off/reset state |
| 10 | `0x8C03D700` | queue pending buffer/update while layer state = 4; validates buffer addresses/ranges, stores pending base/end and flag `+0x3C` |
| 11 | `0x8C03CDEC` | configure US interrupt (requires layer status 2 or 3): sets per-layer byte `+0x3E=1` iff `arg[0]==3`; for layer 0 calls `E7AE(0x2000,0)`; stores callback at `+0x98`; if callback nonzero stores arg at `+0xA8`, writes `LDINTR = arg[1] << 16` and clears bit5; for layer 0 then calls `E7AE(0x2000,1)` |
| 12 | `0x8C03CE9A` | CPU fill/format-convert a layer region and start display via `0x8C03E4DC` |
| 13 | `0x8C03C542` | return current layer width/height/geometry from state |
| 14 | `0x8C03DB66` | software solid-pixel fill into a destination buffer (maps pointers without high bits set by `-0x60000000` into the P2 region); supports 16-bit and 32-bit pixel paths selected by the descriptor format field, then calls `0x8C03E8C2`; exact format-code mapping not resolved |
| 15 | `0x8C03DCDE` | small state/flag helper (sets `state+0x94 = 1` if `*param_1==0`) |
| 16 | `0x8C03DCF4` | clear/init one layer descriptor |
| 17 | `0x8C03DDA0` | LCDC interrupt handler (registered at event `0x480`) |
| 18 | `0x8C03E0CC` | same handler body with `param_1==0` dispatch; software/poll entry |
| 19 | `0x8C03E450` | display power-off helper: calls `0x8C03E942(0)` and clears bits 5:0 of `LDINTR` (`0xFE940468`) |
| 20 | `0x8C03E466` | reset command index to 0 and program `MLDHCNR/HSYNR/VLNR/VSYNR` on sides A and B from packed state fields |
| 21 | `0x8C03E4DC` | apply timing/format/partial-window/LDCNT2R, manage frame-end IRQ/power, trigger one-shot |
| 22 | `0x8C03E798` | wait for `MLDSM2R.OSTRG` bit0 (`0xFE94042C`) to clear, then write 1 to trigger a one-shot frame |
| 23 | `0x8C03E7AE` | set/clear `LDINTR` bits (`*0xFE940468`, masked by `0xEFFFFFFF`) |
| 24 | `0x8C03E7F8` | write one 32-bit word to `LDDWDnR` (`0xFE940800 + index*4`); when `param_2==1` sets bit `0x10000000` and increments driver command index; flushes when old index > 14 |
| 25 | `0x8C03E838` | same `LDDWDnR` write sequence (alternate entry) |
| 26 | `0x8C03E878` | flush driver command sequence if index > 14 |
| 27 | `0x8C03E890` | append command word `1` (stored as `0x10000001`) through `0x8C03E7F8` |
| 28 | `0x8C03E89C` | append two command-flagged words: first argument, then `0x01000000 \| second argument` |
| 29 | `0x8C03E8C2` | flush panel command sequence: writes through `0x8C03E7F8`, polls `LDSR` bits, accesses `LDDWAR`/`LDINTR`, resets driver command index |
| 30 | `0x8C03E8F4` | panel read transaction: if arg nonzero append command word 1 and flush; OR `0x01000000` into `LDDRDR`, poll `LDSR` bit1 clear, set bit0 of `LDDRAR`, poll `LDSR` bit1 clear, return `LDDRDR & 0x0003FFFF` |
| 31 | `0x8C03E942` | display power on/off by updating `LDCNT2R.DO/ME (0xFE940474)` and polling `MLDPMR.LPS[1:0] (0xFE940460) == 3` (on) or `0` (off) |
| 32 | `0x8C03E9BA` | write a pair of MLDSA values to the side selected from `LDSR` bit8 (if bit8=0 write side-B `0xFE941430/434` and set `LDRCNTR` bit1; if bit8=1 write side-A `0xFE940430/434` and clear `LDRCNTR` bit1) |
| 33 | `0x8C03E9EE` | wait helper: `0` = `MLDSM2R` bit0 clear; `0x20` = `LDSR` bit1 clear; `0x30` = `LDINTR` bit0 clear; `0x40` = `MLDPMR[1:0]==0`; `0x41` = `MLDPMR[1:0]==3` |
| extra `0x8C17906C` | `0x8C03FBE2` | panel-profile initializer: fills `0x8C604DF0`-style descriptor with 528×320 geometry (`0x210=528`, `80×4=320`) |
| extra `0x8C179070` | `0x8C03EC3A` | panel init sequence; calls `0x8C03F8BE`, programs panel commands and resets |
| extra `0x8C179074` | `0x8C03F5BA` | panel reset/command init sequence |
| extra `0x8C179078` | `0x8C03F612` | panel command `0x29` sequence |
| extra `0x8C17907C` | `0x8C03F634` | panel command `0x28` sequence |
| extra `0x8C179080` | `0x8C03F752` | panel init/setup sequence using `0x8C03F81A` (commands include `0x2A`/`0x2B`, data words) |
| extra `0x8C179084` | `0x8C03F656` | panel window/setup sequence: commands `0x2A` (column start/end), `0x2B` (row start/end), `0x2C` |
| — (not in table) | `0x8C03F8BE` | build panel timing/clock configuration block for `0x8C03EC3A`; references `MLDDCKPAT1R`, side-B `MLDMT1R`, `MLDPMR` |

### Panel command and read path `[STATIC]`

- `0x8C03E7F8`/`0x8C03E838` write a 32-bit word to
  `0xFE940800 + index*4` (`LDDWD0R..LDDWDFR`), using the index stored at
  driver state `+0x14`. Each word with `param_2==1` gets bit
  `0x10000000` (command marker); the helper calls `0x8C03E8C2` when the
  previous index is greater than 14 (after the 16th register slot).
- `0x8C03E878` performs the same flush check; `0x8C03E890` appends
  command word `1`; `0x8C03E89C` appends a pair of command words (second
  ORed with `0x01000000`).
- `0x8C03E8C2` flushes by writing 0 through `0x8C03E7F8`, polling
  `LDSR` and `LDINTR` bits, writing `LDDWAR (0xFE940900)` bit 0, and
  resetting the driver command index to 0.
- `0x8C03DAC8`/`0x8C03E8F4` perform panel reads: they set bit24 in
  `LDDRDR (0xFE940840)`, poll `LDSR (0xFE94046C)` bit1 clear, set bit0 of
  `LDDRAR (0xFE940904)`, poll `LDSR` bit1 clear, and return
  `LDDRDR & 0x0003FFFF`. If the argument is nonzero, `0x8C03E8F4` first
  appends command word `1` and flushes.
- Helper `0x8C03DA3E(layer, kind, value1, value2)` appends panel words:
  `kind=0` appends `0x10000000 | value1`; `kind=1` writes
  `0x11000000 | value2` directly to `LDDWDnR`; `kind=2` appends
  `0x11000000 | value2` (via `E7F8` with the command flag).
  `0x8C03F81A(layer, kind, v1, v2)` transforms both values with
  `(v & 0xFF00) << 2 | (v & 0xFF) << 1` and tail-calls `0x8C03DA3E`.
- `0x8C03E4DC` waits for `MLDSM2R.OSTRG` (bit0) to clear before writing 1
  to trigger one frame, matching the public SH7724 one-shot procedure
  `[DOC]`.

### Backlight/brightness and dim-state control `[STATIC]`

- Saved brightness level byte `0x8C000064` (valid levels `1..5`), mode
  flag `0x8C000070` (word, cleared by `0x8C006C4C`), dim-state byte
  `0x8C61A4F8`, and the 6-entry two-byte parameter table at
  `0x8C177EA0..0x8C177EAB` form the backlight control state.
- Brightness table bytes (`0x8C177EA0 + level*2`, `+1`):
  - index 0: `05 05`
  - level 1: `17 00`, level 2: `67 00`, level 3: `B0 00`
  - level 4: `74 02`, level 5: `AE 02`
- `0x8C020E58(value)` sends a panel command byte and `0x8C020E78(value)`
  sends a data byte. Both call `0x8C03F81A(0, 0/2, ...)`, which tail-calls
  `0x8C03DA3E`, and flush through `0x8C03DB3E(0)` after the byte, using the
  `0xFE940800` LDDWD FIFO path above.
- `0x8C0211C4(level)` accepts `1..5`:
  - If `*0x8C61A4F8 == 1` and `(0x8C070C9C() & 0x800) != 0`, it calls
    `0x8C021690(1, level)` and returns without writing `0x8C000064` or
    updating `PUDR`.
  - Otherwise it sends command `0xB9` followed by data bytes `0x00`,
    `0x8C177EA0[level*2]`, mode byte (`0xFF` when `*0x8C000070 == 0`,
    `0x0F` otherwise), and `0x08`; updates `PFC Port U data` (`0xA4050162`)
    bit1 from `0x8C177EA1[level*2]`; and stores `level` at `0x8C000064`.
- `0x8C021132(raw)` sends the same `0xB9` sequence with `raw` in place of
  the table byte, and `0x8C0211A8(bit)` clears/sets only `PUDR` bit1.
  Fade paths step through raw bytes with these helpers and a
  `0x8C01BDC0(5)` wait per step:
  - `0x8C021690(1, level)` steps from the level-1 brightness byte (`0x17`)
    up to `0x8C177EA0[level*2]` and updates `PUDR` bit1 from saved
    `0x8C000064`;
  - `0x8C0217B2(saved_level, 1)` steps down from the saved level's byte
    toward the level-1 byte.
- `0x8C0212C4` dims the display: with `(0x8C070C9C() & 0x800) != 0` it calls
  `0x8C0217B2(saved_level, 1)`, otherwise it sends the level-1 brightness
  byte directly; both paths set `0x8C61A4F8 = 1`. `0x8C021370` reads saved `0x8C000064`,
  calls `0x8C0211C4(saved_level)`, and clears `0x8C61A4F8 = 0`.
- `0x8C021844(mode)` (gateway index 116, wrapper `0x8C57E914`) acts only if
  `mode != *0x8C000070`: it sends command `0xB9` with data bytes `0x00`,
  current table brightness, `0xFF` for mode 0 or `0x0F` for mode 1, and
  `0x08`, then stores `*0x8C000070 = mode`. Gateway index 88
  (`0x8C57E8CC`) is the `0x8C0211C4` brightness setter.
- `0x8C0215C2` returns 1 when either `PUDR` bit0 (`0xA4050162`) or
  `LDCNT2R` bit0 (`0xFE940474`) is set.
- `0x8C070C9C` board/capability helper bases its result on
  `*0xFD803A14`: `0x0D86` when the word is 0, `0x0587` when 1, otherwise
  `0x0586`. Bit `0x800` (used by the dim/fade branch above) is present in
  the `0x0D86` base; further masks depend on `0x8C609204` and checks around
  `0x8C070C80`/`0x8C0A92A8`.
- Dim-timeout state: `0x8C61A79C` holds the timeout value (set to `0x3C` by
  `0x8C02D902`; `0x8C02D8D4` clamps to `0x3C..0x168`), copied to counter
  `0x8C61A798` by `0x8C02D8CA`; `0x8C61A871` gates the timer. Wake/restore
  paths `0x8C02D916` and `0x8C02DA38` call `0x8C021370`. Timeout handler
  `0x8C02DAD8` decrements `0x8C61A798` when `0x8C61A871 == 0`; when it drops
  below zero with `0x8C61A4E4 == 0` and the `0x8C61A873`/`0x8C61A87C`
  flags clear, it calls `0x8C01BDF0` and, if that returns 0, calls
  `0x8C0212C4` (dim) before querying `0x8C06D40A`/`0x8C06D42C`/`0x8C06DA5C`.
- The USB OS-update wait screen `0x8C024A5C` calls `0x8C0212C4` on its
  waiting path and the `0x8C02DA38` restore path at exit.

### LCDC interrupt handler and partial/async flow `[STATIC]`

- ISR `0x8C03DDA0` is registered for table event `0x480` and reads
  `LDINTR (0xFE940468)`:
  - Bit `0x20` (`US`, user-specified status): cleared; derives a layer
    index from `LDSR` (bit10 per firmware extraction) and reads the
    per-layer block at `state + index*0x28`.
    - If per-layer byte `+0x3E` is not `1` (not "one-shot/auto" mode),
      clears `LDINTR` bit `0x2000` (bit13 `UE`; writing 0 enables the
      user-specified interrupt; helper `0x8C03E7AE(0x2000,0)`) and calls
      the optional callback at `state+0x98` with an event record
      `{2, 0, line=LDINTR>>16, arg=state+0xA8, layer=index}`.
    - If byte `+0x3E` is `1`, status word `state+0x0C+index*4` is `1` or
      `2`, and pending flag `+0x3C` is set: clears `+0x3C`, writes queued
      `MLDSA1R/MLDSA2R` values from layer `+0x2C/+0x30` into the
      *inactive* side (side chosen from `LDSR.MRS` bit8: bit8=0
      [side A active] writes side B `0xFE941430/0xFE941434` and sets
      `LDRCNTR` bit1; bit8=1 [side B active] writes side A
      `0xFE940430/0xFE940434` and clears `LDRCNTR` bit1), stores pending
      fields `+0x4C/+0x50`, sets flag `+0x3D=1`, and calls callback
      `state+0x98` with event `{3,...}` (the callback is invoked even
      when the layer status is 2).
  - Bit `0x04` (`FS`, frame-end status): cleared; if the selected layer
    has status word `state+0x0C+index*4` equal to `1` or `2`, byte
    `+0x3E` equal to `1`, and flag `+0x3D` set, checks the prepared side
    against `LDRCNTR`/`LDSR`, updates state `+0x38/+0x4C/+0x50` and
    `state+0xB0` (current/pending buffer), and calls callback at
    `state+0x9C` with event `{0 or 1,...,layer}`. If no layer matches, it
    clears `LDINTR` bit10 (`0x400`, `FE` enable) and passes event `0` to
    callback `state+0x9C`.
  - Bit `0x01` (`VES`) and bit `0x02` (`VSS`): if either status is set,
    it is cleared and the handler returns without processing the other
    status bits.
- `0x8C03E0CC` duplicates the same handler body; it only executes when
  `param_1 == 0` and is exposed as API entry 18 (software/poll trigger).
- Partial/window support:
  - `0x8C03E4DC` programs `MLDDFR`, timing registers, `MLDSA1R/MLDSA2R`,
    `MLDMLSR`, `LDDDSR` and `LDCNT2R` on both sides from a configuration
    block; sets/clears `MLDSM1R` bit0 (`OS`) from config byte 0 and bit8
    (`PRD`) from config byte `+0x36`; when config byte `+0x36 == 1`,
    writes `MLDHPDR`/`MLDVPDR` on both sides; tests `LDCNT2R` bits0-1
    (`DO`/`ME`) to set or clear `LDINTR` bit10 (`FE` frame-end enable)
    and calls the power helper; and if config byte 0 is nonzero writes 1
    to `MLDSM2R` bit0 to trigger one partial/one-shot frame.
  - `0x8C03D260` computes and stores width/height/stride/format fields at
    layer offsets `+0x40..+0x48`; config byte `+0x24` selects the
    `LDCNT2R.MD` bit (memory vs BEU source, public SH7724 definition
    `[DOC]`); `param_2` selects update mode and whether `0x8C03E4DC`
    triggers one-shot.
  - `0x8C03CE9A` performs CPU-side pixel fill/format conversion into the
    framebuffer for the requested rectangle, then programs/starts the
    LCDC via `0x8C03E4DC`.
  - `0x8C03D700` queues the next buffer while state is 4: validates the
    buffer address range with helper `0x8C03D968`, computes end/line
    values, stores `state+0x2C/+0x30/+0x34` and `state+0xAC`, and sets
    `+0x3C=1`; the ISR commits it on user/frame interrupt.
- Public SH7724 one-shot/partial rules `[DOC]`: `PRD=1, OS=1` selects
  partial-screen one-shot; `OSTRG=1` starts one partial frame; partial
  size or offset changes are only allowed while display data is not being
  read or while stopped. The firmware implements this with
  `MLDHPDR/MLDVPDR` + `MLDSM1R/MLDSM2R` + `LDINTR` frame-end/user-line
  status and `MLDSA1R/2R` side switching.

### External interrupt mapping quirk (`0x480`) `[STATIC][DOC]`

- Firmware registration uses event index `0x480` (`0x8C179054 = 0x480`);
  handler-table entry `0x8C68E640 = {0x8C03DDA0, 0x40000090}`; priority
  field in `IPRD` bits 7:4 and mask bit `IMR8` bit5 (`IMCR8=0x20`).
- Public SH7724 manual `[DOC]` assigns INTEVT `0x480` to IrDA and `0xF40`
  to LCDC, with LCDC priority in `IPRB[11:8]`; public SH7734 assigns
  `0xC40` to LCDC. The public DP10 Linux port (`setup-dp10.c`) uses
  `INTC_VECT(LCDC, 0x480)`, `IPRD` group and `IMR8` bit5 for the LCDC
  frame-end interrupt `[DOC]`. Thus the firmware's `0x480` is a
  DP10-specific mapping, not an accidental use of the IrDA slot on a
  standard SH7724.

## Interrupts `0x780`/`0x7A0`/`0x7C0` and GPVG/R-GPVG `[STATIC][DOC]`

- `0x8C26D41C` calls `0x8C172E00(0x8C26CE40)` and installs callback
  `0x8C26CE40` at `0x8C6B42D0`.
- `0x8C172E00` registers the same trampoline `0x8C172F36` for event
  slots `0x780`, `0x7A0`, `0x7C0` through handler-table setter
  `0x8C173160`:
  - table entries `0x8C68E700/708/710 = {0x8C172F36, 0x40000080}`;
  - `IPRG (0xA4080018)` bits 3:0 set to 8 (priority);
  - `IMCR11 (0xA40800EC)` written with `0x70` (write-1-to-clear in
    `IMR11` bits 6:4, unmasking the three sources).
- `0x8C172F36` loads the callback pointer and jumps to `0x8C26CE40`.
- The accelerator block at `0xFE600000` uses command FIFO
  `0xFE604000`, interrupt mask `FE604014`, status `FE604018` and control
  `FE604024`; the full register map, packet protocol, shader/display-list
  formats and hardware behavior are documented in
  [`11-rgpvg-protocol.md`](11-rgpvg-protocol.md).
- Public SH7724 maps event codes `0x780/0x7A0/0x7C0` to 2DG and public
  SH7734 assigns `0x760` to R-GPVG; the DY800 firmware routes all three
  codes to the `0xFE600000` GPVG/R-GPVG handler and uses `IPRG` priority 8.
  This is a DP10-specific firmware mapping.

### SH7723 2DG, clock gates and interrupt routing `[STATIC][DOC]`

- The public SH7723 datasheet section 27 and SH7724 manual section 38
  document a 2D Graphic Accelerator (`2DG`); the register chapter is NDA.
  Public Linux `setup-sh7723.c`/`setup-sh7724.c` map `_2DG_TRI`,
  `_2DG_INI`, `_2DG_CEI` to INTEVT `0x780`/`0x7A0`/`0x7C0` and the same
  INTC mask bits in `IMR11`/`IMCR11` (`0xA40800AC`/`0xEC`, bits 6:4).
- The DY800 2DG/firmware event path uses the shared INTC
  `IMR11`/`IMCR11` bank: `IMCR11=0x70` unmasks in `0x8C172E00`,
  mirrored by `IMR11|=0x70` on unregister. Public SH7723/SH7724 assign
  2DG priority to `IPRI` bits 3:0 (`0xA4080020`); DY800 firmware sets
  `IPRG` bits 3:0 (`0xA4080018`) to 8 for the GPVG-trampoline events, a
  firmware-specific routing.
- DY800's board-init/storage helpers reference the block at
  `0xA4690000..0xE` (16-bit registers, 11 functions in
  `0x8C06F090..0x8C06F95B`) plus `0xA6000100`/`0xA6000120` (32-bit) and
  toggle `MSTPCR2` bits 10 and 19 and call the MMC read/write helpers
  (`0x8C02A848`/`0x8C02967A`). The `0xA4690000` block's register naming
  follows the NDA 2DG chapter. Public SH7723 clock code maps `2DG` to
  `MSTPCR2` bit 10, while public SH7724 maps bit 10 to `2DDMAC` and bit 19
  to `2DG`; DY800's simultaneous bits 10/19 toggle fits a SH7724-style
  2DG/2DDMAC pair. The GPVG/R-GPVG `0xFE600000` block's own clock gate is
  `MSTPCR2` bit 31 (`01-hardware.md`), distinct from this 2D block.

## Other graphics/video accelerator apertures `[STATIC][DOC][HW]`

| Base | Block | Observed in DY800 snapshot |
|---:|---|---|
| `0xFE600000` | GPVG / R-GPVG OpenVG accelerator | used by OpenVG/EGL/RGL drivers; command FIFO at `+0x4000`; sub-block `+0x20000` (`0xFE620000`) |
| `0xFE920000` | VEU (video engine unit) | referenced by driver code `0x8C0AD58C..0x8C0AF92C` |
| `0xFE930000` | BEU (blend engine unit) | referenced by `0x8C0AA7CC..0x8C0AC668`; sub-apertures `0xFE931000`, `0xFE932000` |
| `0xFE940000` | LCDC side A | LCDC driver; side B mirror `0xFE941000` |
| `0xFEA00010..0x001FC` | 2D-DMAC | CHSTCLR/CHPRI/CHnCTRL/CHnSWAP/CHnSAR/CHnDAR/CHnDPXL/CHnSFMT/CHnDFMT/CHnSARE/CHnDARE/CHnDPXLE; firmware drivers reference CH0 registers at `0x8C006BEE` and `0x8C007F7E` |
| `0xFE980000`, `0xFE990000` | JPU (JPEG processing unit) | referenced from `0x8C2AF8B0` and related code |
| `0xA4CD0000` | external BLT/Cmod2A UI accelerator | firmware references only at `0x8C01CEBC` and `0x8C01D10C`, reached from UI draw/blit `0x8C01F85A` `[STATIC]`; direct register access verified for 1bpp expansion/fill `[HW]` |


- 2D-DMAC destination alignment `[HW]`: a destination framebuffer at
  physical `...7FC` (4-byte aligned, not 8-byte aligned) wrote its first
  four output bytes four bytes before the supplied destination address,
  shifting the row and causing 63 mismatched samples; the LCDC framebuffer
  at `+0x30` (16-byte aligned) and a 32-byte-aligned destination were
  pixel-exact. Framebuffer destinations should be at least 8-byte aligned.
- 2D-DMAC hardware behavior `[HW]`: firmware routines `0x8C006BEE`
  (with clock wrappers `0x8C006BB0`/`0x8C006BCC`) and `0x8C007F7E`
  program CH0 registers `0xFEA00014/20/80..0x90` for RGB565 rectangle
  copies with `SFMT=DFMT=0x04200003` (line width 1056 bytes, packed
  format 3) and poll `CH0CTRL.DMAEN`. With `MSTPCR2` bits 10 and 26
  cleared, direct CH0 1:1 copies and `CH0CTRL.MX`/`MY` 2x magnification
  are pixel-exact inside LCD-framebuffer tiles. A full 240x160 RGB565 P3
  source at `0xD1000000` scales to 480x320 centered at LCD physical
  `0x0CA00030` (24-pixel margins, 528-pixel/1056-byte row stride) with
  zero mismatches over all 153,600 pixels (`P00=0xF800`, center `0x001F`);
  the low-29 alias `0x11000000` fails. This is a destination offset within
  the 528x320 framebuffer; LCDC scanout starts at the framebuffer base
  `0x0CA00000`. A full CH0 transfer takes `0xA5`/`0xA6` ticks (~5.0-5.1 ms)
  standalone (0xA0-0xA6 ticks, ~4.9-5.1 ms) and 232-250 ticks
  (~7.1-7.6 ms) during concurrent LCDC scanout. A 480x160 two-half
  partial-window pipeline shows a visible changing-frame seam.
- Direct LCDC one-shot trigger and completion `[HW]`: direct one-shot
  operation requires setting `LDINTR` bit 10 (`FE`) and uses the
  Dataplux sequence (`MLDDFR=3`, `LDRCR=0`, `MLDSA1R=fb`,
  `MLDMLSR=stride`, `MLDSM1R &= 0xFEFF`, `LDCNT2R &= ~8`,
  `LDINTR |= 0x400`, wait `MLDSM2R.OSTRG` bit 0 clear, write
  `MLDSM2R=1`). `MLDSM2R.OSTRG` bit 0 self-clears at transfer start,
  not frame end. The firmware LCDC interrupt handler clears `LDINTR`
  bit 2 (`FS`), so polling that bit alone misses completion; clearing
  `0x8C604DEC` before each trigger and waiting for `LDINTR & 4` or
  `0x8C604DEC != 0` completes every frame. Firmware config submit
  `0x8C03D260` with a full 480x320 window (`x=24,y=0`, 528-pixel
  framebuffer stride) completes one-shot in `0x3C3` ticks; a full-frame
  `x=0,y=0` 528x320 restore completes in `0x28A` ticks. Direct full
  480x320 transfers take 477-485 ticks (~14.7 ms) in steady state, with
  occasional completion latency reaching 697-958 ticks. CPU reads of
  the LCD framebuffer at physical `0x0CA00030` fault; the P2 mapping
  `0xACA00030` reads correctly.
- Heap double buffer `[HW]`: `0x8C0B0CF0(0x4B000,0)` returns a 480x320
  RGB565 OS P2-heap buffer (`0xADD3B000`, physical `0x0DD3B000`), useful
  as a scaling destination at stride 960 bytes (`DFMT=0x03C00003`).
  That size/layout is not sufficient for LCDC continuous scanout: the
  LCDC reads 528 pixels per line, so both sides need full 528x320 buffers
  (`0x52800` bytes, stride 1056 bytes). The OS P2 heap also provides a
  full-size second buffer via `0x8C0B0CF0(0x52800 + alignment,0)`, and
  `0x8C0B0C48` releases it; CPU, 2D-DMAC (`DFMT` stride 1056) and LCDC
  direct scanout all access that full-size buffer.
- Double-buffered presentation timing and the rolling bug `[HW]`: a
  300-frame timing/throughput loop with two 2D-DMAC-scaled buffers
  measured free-running average 485 ticks/frame (~14.8 ms, 67.5 fps;
  total `0x238AF` ticks) and 546-tick-paced average 547 ticks/frame
  (~16.7 ms, 59.9 fps; total `0x28158` ticks). Concurrent 2D-DMAC took
  232-250 ticks and concurrent LCDC 482-697 ticks. However, that early
  loop programmed side A's LCDC start to `0x0CA00030` and used a 480x320
  960-byte-stride side B, violating the SH7724 requirement that both
  register sides have identical values except `MLDSA1R`/`MLDSA2R`. Both
  RAM buffers still read back pixel-exact (`MIS0=MIS1=0`), but the panel
  showed a visibly rolling/wrapping image. The corrected geometry scans
  both full 528x320 buffers from their bases with stride 1056, writes the
  centered 480x320 image at base `+0x30`, and is verified stable and
  non-rolling in the EX-Boy add-in.
- Direct LCDC one-shot starts are still asynchronous to panel scan; the
  corrected continuous-mode side switching (`LDRCNTR.MRC=0`, `MRS`
  selected per frame and observed in `LDSR.MRS`) is what removes tearing
  and rolling in the live presentation path.
- VEU/BEU clock gates and function `[HW]`: the public SH7724 labels
  (bit 2 VEU0, bit 24 IrDA) do not match hardware. With `MSTPCR2` at
  baseline `0x57DFF78C`, clearing bit 2 (`-> 0x57DFF788`), bit 4 (already
  0), bit 12 (`-> 0x57DFE78C`) or bit 15 (`-> 0x57DF778C`) leaves both
  engines reading zero. Clearing bit 22 (`-> 0x579FF78C`) makes VEU
  (`0xFE920000`) registers readable (`VESWR=0x40`); clearing bit 24
  (`-> 0x56DFF78C`) makes BEU (`0xFE930000`) registers readable
  (`B0=0x300`, `B14=0x01400210`, `B160=0x420`, `B24=3`); clearing both
  (`-> 0x569FF78C`) exposes both. With bits 22 and 24 cleared, VEU
  performs a pixel-exact 1:1 240x160 RGB565 P3-to-P3 copy in `0x1F`
  ticks (quadrants `F800/07E0/001F/FFFF`) and BEU performs a 240x160
  P3-to-P3 copy in `0x22` ticks (`EV=0x00010001`), both zero mismatches.
  P3 addresses are passed directly (`0xD...`), not masked to 29 bits;
  `MSTPCR2` returns to `0x57DFF78C` afterward.

- The VEU and BEU blocks at `0xFE920000` and `0xFE930000` are
image/video processing engines separate from the LCDC/UI path and the
GPVG command stream. The public SH7724 manual gives their register maps
(`VEU0`/`VEU1` at `0xFE920000`/`0xFE924000`, `BEU0`/`BEU1` at
`0xFE930000`/`0xFE934000`, `VOU` at `0xFE960000`) `[DOC]`.
The graphics stack is the in-image LCDC driver, OS 2D UI layer and
Renesas R-GPVG OpenVG/EGL/RGL libraries; public Linux framebuffer/DRM and
SH7734 2DG display-list drivers are separate references `[DOC]`.

## Display synchronization, VEU/BEU and BLT/Cmod2A notes `[HW][STATIC]`

### LCDC timing, status and continuous side switching `[HW]`

- Live draw state: `LDDFR=3`, side-B `MLDDFR=3`, `LDCNT1R=1`,
  `LDCNT2R=3`, `MLDSM1R/MLDSM1RB=1` (one-shot, `OS=1`), `LDINTR=0`,
  `LDSR=1`, `LDRCNTR=0`, `LDRCR=0`, `LDDDSR=0`, `LDDCKR=0x3C`,
  `MLDDCKPAT1R=0x03333333`, `MLDDCKPAT2R=0x33333333`,
  `MLDMT1R/MT1RB=0x10001007`, `MLDMT2R/MT2RB=0x02011103`,
  `MLDMT3R/MT3RB=0x0A01160B`, `MLDPMR=3`, `MLDHPDR/VPD=0`.
- Timing registers: `MLDHCNR=0x00420047` (visible 528 px, total
  568 px = 71 characters), `MLDHSYNR=0x00040043`, `MLDVLNR=0x01400158`
  (visible 320 lines, total 344 lines), `MLDVSYNR=0x00020148`;
  total 195,392 dots/frame. `MLDMT1R` selects SYS16a (`IFM=1`,
  `MIFTYP=7`) and `MLDMT2R` selects 16-bit SYS timing.
- CPU `FRQCR.IFC` profile changes across `2/1/0` left
  `MLDHCNR=0x00420047`, `MLDVLNR=0x01400158`, `MLDMT1R=0x10001007` and
  `LDDCKR=0x3C` unchanged, and full display refreshes completed at each
  profile; measured refresh times varied from `0x285` to `0x402` ticks
  `[HW]`.
- Direct one-shot with heavy `LDSR`/`LDINTR` polling: `MLDSM2R.OSTRG`
  cleared in 1 tick; `LDSR.MRLS` progressed through lines 1..319
  (`0x13F`) with about 319-320 line changes; `LDSR.MRS` stayed 0.
  Completion came via `0x8C604DEC` (path `02`, occasionally `LDINTR`
  bit 2); `VSS`/`VES` status bits were not observed, and a 1000-tick
  idle poll showed no status/MRLS changes, `ST=1`, `MRS=0`.
- Continuous mode (`OS=0`) with side A/B registers separately
  programmed to two framebuffers was verified:
  - `LDRCNTR.MRC=1` auto-toggled `LDSR.MRS` (11 transitions observed in
    a 6000-tick window; later intervals were `0x211..0x212` ticks).
  - Manual `LDRCNTR.MRS` requests (`MRC=0`) changed `LDSR.MRS` at the
    next frame end: request latencies were `0x127` ticks (to side B) and
    `0x20F` ticks (to side A).
  - A 120-frame pipeline rendering into the inactive framebuffer via
    2D-DMAC and flipping `MRS` each frame completed 119 flips, no
    errors, 528-530-tick intervals (about 62 fps), total `0xF60E` ticks,
    flip-wait total `0x7886`, 2D-DMAC total `0x75E2` (max `0x10A`),
    CPU presentation total `0x765` (3%). That run's RAM readback was
    pixel-exact (`MIS0=MIS1=0`), but its displayed image rolled: it
    programmed side A's start to `0x0CA00030` and side B with 960-byte
    stride, while the panel's visible width is 528 pixels. The SH7724
    requires all double-buffered registers except `MLDSA1R`/`MLDSA2R` to
    match on both sides.
  - Corrected continuous double-buffering uses two full 528x320 buffers
    with stride 1056 on both sides, `MLDSA1R` at each buffer base, and the
    centered 2D-DMAC output at base `+0x30`. The panel window is programmed
    once for 528x320, `MLDSM1R.OS=0`, and `LDRCNTR.MRC=0` with per-frame
    `MRS` requests. This produces a stable non-rolling image and was
    verified on XD-G4800 in EX-Boy while running a GBA ROM.
  - Sending the panel-window command every frame while scanout is active
    stalled it for about 259 ticks per frame (31 fps, 26% CPU); sending it
    once before continuous scanout removes the stall.
  - Side-switching is atomic at frame completion and avoids the
    asynchronous one-shot start that tears moving content. Restoring
    the LCDC registers and invoking the firmware full display update
    returned `RC=0`, `DONE=1`, `T=0x2FC`.

### VEU RGB565 scaling and filtering `[HW]`

- With `MSTPCR2` bits 22/24 cleared (`0x569FF78C`), VEU and BEU
  readbacks expose `VEU=0x40,0x00A000F0,0x00060301` and
  `BEU=0x40,3`; both clocks restore to `0x57DFF78C`.
- VEU RGB565 output:
  - 240x160 1:1 P3->P3: 31 ticks, zero mismatches, quadrant samples
    `F800,07E0,001F,FFFF`.
  - 240x160 -> 480x320 2x into OS-heap physical SDRAM: 164 ticks,
    interior zero mismatches, exact quadrant samples, 0x63C
    interpolated boundary pixels, CRC `0xDE5FE0DC`.
  - 240x160 -> 320x240 4/3 into P3 SDRAM: 59 ticks, interior zero
    mismatches, exact quadrant samples, 0x45C boundary pixels.
  - `VRPBR` 32 vs 64 at 2x: 164 ticks, interior zero mismatches, CRC
    changed (`0x51373B68`), boundary pixel count changed from 0x63C to
    0x129C.
  - LPF 3-tap on alternating columns: 69 ticks, 35,264 non-source
    interior pixels, gray samples `0x7BEF`; 5-tap: 77 ticks, same gray
    samples. On a single-column impulse, 3-tap produced
    `0x39E7,0x7BEF,0x39E7` at x-1/x/x+1 while 5-tap produced
    `0x39E7,0x5AEB,0x39E7`, matching 1-2-1 and 1-4-6-4-1 kernels.
  - Deblocking (`VFMCR=0x300`, 3-tap): 69 ticks, 320 changed pixels at
    a vertical step, samples `0x39E7,0xBDF7,0xFFFF`; median
    (`VFMCR=0x10000`): 71 ticks, only the isolated white pixel became
    `0x0000`.
- VEU and 2D-DMAC 2x scaling concurrently: VEU solo 164 ticks, 2D-DMAC
  solo 164 ticks, concurrent total 321 ticks with both outputs
  verified; the engines do not overlap memory-bound scaling (shared
  SDRAM bandwidth).

### BEU blending, compositing and direct LCDC handshake `[HW]`

- 240x160 RGB565 P3->P3 copy: 34 ticks, `EV=0x00010001`, zero
  mismatches.
- 64x64 fixed layer-alpha red-over-green blend: alpha 0 -> `0x07E0`,
  `0x80` -> `0x8400`, `0xFF` -> `0xF800`, uniform output in 6 ticks.
- Three-layer compositing (`LAY=0`, child sizes 32x32 and 16x16 at
  `(0,0)` and `(16,16)`): 4 ticks, zero mismatches over 64x64;
  samples `P44=0xF800`, `P2020=0x07E0`, `P4040=0x001F`.
- Transparency keying (`BPCCR0.SAPE21=1`, `BPCCR21.AP=0` with RGB565
  white compare value): white child pixels became transparent (parent
  green showed) while red remained opaque, zero mismatches. With
  `BBLCR0.AMUX2=1` on RGB565 (no pixel alpha), alpha falls back to 255
  so the child remained opaque even with `V2AP=0`.
- Direct BEU output mode `BBLCR1.MT=0b100` (LCDC): with `BESTR` started
  the BEU remained busy waiting for LCDC (`BSTAR=1`, `BEVTR=0`) and
  LCDC `LDCNT2R=3` stayed unchanged; `BESTR=0` plus reset returned
  status/event to 0. Full coupled BEU->LCDC refresh was not run.
- BEU and 2D-DMAC 1:1 240x160 concurrency: BEU solo 34 ticks, DMAC solo
  39 ticks, concurrent total 63 ticks; source and both destination CRCs
  matched (`0x5A4FE93C`).

### IFC/SFC scaling of VEU, BEU and 2D-DMAC `[HW]`

Three FRQCR profiles with unchanged PLL/BFC/P1FC/BSC/timings: stock
`0x0F202203` (`IFC=2,SFC=2`), `0x0F102203` (`IFC=1,SFC=2`) and
`0x0F101203` (`IFC=1,SFC=1`). Accelerator module clocks were enabled only
after the profile was applied and gated again before stock restore; all
completion was polled with interrupts masked. All outputs were verified
with zero mismatches.

| Workload (ticks) | Stock | IFC=1, SFC=2 | IFC=1, SFC=1 |
|---|---:|---:|---:|
| BEU 240x160 1:1 copy | `0x22` (34) | `0x22` (34) | `0x1A` (26) |
| VEU 240x160 -> 480x320 2x | `0x94` (148) | `0x96` (150) | `0x99` (153) |
| 2D-DMAC 240x160 -> 480x320 2x | `0xA0` (160) | `0xA2` (162) | `0x9B` (155) |
| CPU work solo | `0x59` (89) | `0x2C` (44) | `0x2C` (44) |
| CPU + VEU (CPU / accelerator) | `0x59` / `0x8B` | `0x2C` / `0x91` | `0x2C` / `0x93` |
| CPU + 2D-DMAC (CPU / accelerator) | `0x58` / `0x98` | `0x2D` / `0x9E` | `0x2C` / `0x96` |

- BEU copy time decreases from 34 to 26 ticks (about 1.31x faster) when
  `SFC` changes from 2 to 1 at `IFC=1`; `IFC=1,SFC=2` is unchanged from
  stock.
- VEU 2x scaling (`148 -> 150 -> 153`) and 2D-DMAC 2x scaling
  (`160 -> 162 -> 155`) show no SFC gain beyond about 3% variation.
- Concurrent CPU work remains at the solo `0x2C` tick time at `IFC=1`;
  accelerator completion ticks with CPU overlap are within a few ticks of
  the standalone values. R-GPVG was not measured under these profiles.

### BEU alpha sweep, three-layer mixing, ROP2 and OSD CLUT `[HW]`

- 64x64 red child (`0xF800`) over green parent (`0x07E0`) layer-alpha sweep
  produced `07E0` (`01`), `2700` (`20`), `4600` (`40`), `7C00` (`7F`),
  `8400` (`80`), `C200` (`C0`) and `F800` (`FF`); setting both `V1` and
  `V2` to `0x80` produced the same `0x8400`.
- Three-layer independent alphas: with `BBLCR0=0x0040C0FF` and three
  64x64 sources `s0=blue 0x001F`, `s1=green 0x07E0`, `s2=red 0xF800`,
  the output pixel was `0x3C86` in 8 ticks.
- `BPROCR=0x80000000 | op` selects ROP2 operations using parent
  `0x5285` and child `0x1887`: with layer alpha `0xFF/0xFF`, `op=0`
  produced `0x732D`, `op=1` (`replace`) produced `0x1887`, `op=2`
  produced `0x3A1E`; with both rates `0x80` the corresponding outputs
  were `0x3986`, `0x0843`, `0x191F`.
- Blending toward a constant white child (`0xFFFF`) over `0x5285`
  with child alpha `0x40/0x80/0xC0` produced `0x7BEC/0xAD52/0xD6B9`
  (brightness-style blend through the normal alpha path).
- OSD 8bpp CLUT at `0xFE933000` (256 dwords, `A[31:24] R[23:16] G[15:8]
  B[7:0]`) worked with source `BSIFR=0x3000`: index 0 (A=0) left the
  parent green `0x07E0` visible, index 1 produced opaque red `0xF800`,
  index 2 (50% green) over green produced `0x07E0`, index 3 produced
  opaque blue `0x001F`, and index 4 produced opaque white `0xFFFF`
  (4 ticks, `EV=0x00010001`). The original CLUT was restored.

### BEU indexed layers, palette switching and hybrid rendering `[HW]`

- A full 240x160 8bpp indexed OSD source (`BSIFR=0x3000`, pitch 240,
  `BTPSR=(160<<16)|240`, 256-entry CLUT at `0xFE933000`, `BBLCR1=0x02010000`
  selecting input 3 as parent, `BPKFR=0x00000806`) produced a pixel-exact
  RGB565 layer (`MIS=0`, `EV=0x00010001`): configuration `2` ticks,
  engine `0x3A` ticks, full 256-entry CLUT write `1` tick, 16-entry write
  `0` ticks. A second RGB565 child/indexed-parent pass with
  `BBLCR0=0x400000FF` (CLUT alpha) and `BBLCR1=0x00010000` kept index 0
  transparent and replaced nonzero indices from another 256-entry palette
  (`MIS=0`, `EV=0x00010001`, config `2`, engine `0x65` ticks; 256-entry
  reload `2` ticks).
- Reloading only 16 CLUT entries for a layer whose indices are all below
  16 produced a pixel-exact result (`MIS=0`, engine `0x3A` ticks), so
  partial palettes work when the source index range is bounded. Two
  240x80 indexed passes with separate 16-entry palettes (scanline palette
  split) were pixel-exact (`MIS=0`) in `0x41` ticks total with `2` ticks
  of palette writes; a CPU two-pass expand equivalent took `0xFC` ticks.
- A 17-step alpha sweep through the CLUT alpha byte (red `0xF800` over
  green `0x07E0`, alpha values `0x00,0x10,...,0xFF`, `BBLCR0=0x400000FF`)
  produced:
  `07E0,1780,2700,3680,4600,5580,6500,7480,8400,8B80,9B00,AA80,BA00,C980,D900,E880,F800`.
  Interpolation was monotone with exact endpoints and `0x8400` at alpha
  `0x80`; 8 of the 17 values differed from an 8-bit expanded rounded
  reference by at most 5 component units, reflecting BEU internal rounding.
- 64x64 blending toward white (`0xFFFF`) and black (`0x000000`) over
  parent `0x5285` across 17 alpha steps tracked the expected monotone
  ramps; against the same rounded reference, white differed in 7 of 17
  steps and black in 5 of 17, both with maximum 8-bit-expanded component
  difference `8`. All six legal `LAY[2:0]` orders selected the expected
  front layer among red/green/blue 32x32 inputs (`6/6` matches).
- Indexed child placement was verified at `(40,20)` and at clipped
  `(200,120)` for a 160x120 child over a 240x160 parent; both outputs
  matched the expected parent/child composition including right/bottom
  clipping (`MIS=0`).
- Hybrid 240x160 workload (600 8x8 8bpp tiles plus 128 16x16 keyed 8bpp
  sprites):
  - CPU direct RGB565 background took `0x1BA` ticks and direct keyed
    sprite composite took `0x17C` ticks (`0x336` total). A separate 4bpp
    direct tile decode baseline took `0x8F` ticks; 8bpp index-to-RGB565
    expansion took `0x106`.
  - Hybrid CPU index composition plus BEU indexed expansion and BEU
    indexed sprite blend took `0x13C` ticks total: tile index copy `0x53`,
    sprite index copy `0x45`, BEU configuration/engine stages `0x03` and
    `0x3A` for the background expand, and the remaining `0x67` for the
    sprite blend stage (palette reloads measured `0`). The hybrid full
    frame compare reported `0x1600` (5632) differences, exactly the area
    outside the 128 sprite rectangles where nonzero stale index data
    remained; the controlled indexed overlay cases above were `MIS=0`.
- Direct BEU-to-LCDC output attempt with `BBLCR1.MT=0b100` (`528x320`
  RGB565 source/output) left `BSTAR=1`/`BEVTR=0` after start. Starting an
  LCDC one-shot update (`LDCNT2R=0x0B`) cleared BEU busy within 1200 ticks
  but `BEVTR` remained 0; no completed coupled BEU-to-LCDC event was
  observed, and registers were restored.

### 2D-DMAC 1:1 copy workloads `[HW]`

- With `MSTPCR2` bits 10 and 26 cleared and positive P3 strides
  (`SFMT/DFMT = (line_bytes << 16) | 3`), channel 0 was programmed via
  `CHSTCLR=1`, `CHPRI=0x11111111`, `CH0SAR/CH0DAR/CH0DPXL/CH0SFMT/CH0DFMT`,
  then `CH0CTRL=old|0x80000000` followed by `old|0x80000001`; bit 0
  clearing indicated completion. Registers were restored afterward.
- `CHnDPXL` packs the horizontal pixel count in bits `31:16` and the
  vertical pixel count in bits `15:0` `[DOC]`; swapping the two fields
  produces wrong geometry and destination overflow despite the transfer
  completing normally.
- 600 8x8 RGB565 copies from a 240x160 source (stride 480 bytes,
  `SFMT=0x01E00003`) to a 320x240 destination (stride 640 bytes,
  `DFMT=0x02800003`) completed in `0x191` ticks with `BAD=0`, `MIS=0`.
- 128 16x16 copies between the same surfaces (`DPXL=0x00100010`) took
  `0x97` ticks with `BAD=0`, `MIS=0`.
- For these RGB565 1:1 copies, `CH0CTRL` extra bits `0x500` and a
  negative-stride source layout caused pixel mismatches; `ctrl_extra=0`
  with positive strides was pixel-exact.
- For 16 separate 8x8 dirty-tile updates between RGB565 buffers, a cached
  CPU copy loop took `0x05` ticks versus `0x0C` ticks for 16 2D-DMAC
  launches, all of which completed (`BAD=0`). At 8x8 granularity the
  per-launch setup dominates `[HW]`.

### R-GPVG blit workloads, affine draw and 8bpp source formats `[HW]`

- Selector-65 8x8 RGB565 blit workload (240x160 source to 320x240
  target): a single blit reported submission `0x0B` ticks and wait 0;
  600 serial blits took `0xCB6` ticks and 600 batched in groups of four
  took `0xA8C` ticks (about 17% less), both pixel-exact (`MIS=0`).
- 128 16x16 selector-65 sprite copies were pixel-exact (`MIS=0`) in
  `0x2B4` ticks serial and `0x23C` ticks batched by four. The CPU
  RGB565 opaque copy baseline over the same 128 sprites took `0xD9`
  ticks; a CPU transparent-key (skip one bit pattern) baseline took
  `0x215` ticks. The selector-65 copies themselves are opaque; no
  source colour-key mode was exercised.
- A complete 128-sprite 16x16 selector-65 grid with event
  clear/flush/wait and credit reset per batch was pixel-exact (`MIS=0`)
  for batch sizes `1/2/4/6`, taking `0x2A1/0x25E/0x23D/0x232` ticks. A
  batch of `8` was not run because the per-draw credit cost `0x26`
  exceeded the `0x104` credit window (`8*0x26 = 0x130`).
- 2D-DMAC raw copies were faster than GPU blits for equal small
  rectangles (600 8x8: `0x191` vs `0xCB6`/`0xA8C`; 128 16x16: `0x97`
  vs `0x2B4`/`0x23C`). 2D-DMAC does not perform the same keyed/
  conversion work as Cmod2A in those tests.
- Affine image draw: selector 66 on a 320x240 target (`ctx+8=0x1F00`,
  image-matrix mode `0x1401`, identity reset via selector 21) with a
  240x160 pattern source produced no pixels when rotated 90 degrees
  without translation (`N=0`). Applying selector 25
  `translate(+160.0, 0)` (float `0x43200000,0`) **before** selector 28
  `rotate(90.0 degrees)` (float `0x42B40000`) produced a complete
  rotated image: `N=0x8BFF` non-background samples, bounding box
  `(0,16)..(159,239)`, 0x2F5 ticks, and every non-background pixel
  matched the mapping `dst(x,y)=src(239-y,159-x)` (`MROT=0`; the
  background sentinel `0x1234` also occurs once in the source pattern).
  Reversing the order (rotate then translate) produced `N=0`, and the
  target size registers read `ctx+0xBB4=0x140`, `ctx+0xBB8=0xF0`.
- Selector-66 scale `2x` on a 240x160 source/target rectangle produced
  the exact nearest mapping `dst(x,y)=src(x>>1,y>>1)` (`MIS=0`) in
  `0x93` ticks total (submission `0x19`, wait `0x78`). Translation
  `(120,80)` followed by `30`-degree rotation rendered `0x1CEF`
  non-background pixels in `0x2FDF` ticks (not pixel-compared). A CPU
  scale-2 baseline from 128x128 to 240x160 took `0x167` ticks.
- 8bpp source formats tested through selector 65 with a 224x160 source
  and RGB565 target (sample x values `0,1,2,3,7,8,15,16,31,32,63,128`):
  - Format 6 produces grayscale RGB565 by direct bit reduction:
    `R=x>>3`, `G=x>>2`, `B=x>>3`, giving
    `0000,0000,0000,0000,0020,0841,0861,1082,18E3,2104,39E7,8410`.
  - Format 10 produces grayscale RGB565 with a non-linear transfer:
    `0000,0861,10A2,18E3,2965,3186,4228,4228,630C,630C,8C51,BDF7`.
    The green channel closely matches sRGB encoding of linear
    intensity `x/255` (e.g. `x=1 -> 0x0861`, `x=63 -> 0x8C51`,
    `x=128 -> 0xBDF7`), with 5-bit R/B and 6-bit G quantization.
  - Format 11 returned `0xFFFF` for every sampled value in
    `0..128` (12 samples).
  - Formats 6/10/11 use fixed conversions in the selector-65 path:
    format 6 direct-bit-reduction grayscale, format 10 sRGB-like
    grayscale and format 11 constant `0xFFFF`. Static LUT upload packets
    (`A0FF2000`) serve gradient/LUT fill (`0x8C270752`) and bit-mask
    expansion (`0x8C2709E2`).
- Static analysis of the R-GPVG library surface also identifies an
  OpenVG-style path-object API: path create/clear/destroy/capability and
  append/modify data selectors `36..43`, path draw selector `50`
  (`1=stroke`, `2=fill`, `3=fill+stroke`), and segment/glyph selectors
  `72..78`. Path fill dispatches through table `0x8C29A54C` to
  `0x8C281912` and path stroke to `0x8C281C64`; the primary handlers use
  whole-path estimator/builder `0x8C27AA64`/`0x8C27AAC8` and fall back
  to chunked `0x8C281A56`/`0x8C281DEE` (`0x8C27ACD0`/`0x8C27AD6C` and
  `0x8C27B198`/`0x8C27B1E6`) when the work-slot check returns status
  `1`. Both use path matrix mode `0x1400` and the active fill/stroke
  paint objects. Path create,
  append, destroy and selector-50 fill mode `2` were hardware-exercised:
  12/24/200-triangle compound fills at 320x240 completed with fresh `S3`
  in about 5/5/16 ms, while 64 identical triangles took about 29 ms as
  64 separate draws versus about 478 ms as one compound path. Large
  batched paths (`N=100` at 320x240, `N=500+`) and 200-triangle pattern
  paint returned context error `0x1002`; `N=1000/3000` appended valid
  counts but selector 50 returned in about 3/9 ms with cost `1`. A strict
  4-triangle check left 940 boundary/interior mismatches that were not
  separated from edge anti-aliasing. Stroke, fill+stroke, pattern-paint
  output pixels and selectors `72..78` remain unverified on hardware.
  The internal `VG_GPU_*` names in the R-GPVG library describe internal
  shader/display-list control; the SH7268/SH7269 `TRI`/texture Image
  Renderer is a separate hardware block. Static analysis of the normal
  image-draw path also indicates a single image quad can use a 3x3
  projective transform through image matrix mode `0x1401`; a nonzero
  third-row matrix completed with fresh `S3` and zero error; selector-66
  projective output matches the pixel-centre inverse homography except
  boundary anti-aliasing pixels. Identity pattern fill is pixel-exact
  for a small 2-triangle path, affine pattern transforms through
  fill-paint matrix `0x1402` are verified, and selector-22 diag(0.5,0.5)
  confirms pixel-centre sampling (`2x+1`). Pattern paint remains
  affine-only through firmware matrices; the raw 3-word perspective
  TX state path is not yet verified. Details are in
  `11-rgpvg-protocol.md`. R-GPVG fill throughput is about 5.9-7.1 Mpx/s
  (`~3.2 ms` per `160x120` full frame), with per-submission CPU/state and
  S3 synchronization dominating small-triangle workloads (`~0.7 ms` per
  independent textured triangle); scanline edge-buffer limits follow the
  Renesas US9672643/JP2013015952A band model `align_up(8+2*E,64)`, while
  the firmware `444/508` limits are band guards rather than the 12-bit
  hardware `MAXECNT` field. The per-subline work-buffer layout has been
  decoded and CPU-generated span buffers submitted directly through
  `0x8C26FA84` pixel-identically; on eight tiled independently textured
  triangles this hybrid measured ~0.50 ktri/s versus ~0.96 ktri/s for
  the same-loop path baseline (earlier ~1.4 ktri/s), because uncached P3
  span generation/writes plus state and synchronization dominate. Raw
  FIFO two-slot batching reduces only the completion fence (about 6-9%
  on tested 64x48 workloads). Direct rectangles do not need work-buffer
  spans when the `0x8C26EDE0` fill-state setup precedes `0x8C26EE5E`/raw
  `D8000000`; batched 512-rectangle workloads reached ~81 krect/s
  (`15.6 Mpx/s`) stock and ~95 krect/s (`18.2 Mpx/s`) at `IFC=1/SFC=1`
  with pixel-identical output. Patching `VAD_EDCLR` to `0` alone blanks
  edge coverage, but setting `VG_RENDERING_QUALITY` (`0x1103`) to
  `0x1200` or `0x1201` disables AA coherently in the pixel shader and
  RMR0/EDCLR; hard-edged triangles render correctly and solid path fill
  took ~17-20% fewer ticks than `0x1202` (pattern fill ~6-7% fewer).
  Selector-66 textured image draws and image-paint modes
  `VG_DRAW_IMAGE_MULTIPLY` (`0x1F01`) / `VG_DRAW_IMAGE_STENCIL`
  (`0x1F02`) with a 64x64 A8 (`0x0B`, 8 bpp) triangle mask and RGB565
  pattern are pixel-exact (with image/fill-paint matrices independently
  controllable after compensation), but they use work-slot edge-buffer
  coverage (`NZ=0x120`, `MAXE=2` after a pre-zeroed reference draw), so
  they are not work-buffer-free. A `931`-tick 32-draw stock measurement
  (~1.13 ktri/s) was therefore still on the work-buffer path.
  A raw `D8000000` rectangle is work-buffer-free for textured
  triangles when the pixel state omits `WRENB` (`RMR0=0x80121111`,
  `ESR0=0x1818`, `ESR1=0x001C`), uses `0x8C26E3AA` source/mask
  coordinate setup with rectangle-local coordinates and a one-pixel
  mask margin, re-uploads the captured `0x1F01` image program, and
  supplies TX0 fractional offsets through `A001080C` (`US0R0`/`VS0R0`,
  applied after the linear transform and floor-sampled, defaults
  `0.5f/0.5f`; TX1 is unaffected). Identity A8 triangle mask plus
  arbitrary affine RGB565 TX0 transforms (rotation, shear, scale,
  translation and combinations) are pixel-exact with both work buffers
  zero before and after; non-identity affine mask transforms are not
  exact because TX1 lacks a fractional offset register. On the same
  pixel-exact identity-mask affine-texture workload, direct submission
  took about `0.63 ms/triangle` versus about `2.57 ms/triangle` for
  serialized selector-66 draws (~4.1x); with per-triangle A8 mask
  generation and cache clean/upload (~`3.76 ms/mask`) the comparison is
  about `4.34` versus `6.34 ms/triangle` (~1.46x).
  Generic blend `0x2004` is `DST_IN`, not multiply (`0x2005`), and is
  unrelated to image-paint multiplication.
  Validated IFC/SFC profiles improve the raw path/triangle workload from
  ~1.07 ktri/s stock to ~1.80 ktri/s (`IFC=1/SFC=1`), still dominated by
  CPU span generation/writes and per-triangle state submission. Details
  are in `11-rgpvg-protocol.md`.

### External BLT/Cmod2A accelerator `[STATIC][HW]`

- `0x8C01CEBC` and `0x8C01D10C` directly reference `0xA4CD0000`;
  both are called from the UI draw/blit path `0x8C01F85A`. Direct
  register access works when `MSTPCR2` bit 2 is cleared.
- Static sequence: read/modify control at `0xA4CD0000` preserving bits
  9:8 (`&0x300`), OR `0x00010020` (transparent path) or `0x00010000`
  (opaque path), program `+0x04..+0x1C`, call
  `SynchronizeDataOperation`, set `0x8C61A4E4=1`, call sync helper
  `0x8C2695B4`, then set bit 0 and poll bit 24 of `0xA4CD0000`;
  completion clears `0x8C61A4E4`. `0x8C01D10C` also writes
  `0xA4CD0070`; source/destination state uses
  `0xACB9CC60`/`0xACBEF460`, framebuffer base `0xACA00000`, row offset
  `x*2 + y*0x420`.
- Live register baseline before direct tests read control
  `0x01010020`, colors at `+0x04` and `+0x70`, source addresses
  `0x0FEE2F00`, size `0x00080010`, destination address `0x0CA003CC`,
  and area `0x02100140` (`(528<<16)|320`); all 27 captured registers
  were saved and restored, with `MSTPCR2` restored to `0x57DFF78C`.
- Direct tests confirmed the programming model:
  - `MSTPCR2` bit 2 gates the block.
  - Control bit 0 starts, bit 24 reports completion, bit 16 is set in
    the working control values, and bit 5 selects transparent (`1`) or
    opaque (`0`) 1bpp expansion.
  - Color words at `+0x04` (foreground) and `+0x70` (background) use
    `0x02000000 | ((rgb565 & 0xF800)<<5) | ((rgb565 & 0x07E0)<<3) |
    (rgb565 & 0x001F)`; `+0x08`/`+0x10` hold character and mask source
    addresses masked to `0x0FFFFFFF`, `+0x0C=(w<<16)|h`, `+0x14` is
    the destination framebuffer physical address masked to
    `0x1FFFFFFF`, `+0x1C` is the `528x320` area, and `+0x18` was 0.
  - For 1bpp expansion, the character bitmap selects foreground
    (`bit=1`) or background (`bit=0`); the mask bitmap gates writes in
    transparent mode. Tests with 16x8 sources: transparent mode on an
    asymmetric glyph produced 20 foreground pixels, 0 background and
    108 untouched pixels; opaque mode produced 20 foreground and 108
    background. With all-one character and alternating mask, 64
    foreground and 64 untouched pixels were written; with alternating
    character and all-one mask, 64 foreground and 64 background pixels
    were written. A 64x64 all-one opaque glyph filled uniformly in
    `0x41` ticks (`BAD=0`).
- 1bpp workload results:
  - 600 8x8 tiles: CPU LUT baseline `0x70` ticks, Cmod2A `0x24B` ticks
    (about 5.3x slower than the optimized CPU loop), `CM_BAD=0`,
    `MIS=0` pixel-exact over 240x160.
  - 128 16x16 transparent sprites over a 240x160 false-color background:
    CPU baseline `0x117` ticks, Cmod2A `0x1C9` ticks (about 1.63x
    slower), `BAD=0`, `MIS=0`. The CPU baseline must skip transparent
    bits (preserve destination) to match Cmod2A, including where
    sprites overlap. Single 16x16 transparent blits at x=0 and x=1
    were also pixel-exact (`MIS=0`).
  - Per-call completion/poll latency was 1-4 ticks for small glyphs;
    the fixed-function engine is slower than an optimized CPU path for
    these small sprites/tiles due to per-operation programming and
    completion polling.
- Cmod2A is a distinct external BLT block; hardware-verified scope covers
  1bpp source expansion, fill, mask gating and the recorded register
  fields.

## Internal OS graphics APIs usable without a custom driver `[STATIC]`

### Publicly reachable syscalls for graphics/UI (`0x00..0x12`)

All entries are in the public syscall table `0x8C5B6DC0`; the dispatcher
does not check arguments or index bounds. The OS UI functions below use
the 528×320 16-bit RGB565 framebuffer and an x-origin offset of `+0x30`
(48) in hardware coordinates; the OS `PEN`/drawing state is reached
through helpers around `0x8C530412`/`0x8C53089C`, with related pen/colour
words stored around `0x8C5B6234`/`0x8C5B623A`.

| Syscall | Entry | Verified behavior `[STATIC]` |
|---:|---|---|
| `0x00` | `0x8C530E38` | display/update state helper: clears `0x8C810C1C`, calls `0x8C534FB6`, `0x8C4291F0`, `0x8C5324EE`, `0x8C5304A4`, wrapper `0x8C57E854` (`FD800328[23]`) |
| `0x01` | `0x8C530EB4` | screen refresh rectangle; builds `(x+0x30,y,x+0x30+w-1,y+h-1)` and tail-calls `*(0xFD800328)` index `20` |
| `0x02` | `0x8C530CB4` | rectangle/line-width primitive via `0x8C530B9C`: clips to `0x0FFF` mask, draws through `0x8C530500`, repeats for 1-pixel dimension with width count from stacked arg |
| `0x03` | `0x8C530DDE` | draw rectangle with style bytes `{2,4,1,1,1}` via `0x8C530500` |
| `0x04` | `0x8C530CCE` | draw rectangle with style bytes `{2,2,2,3,0,0}` via `0x8C530500` |
| `0x05` | `0x8C530D0A` | draw rectangle from `(x,y)` to `(x+w-1,y+h-1)` with style `4` via `0x8C531928` |
| `0x06` | `0x8C531928` | rectangle draw with explicit endpoints `(x0,y0,x1,y1)` and style byte |
| `0x07` | `0x8C530A70` | mode/state helper: calls `0x8C53047E` and wrapper `0x8C57E7A0` (`FD800328[26]`) |
| `0x08` | `0x8C531964` | in-place color remap/inversion in a rectangle: maps indexed pixels through tables at `0x8C5B6234/0x8C5B623A`, swaps two pen colors |
| `0x09` | `0x8C530D2C` | checkerboard/dither fill in rectangle using current pen value from `0x8C530412` |
| `0x0A` | `0x8C53097C` | solid fill rectangle with current pen colour via `0x8C53089C` |
| `0x0B` | `0x8C530ADE` | clip requested rectangle to screen bounds (service `FD800328[52]` screen dimensions) and pass to `0x8C57E878` (`FD800328[11]`) with extra arg |
| `0x0C` | `0x8C5305CC` | draw beveled/border rectangle: outer style `{4,2}`, optional inner style `{3,2}` and colour/pen argument via `0x8C5304D4` |
| `0x0D` | `0x8C5315D8` | calls `0x8C5315BC(x+0x30, 1, 1, 0)` |
| `0x0E` | `0x8C531816` | calls `0x8C5315BC` with mode `1` or `2` depending on arg |
| `0x0F` | `0x8C5317FE` | calls `0x8C5315BC` with mode `3` |
| `0x10` | `0x8C530650` | clamps rectangle to screen size (`FD800328[52]`) and manipulates the 128-entry table pointed to from `0x8C817490` through wrapper `0x8C57E884` (`FD800328[13]`) |
| `0x11` | `0x8C53073C` | consumes the first entry of the 128-entry table pointed to from `0x8C817490` through wrapper `0x8C57E848` (`FD800328[15]`), shifts the remaining 127 entries down and zeroes the last slot |
| `0x12` | `0x8C535298` | selects a value from its first byte (`0x0A`→250, `0x14`→500, `0x28`→constant, else 125), calls `0x8C53547C` unless `*0x8C7E8C58 == 1`, then masks and passes the second word to `0x8C535484` |

Key service-table wrappers used by the display/UI layer (slots resolve
through in-image gateway table `0x8C177FD8`; see `10-rsram-services.md`):

| Wrapper | Table / index | Used for |
|---|---|---|
| `0x8C57E7D0` | `FD800328[52]` | query screen dimensions (528×320) |
| `0x8C57E7A0` | `FD800328[26]` | syscall `0x07` mode helper |
| `0x8C57E7DC` | `FD800328[104]` | display/update helper |
| `0x8C57E7E8` | `FD800328[25]` | display/update helper |
| `0x8C57E830` | `FD800328[112]` | rectangle submission service, one of two mode-selected paths in `0x8C530500` |
| `0x8C57E83C` | `FD800328[48]` | rectangle submission service, the other mode-selected path in `0x8C530500` |
| `0x8C57E848` | `FD800328[15]` | syscall `0x11` table consume |
| `0x8C57E854` | `FD800328[23]` | display/update flush (`0x8C530E38`) |
| `0x8C57E860` | `FD800328[20]` | syscall `0x01` refresh rectangle |
| `0x8C57E878` | `FD800328[11]` | clipped rectangle/update service (`0x8C530ADE`) |
| `0x8C57E884` | `FD800328[13]` | screen-clamped rectangle push (`0x8C530650`) |
| `0x8C57E8C0` | `FD800328[84]` | rectangle paint/line helper |
| `0x8C57E8D8` | `FD800328[86]` | rectangle paint/line helper |
| `0x8C57E8E4` | `FD800328[82]` | display/update state notification |

The slot values at `0xFD800xxx` store gateway stubs rather than direct
function pointers. Table `0x8C177FD8` (117 entries) dispatches the display
wrappers to in-image implementations. Selected resolved targets:
`0x8C57E860` (`FD800328[20]`) → `0x8C01F3BC`; `0x8C57E7D0` (`[52]`) →
`0x8C006E10`; `0x8C57E854` (`[23]`) → `0x8C01F296`; `0x8C57E7C4` (`[24]`)
→ `0x8C006D28`; `0x8C57E7E8` (`[25]`) → `0x8C006E1C`; `0x8C57E7A0` (`[26]`)
→ `0x8C006EDC`; `0x8C57E878` (`[11]`) → `0x8C00730C`; `0x8C57E884` (`[13]`)
→ `0x8C00764A`; `0x8C57E830` (`[112]`) → `0x8C00879C`; `0x8C57E83C`
(`[48]`) → `0x8C008786`. The complete wrapper/table map is in
`10-rsram-services.md`.

### Internal LCDC/OpenVG APIs

- **LCDC driver table `0x8C178FC8`**: internal table of 34 functions
  covering driver init/shutdown, layer/plane configure, update/fill/blit,
  partial window and one-shot trigger, callback/update queue, and panel
  command/read helpers. Firmware programs (`0x8C01Fxxx`, `0x8C020xxx`,
  `0x8C021C24`, `0x8C0441D2`, `0x8C04C41A`, etc.) call this table;
  public add-in UI uses the OS syscalls below.
- **OS UI primitives** (`0x8C530xxx..0x8C535xxx`): syscalls `0x00..0x12`
  provide OS rectangle/UI operations without touching LCDC registers.
- **R-GPVG/OpenVG/EGL/RGL libraries**: API names at `0x8C29A56C` and
  function implementations around `0x8C26C000..0x8C282000` program the
  GPVG FIFO at `0xFE604000` and are called by firmware graphics code.
  Public add-in graphics uses the framebuffer plus syscall `0x01` and the
  OS UI syscalls above.
- **Direct LCDC register access**: the LCDC controller is at
  `0xFE940000`; direct register programming duplicates the driver state
  machine (sides, interrupts, partial windows) and interacts with live OS
  state.

## Evidence notes `[STATIC][HW]`

- The `0xFD800xxx` slots are runtime state outside the 16 MiB snapshot;
  their startup contents (17 gateway stubs in `0xFD800320..0xFD800364`)
  and the in-image dispatch tables are recoverable statically. Syscall
  `0x01` resolves to `0x8C01F3BC`; exact LCDC timing/flip-wait and error
  behavior come from runtime measurement.
- The `0xFE600000` block is identified as the firmware GPVG/R-GPVG OpenVG
  block by library strings and register behavior; its interrupt codes
  `0x780/7A0/7C0` match SH7724 2DG in public tables, while its register
  layout is the R-GPVG layout documented in `11-rgpvg-protocol.md`.
- Public SH7734 R-GPVG documentation is NDA (feature list and interrupt
  module-standby/reset notes are public).
- The LCDC ISR extracts bit10 of `LDSR (0xFE94046C)` as a layer index;
  public SH7724 documents bit8 (`MRS`) as side-select and marks bits 15:9
  reserved.
- The `0x480` LCDC event code and `0x780/7A0/7C0` GPVG event codes are
  DP10-specific mappings; the public DP10 Linux port matches the firmware
  for LCDC (`0x480`), and the GPVG mapping is documented here.
- The 528×320 framebuffer, RGB565, `+0x30` x-offset and `N=0x01`
  full-refresh behavior are hardware-verified `[HW]`; other syscall/register
  paths above are `[STATIC]`.
