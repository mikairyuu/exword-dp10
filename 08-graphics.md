# Graphics subsystem: LCDC, GPVG/R-GPVG, 2DG and OS graphics interfaces

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses and firmware-specific command encodings
> are specific to this firmware image.
>
> Evidence labels: `[STATIC]` = read from disassembly/data of the DY800 P1
> image; `[HW]` = observed on XD-G4800 hardware or runtime; `[SDK]` = static
> analysis of the public Renesas SH7268/SH7269 RGA SDK (`RGA.lib`/`RGAH.lib`,
> headers, application note), not DY800 firmware; `[DOC]` = public
> Renesas/SH or DirectFB documentation, not a DY800 measurement;
> `[HYP]` = inference not established as fact. On this DATAPLUS 10 firmware,
> the image contains both an SH7724-style LCDC (at `0xFE940000`) and the
> R-GPVG/OpenVG software stack; the device is not an off-the-shelf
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
  firmware's use is therefore a DP10-specific or derivative mapping, not a
  contradiction inside the firmware.
- The public SH7734 2DG address `0xFFE80000` is not referenced anywhere in
  the snapshot (`0` occurrences), nor is a 2DG display-list builder
  present. The only observed 2D hardware command stream is the GPVG
  command stream. SH7734 2DG display-list format is public comparison
  material only `[DOC]`.
- The in-image OpenVG/EGL/RGL libraries expose OpenVG `VG_*` and internal
  `VG_GPU_*` API names (`0x8C299BCC`, table `0x8C29A56C` and mirror
  `0x8C6B42E8`), but no syscall or `0xFD800xxx` gateway to that API was
  found in this snapshot.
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
| `0xFE940000..0xFE9403FC` | — | `LDPR00..LDPRFF` palette | layout from manual; palette access not directly referenced by absolute literals in the 16 MiB snapshot |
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
    triggers one-shot (`[HYP]` for the exact mode meaning).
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

### Interrupt registration

- `0x8C26D41C` calls `0x8C172E00(0x8C26CE40)` and installs callback
  `0x8C26CE40` at `0x8C6B42D0`.
- `0x8C172E00` registers the same trampoline `0x8C172F36` for event
  slots `0x780`, `0x7A0`, `0x7C0` through the same handler-table setter
  `0x8C173160`:
  - table entries `0x8C68E700/708/710 = {0x8C172F36, 0x40000080}`;
  - `IPRG (0xA4080018)` bits 3:0 set to 8 (priority);
  - `IMCR11 (0xA40800EC)` written with `0x70` (write-1-to-clear in
    `IMR11` bits 6:4, unmasking the three sources).
- `0x8C172F36` loads the callback pointer and jumps to `0x8C26CE40`.

### GPVG/R-GPVG register aperture `[STATIC]`

`0xFE600000` is the GPVG/R-GPVG hardware window. Observed accesses (base
`0xFE600000` unless absolute):

| Address | Access / value | Observed role |
|---:|---|---|
| `0xFE604000` | write 32-bit words | command/register FIFO push port (all packet words) |
| `0xFE604004` | write `0` at init | GPVG control/reset-like write (exact bit semantics unknown) |
| `0xFE60400C` | write `1 << slot` | work-slot enable/flag written by the fill submitter `0x8C26FA84` (exact hardware role unresolved `[HYP]`) |
| `0xFE604010` | read | read into driver state `+0x00` at init (observed value `0x10052821`; capability/input status) |
| `0xFE604014` | write `0x74F` | interrupt enable/mask (`0x74F` also stored at state+0x24) |
| `0xFE604018` | read | interrupt/status register; ISR masks with state+0x24 (`0x74F`) |
| `0xFE60401C` | write status | interrupt/status clear; init writes value read from `0x4018` |
| `0xFE604024` | read-modify-write bits `0x10/0x20/0x40` | control register polled/set during init sequence |
| `0xFE620064` | write `0x1FF`/`0x7F` | sub-block register (base+`0x20064`) written at init and from ISR |
| `0xFE620068` | write `0xFB`/`0x1FF` | sub-block register (base+`0x20068`) written at init and from ISR |
| `0xFE60207C` | write `size` | memory/command region size in `0x8C26DC94` allocation path (`base+0x207c`) |
| `0xFE6020F8` | write `(size-8)>>1` | companion field written with `0xFE60207C` (`base+0x20f8`) |
| `0xFE6020FC` | read | status with bit `0x80000000`; low 12 bits used as allocation size (`base+0x20fc`) |
| `0xFE628000` | read | read during init via `0xFE620000+0x8000` after each `0xFE604024` control-bit update; role unresolved |
| `0xFE629000` | read | read during init via `0xFE620000+0x9000` after each `0xFE604024` control-bit update; role unresolved |

- ISR `0x8C26CE40`:
  - reads status at `0xFE604018`; if `status & state+0x24` (`0x74F`) is
    zero, returns;
  - writes status back to `0xFE60401C`;
  - if bit `0x40` set: updates mask to `0x73F`, writes
    `0xFE620064=0x7F`, `0xFE620068=0x1FF`, writes mask to
    `0xFE604014`;
  - if bits `0x30` set: updates mask to `0x74F`, writes
    `0xFE620064=0x1FF`, `0xFE620068=0xFB`, writes mask to
    `0xFE604014`;
  - propagates remaining status bits in three groups: `status & 0x104`
    to the event state at `state+0x14` (`S5`, accumulated with phase bit
    `0x20`), `status & 0x001` to the event state at `state+0x10`
    (`S3`, whose change invokes callback state `0xC4`), and
    `status & 0x60A` to the event state at `state+0x0C` (`S4`); each
    group is updated only if its resultant value changes. State waits
    (`0x8C272426`) use infinite timeout with all-bits mode for
    `flag=0` or any-bit mode for `flag=1`; `0x8C26DDA8` waits `S5`
    mask `0x124` any-bit, `0x8C26DC94` waits `S4` mask `0x40A`,
    and `0x8C26DFE8` waits `S3` bit 0 all-bits. No status polling loop
    exists outside the ISR, and state is updated only by the ISR or
    explicit state writes.
  - The state/event objects are created at init: three lock/handle
    objects through `0x8C2723AE` at state `+0x04/+0x08/+0x30`, and six
    event states through `0x8C2723E0` at `+0x18/+0x1C/+0x10/+0x0C/
    +0x14/+0x20`. The image has `0x8C6B4718=0`, so `0x8C29B910(0)`
    selects the fallback callback set (`+0xC4/+0xC8/+0xCC/+0xD0` =
    `0x8C26D2A2/0x8C26D2E4/0x8C26D34A/0x8C26D38E`) instead of the
    OS-backed callback set (`0x8C26D2DA/D330/D378/D3AC`).
- On the public SH7724 `[DOC]`, INTEVT `0x780/0x7A0/0x7C0` are 2DG
  `TRI/INI/CEI` (IPRI[3:0]); on public SH7734 `[DOC]`, `0x760` is
  R-GPVG, `0x780` is 2DG, `0x7A0` is MMC. The DY800 firmware attaches
  all three codes to the GPVG handler and sets the low nibble of
  `IPRG (0xA4080018)` to 8, which is another DP10-specific difference. Treat the DY800 mapping as
  observed firmware behavior, not as the public SH7724/SH7734 table.

## GPVG command buffer, fill, blit, scaling and alpha `[STATIC][HYP]`

### FIFO packet framing

- The FIFO is pushed by `0x8C1724B6(base=0xFE600000, offset=0x4000, value)`
  (aligned 32-bit write).
- Generic packet emitter `0x8C26E0A4(opcode, payload_count, payload_ptr)`:
  - emits one header:
    ```text
    header = 0xA0000000 | ((payload_count - 1) << 16) | (opcode & 0xFFFF)
    ```
  - then emits exactly `payload_count` 32-bit words from `payload_ptr`.
  - a software credit counter at `0x8C6AE478` (initial value `0x1B7`
    = 439 words) is decremented by `payload_count + 1`; if insufficient,
    `0x8C26DDA8` is called and the counter is refilled to `0x104` (260).
- Examples verified by instruction-level arithmetic:
  - `0x8C26E6E0` calls `0x8C26E0A4(0xF0, 4, float[4])` ->
    header `0xA00300F0` + 4 floats.
  - `0x8C26E352` and `0x8C26E2C0` inline the same framing (direct FIFO
    writes with the credit decremented in place): `0x8C26E352` emits
    header `0xA0010028` + 2 words, `0x8C26E2C0` emits header
    `0xA0020010` + 3 words.
- Some commands are written as raw fixed words rather than through the
  generic helper, e.g. `0x08008000`, `0x08008022`, `0x08008026`,
  `0xD8000000`, `0x09000000`; each is a 32-bit FIFO word. The exact
  public meaning of each fixed word is not documented in the image.

### Observed command builders

| Function | Packets / payload | Inferred operation | Evidence |
|---|---|---|---|
| `0x8C26E0A4` | generic packet framing above | FIFO packet emitter | `[STATIC]` |
| `0x8C26E352` | `0xA0010028` + `{+0x1C,+0x14}` words from descriptor | surface/state parameter setup | `[STATIC]` payload; exact field names `[HYP]` |
| `0x8C26E2C0` | `0xA0020010` + `{+0x1C, +0x14, (*(+4) & 0xFFFFFFC0) \| normalized_low6}` (low 6 bits normalized to 1 for values 0,2,7,8,9) | source/target surface format setup; returns `0x10`, or `0x18` when descriptor pixel width `+8 == 0x10` | `[STATIC]` |
| `0x8C26E6E0` | `0xA00300F0` + 4 floats | normalize a 32-bit colour word to four floats divided by 255.0 (`0x437F0000`=255.0f), stored in packet order byte0, byte3, byte2, byte1; cached against the previous colour word; exact channel naming (RGBA vs BGRA) not established | `[STATIC]` |
| `0x8C26E904` | `0xA0010604` + 2 words (`+4,+8`) | descriptor/coordinate parameter | `[STATIC]` |
| `0x8C26E9A8` | `0xA0010604` + 2 words, `0xA0010614` + 2 words, `0xA0000620` + 1 float | multiply scalar/scale setup; used in OpenVG draw path | `[STATIC]` layout; semantics `[HYP]` |
| `0x8C26E76E` | `0xA0000110` + 0; `0x09000000`; `0x08008000`; `0xA0010638` + `{0,1.0f}`; `0xA0xx2000` + `n` words; `0xA0xx0638` + `n` words; `0xA0010630` + `{mask,0}`; `0xA000030C` + format `0x10/0x20/0x30` (when `desc+0x1C != 2`); `desc+0x1C == 2` calls `0x8C27BCD8` and `0x8C26EAA8` with variable-count `0x9F00`/`0x8F00` packets | path/vertex-list and vertex-format setup; format selected as `0x10` when the 16-bit tag at `*desc` is `0x1C00`, `0x20` when `0x1C01`, else `0x30` | `[STATIC]` |
| `0x8C26E3AA` | see below | image/blit with transform and mode flags | `[STATIC]` layout |
| `0x8C26EA40` | `0xA0000110` + `{param_1 \| 0x80000000}`; `0xA0000040` + `{param_2}` | final draw/commit pair; called at end of fill/blit paths with flags and descriptor word | `[STATIC]` layout; commit semantics `[HYP]` |
| `0x8C26EE5E` | `0xD8000000`; `(x<<16)\|y`; `((w-1)<<16)\|(h-1)`; `0x08008022` | destination rectangle/scissor setup | `[STATIC]` layout |
| `0x8C26F012` | `0xA001080C` + 2 floats; `0xD8000000`; `(x<<16)\|y`; `((w-1)<<16)\|(h-1)`; `0x08008026` | coordinate/scale translation + rectangle | `[STATIC]` layout; semantics `[HYP]` |
| `0x8C26EC44` | fixed initial sequence (`0xA0000054`+1, `0xA0000024`+0x40, `0xA0010130`+2, ...) | GPVG default-state initialization | `[STATIC]` |
| `0x8C26F0B2` | dispatches modes `0x1B00/0x1B01/0x1B02/0x1B03` and calls the builders above | high-level OpenVG draw/geometry/image command-list builder | `[STATIC]` |

### Blit, scaling and alpha packet details (`0x8C26E3AA`) `[STATIC]`

`0x8C26E3AA` receives an input descriptor, a destination rectangle,
two coordinate/transform pairs, a selector `param_4` (0/1), mode flags
(`param_8`), and an extra word (`param_9`).

- `mode = param_8 & 3`:
  - `mode == 0`: no transform; emits 2-word coordinate packets.
  - `mode == 1`: fixed mode word `0x00000011`; emits 2-word coordinate
    packets.
  - `mode == 2`: computes scale ratios from the two coordinate rectangles'
    widths and heights, emits two 4-float transform packets:
    - `0xA0030228` for selector `param_4=0` or `0xA0030328` for
      selector `param_4=1`;
    - `0xA0030244` or `0xA0030344` for the second matrix/offset;
    - final mode word `0x00AC0022`.
  - `mode == 3`: computes inverted/rotated coordinate values (sign
    flips/scaling), emits the same `0x228/0x244` (or `0x328/0x344`)
    transform packets, and uses mode word `0x00AC0033`.
- If `param_8 & 0x40` is set, the mode word gets bit31 set
  (`local_24 |= 0x80000000`), and the coordinate packets widen from
  2 payload words to 3 payload words:
  - `0xA002021C`/`0xA002031C` and `0xA0020238`/`0xA0020338`.
- The final draw packet is:
  - a 7-word payload packet with header `0xA0060200` (selector
    `param_4=0`) or `0xA0060300` (selector `param_4=1`); payload words:
    1. `*(descriptor + 0x1C)`
    2. `*(descriptor + 0x14)`
    3. `*(descriptor + 0x04)`
    4. mode word (`0`, `0x11`, `0x00AC0022`, `0x00AC0033`, optionally
       `| 0x80000000`)
    5. `((width-1) << 16) | (height-1)`
    6. `(dest_x << 16) | dest_y`
    7. `param_9` (caller-supplied extra word)
- Interpretation `[HYP]`: this is the GPVG raster/blit command carrying
  an input descriptor, destination position/size, optional scale/rotation
  matrices and a mode word. Fill uses the same framework with colour
  packet `0xA00300F0` + rectangle/format packets; OpenVG's fill vs
  stroke vs image systems are selected by `0x8C26F0B2` mode:
  - `0x1B00`: solid/fill path (colour packet plus draw packet)
  - `0x1B01`/`0x1B02`: path/geometry systems (`0x8C26E76E` and
    `0x8C26E9A8`/`0x8C26E904`)
  - `0x1B03`: image/blit system (`0x8C26E3AA` + optional shader/blend
    state)
- Alpha blending `[HYP]`: the colour packet `0xA00300F0` carries four
  normalized 0..1 floats derived from a 32-bit colour word, so one of its
  bytes is an alpha component, but the channel order and the hardware
  blend equation are not documented in the image or in public R-GPVG
  material. The mode words `0x11/0x00AC0022/0x00AC0033` and bit31
  selections are consistent with blend/transform mode encodings, but the
  exact source/destination factors, Porter-Duff rule and ROP mapping
  cannot be proved from the image alone. Public OpenVG 1.1 requires alpha
  blending for `VG_DRAW_PATH`/`VG_DRAW_IMAGE` `[DOC]`; the hardware
  mapping remains `[HYP]`.

### Shader/display-list API in the R-GPVG library `[STATIC]`

The image contains Renesas `Cepheus5 R-GPVG` OpenVG/EGL libraries
(strings at `0x8C26B438`, `0x8C26BCA4`, `0x8C299B68`, `0x8C29F990`,
`0x8C29FCE0`; version string `R-GPVG 2.5.7/` at `0x8C299E68`). The
API-name table at `0x8C29A56C` (also at `0x8C6B42E8`) holds 12-byte
records `{name_pointer, id, group}` (groups include 0, 10, 20 and 50),
including:

- OpenVG-facing entries: `VG_GET_CTX_AND_VG_GET_PATH`, `VG_DRAW_PATH`,
  `VG_UNREF_PAINT`, `VG_GET_PAINT`, `VG_GET_CTX_AND_VG_GET_IMAGE`,
  `VG_DRAW_IMAGE`, `VG_GET_MATRIX`;
- GPU-control entries: `VG_GPU_COUNT_FILL_LIST`,
  `VG_GPU_ALLOC_DISPLAY_LIST`, `VG_GPU_LOCK_VERTEX_SHADER`,
  `VG_GPU_SET_FILL_LIST`, `VG_GPU_EXE_DISPLAY_LIST`,
  `VG_GPU_LOCK_PIXEL_SHADER`, `VG_GPU_START_DRAWING`,
  `VG_GPU_WAIT_DL_READY`, `VG_GPU_GET_RENDERING_RECT`,
  `VG_GPU_DRAW_RECT`, `VG_GPU_FREE_DISPLAY_LIST`,
  `VG_GPU_UNLOCK_VERTEX_SHADER`, `VG_GPU_UNLOCK_PIXEL_SHADER`,
  `VG_GPU_COUNT_STROKE_LIST`, `VG_GPU_SET_STROKE_LIST`,
  `VG_GPU_INIT_VERTEX_SHADER`, `VG_GPU_INIT_PIXEL_SHADER`;
- event/sync entries: `VG_WAIT_EVENT_FLAG`, `VG_CLEAR_EVENT_FLAG`.

These are internal library entry names; their callable addresses are not
published by the firmware ABI and no syscall/gateway wrapper was found.

## Public SH7734 2DG comparison `[DOC]`

Source links for this section and the DirectFB/R-GPVG comparison are in
`07-references.md`. The DY800 snapshot does not reference `0xFFE80000` or
build 2DG display
lists (`[STATIC]` absence), but the public SH7734 manual documents the
2DG block; it is the closest public description of Renesas' 2D command
engine and is useful for comparison only:

- 2DG registers on SH7734 are at `0xFFE80000`: system control `SCLR
  0xFFE80000`, status `SR 0xFFE80004`, status clear `SRCR 0xFFE80008`,
  interrupt enable `IER 0xFFE8000C`, interrupt command ID `ICIDR
  0xFFE80010`, return address `RTN0R/RTN1R 0xFFE80040/44`, display-list
  start address `DLSAR 0xFFE80048`, source area start `SSAR 0xFFE8004C`,
  rendering start `RSAR 0xFFE80050`, work start `WSAR 0xFFE80054`,
  followed by command/control registers through ~`0xFFE800FC`.
- A display list is a flat array of 32-bit words consumed from start to
  end and terminated by a `TRAP` command. Commands include
  `POLYGON4A/B/C`, `LINEA/B/C/D`, `RLINEA/B/C/D`, `FTRAPC/RFTRAPC`,
  `CLRWC`, `LINEWC/RLINEWC`, `BITBLTA/B/C`, `MOVE/RMOVE`,
  `LCOFS/RLCOFS`, `WPR`, `JUMP/GOSUB/RET`, `NOP/INT`, `TRAP`, `SYNC`.
- `BITBLTA` performs a rectangle source transfer with raster operation
  and alpha blending; `BITBLTC` fills a rectangle with a solid colour;
  `POLYGON4A/B/C` and `LINE*` provide polygon/line drawing; `WPR`
  writes address-mapped 2DG registers from the display list.
- The public SH7734 application note R01AN1394JJ0100 gives sample
  initialisation/bitblit usage (`Init_2DG`, `Draw_Line`, `Draw_Bitblit`,
  `WPR`/`LCOFS`/`TRAP`) `[DOC]`.
- SH7734 public manual section 10 (R-GPVG) is NDA and gives no register
  or command details; this is why the DY800 GPVG packet semantics above
  are reconstructed from firmware only.

## Other graphics/video accelerator aperture addresses `[STATIC][DOC]`

| Base | Block | Observed in DY800 snapshot |
|---:|---|---|
| `0xFE600000` | GPVG / R-GPVG OpenVG accelerator | extensively used by OpenVG/EGL/RGL drivers; command FIFO at `+0x4000`; sub-block `+0x20000` (`0xFE620000`) |
| `0xFE920000` | VEU (video engine unit) | referenced by driver code `0x8C0AD58C..0x8C0AF92C` |
| `0xFE930000` | BEU (blend engine unit) | referenced by `0x8C0AA7CC..0x8C0AC668`; additional sub-apertures `0xFE931000`, `0xFE932000` |
| `0xFE940000` | LCDC side A | LCDC driver; side B mirror `0xFE941000` |
| `0xFE980000`, `0xFE990000` | JPU (JPEG processing unit) | referenced from `0x8C2AF8B0` and related code |
| `0xFE960000` | VOU (video output unit) | public SH7724 address `[DOC]`; no literal reference found in snapshot `[STATIC]` |
| `0xFFE80000` | 2DG (public SH7734 address) | no reference in snapshot `[STATIC]`; DY800 use unconfirmed `[HYP]` |

The VEU/BEU code accesses these blocks directly at `0xFE920000` and
`0xFE930000`; they are image/video processing engines, separate from
the LCDC/UI path and from the GPVG OpenVG command stream. The public
SH7724 manual gives their register maps (`VEU0`/`VEU1` at
`0xFE920000`/`0xFE924000`, `BEU0`/`BEU1` at `0xFE930000`/`0xFE934000`,
`VOU` at `0xFE960000`) `[DOC]`.

## Comparison with DirectFB SH772x and Renesas R-GPVG `[DOC]`

- **DirectFB on SH772x** (public Renesas GStreamer for SH7724 application
  note R01AN0511EU0100 and Renesas SH4 DirectFB presentation `[DOC]`):
  - DirectFB is a user-space graphics stack. On SH7724 the application
    uses DirectFB for 2D operations such as line, rectangle and
    alpha-blend; the kernel exposes the 2DG block through a UIO driver
    (`UIO 2DG Drv`), while VEU/BEU/JPU and CEU have separate drivers and
    the LCDC is driven through Linux fbdev.
  - The older SH4 DirectFB gfxdriver model (`DFB_GRAPHICS_DRIVER(...)`,
    `devmem`/fbdev system modules, `GraphicsDriverFuncs`,
    `GraphicsDeviceFuncs`, `EmitCommands`) queues draw/blit commands and
    kicks the accelerator; on SH7724 the 2DG accelerator executes BitBLT
    and line/polygon command lists.
- **Renesas R-GPVG** `[DOC]`: Renesas' OpenVG 1.1 graphics processor.
  Public information is limited: SH7734 manual section 10 says details
  are available only through Renesas sales; public Khronos conformance
  entries list `R-GPVG` renderers (for example `R-GPVG 2.5.7/` and
  `2.6.2/`). OpenVG 1.1 itself defines path filling/stroking, image
  drawing, transforms and alpha blending.
- **DY800 / XD-G4800** `[STATIC][HYP]`:
  - The DY800 firmware contains its own LCDC driver, a CPU-based OS 2D
    UI layer (`syscalls 0x00..0x12` and `0x8C53xxxx`/`0x8C57Exxx` service
    wrappers), and an in-image Renesas `Cepheus5 R-GPVG` OpenVG/EGL/RGL
    stack using the GPVG block at `0xFE600000`.
  - The 16 MiB snapshot is bare-metal OS firmware with no DirectFB
    component (no `DirectFB` string) and no Linux fbdev/UIO/DRM driver
    stack. The equivalent role of DirectFB's 2DG driver is split: simple UI
    rectangles/lines are drawn by the OS into system RAM and pushed by
    the LCDC driver; vector/image drawing uses the GPVG/R-GPVG command
    FIFO and OpenVG libraries.
  - The public SH7724 2DG interrupt labels (`0x780/7A0/7C0`) coincide with
    the firmware's GPVG interrupt registrations, but the firmware's
    interrupt handler and register accesses (`0xFE600000`) match GPVG,
    not the public SH7734 2DG register map (`0xFFE80000`). This
    discrepancy is unresolved beyond the labeling; the DY800 GPVG is not
    established as a standard SH7724 2DG by the firmware image.
  - The public DP10 Linux work (Linux port, `docs/linux/linux-hw-notes.md`
    of `exword-dataplux`) similarly identifies LCDC at `0xFE940000`,
    GPVG at `0xFE600000`, LCDC event `0x480`, and GPVG events
    `0x780/7A0/7C0`, providing independent public cross-model support
    for the peripheral mapping `[DOC]`.

## Internal OS graphics APIs usable without a custom driver `[STATIC][HYP]`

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
| `0x02` | `0x8C530CB4` | rectangle/line-width primitive via `0x8C530B9C`: clips to `0x0FFF` mask, draws through `0x8C530500`, repeats for 1-pixel dimension with width count from stacked arg; exact naming `[HYP]` |
| `0x03` | `0x8C530DDE` | draw rectangle with style bytes `{2,4,1,1,1}` via `0x8C530500` |
| `0x04` | `0x8C530CCE` | draw rectangle with style bytes `{2,2,2,3,0,0}` via `0x8C530500` |
| `0x05` | `0x8C530D0A` | draw rectangle from `(x,y)` to `(x+w-1,y+h-1)` with style `4` via `0x8C531928` |
| `0x06` | `0x8C531928` | rectangle draw with explicit endpoints `(x0,y0,x1,y1)` and style byte |
| `0x07` | `0x8C530A70` | mode/state helper: calls `0x8C53047E` and wrapper `0x8C57E7A0` (`FD800328[26]`) |
| `0x08` | `0x8C531964` | in-place color remap/inversion in a rectangle: maps indexed pixels through tables at `0x8C5B6234/0x8C5B623A`, swaps two pen colors; exact UI name `[HYP]` |
| `0x09` | `0x8C530D2C` | checkerboard/dither fill in rectangle using current pen value from `0x8C530412` |
| `0x0A` | `0x8C53097C` | solid fill rectangle with current pen colour via `0x8C53089C` |
| `0x0B` | `0x8C530ADE` | clip requested rectangle to screen bounds (service `FD800328[52]` screen dimensions) and pass to `0x8C57E878` (`FD800328[11]`) with extra arg |
| `0x0C` | `0x8C5305CC` | draw beveled/border rectangle: outer style `{4,2}`, optional inner style `{3,2}` and colour/pen argument via `0x8C5304D4` |
| `0x0D` | `0x8C5315D8` | calls `0x8C5315BC(x+0x30, 1, 1, 0)`; UI marker/cursor overlay helper (exact role `[HYP]`) |
| `0x0E` | `0x8C531816` | UI overlay/marker helper: calls `0x8C5315BC` with mode `1` or `2` depending on arg |
| `0x0F` | `0x8C5317FE` | UI overlay/marker helper: calls `0x8C5315BC` with mode `3` |
| `0x10` | `0x8C530650` | clamps rectangle to screen size (`FD800328[52]`) and manipulates the 128-entry table pointed to from `0x8C817490` through wrapper `0x8C57E884` (`FD800328[13]`); push/queue interpretation `[HYP]` |
| `0x11` | `0x8C53073C` | pops/consumes the first entry of the 128-entry table pointed to from `0x8C817490` through wrapper `0x8C57E848` (`FD800328[15]`), shifts the remaining 127 entries down and zeroes the last slot |
| `0x12` | `0x8C535298` | selects a value from its first byte (`0x0A`→250, `0x14`→500, `0x28`→constant, else 125), calls `0x8C53547C` unless `*0x8C7E8C58 == 1`, then masks and passes the second word to `0x8C535484`; output/role not fully resolved |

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
| `0x8C57E848` | `FD800328[15]` | syscall `0x11` table pop/consume |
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

### Internal LCDC/OpenVG APIs (not public syscalls)

- **LCDC driver table `0x8C178FC8`**: internal table of 34 functions
  covering driver init/shutdown, layer/plane configure, update/fill/blit,
  partial window and one-shot trigger, callback/update queue, and panel
  command/read helpers. These are only called by firmware programs
  (`0x8C01Fxxx`, `0x8C020xxx`, `0x8C021C24`, `0x8C0441D2`, `0x8C04C41A`,
  etc.); there is no public syscall that exposes this table. A firmware
  component running at P1 could call the table directly, but that is not
  a supported add-in ABI.
- **OS UI primitives** (`0x8C530xxx..0x8C535xxx`): syscalls `0x00..0x12`
  are the supported way to use the OS rectangle/UI primitives without
  touching LCDC registers.
- **R-GPVG/OpenVG/EGL/RGL libraries**: API names at `0x8C29A56C` and
  function implementations around `0x8C26C000..0x8C282000`; they program
  the GPVG FIFO at `0xFE604000` and are called by firmware graphics
  code. No syscall or gateway table entry referencing `0x8C26xxxx` was
  found in the public syscall table or `0xFD800xxx` wrappers. Unless an
  add-in is prepared to call fixed internal P1 addresses (not part of
  the public ABI and firmware-version-specific), the only usable
  graphics path is the framebuffer + syscall `0x01` plus the OS UI
  syscalls above.
- **Direct LCDC register access**: the LCDC controller is at
  `0xFE940000`; direct register programming would duplicate the driver
  state machine (sides, interrupts, partial windows) and conflict with the
  running OS. It is not a public add-in API.

## R-GPVG SDK comparison and low-level reference `[SDK][STATIC]`

This section compares the DY800 in-image `Cepheus5 R-GPVG` firmware stack with
the public Renesas SH7268/SH7269 RGA SDK (application note
`R01AN2840JJ0212` Rev. 2.12, 2018-01-26; `RGA` public version 2.10,
`RGAH_VERSION 101`). The SDK is not DY800 code and its objects are not
loadable on the SH-4A DY800: they are SH-2A-FPU objects from an older/different
R-GPVG software release. It is useful because `RGAH.lib` is a low-level
R-GPVG driver with symbol/debug information, which exposes the register map,
packet format and shader generators that are anonymous in DY800.

### SDK inventory and HLIB container `[SDK]`

The three SDK libraries are Renesas HLIB containers. Observed layout: magic
`HLIB` at `0x00`, version bytes `02 01 02 00` at `0x04`, member count at
`0x08`, string-table file offset at `0x0c`, cumulative symbol-index total at
`0x10`, then 20-byte member records from `0x14`:
`{index_start, index_span, ELF_offset, ELF_length, opaque_word}`. Member
records start at index 1 and each next `index_start` equals the previous
`index_start + index_span`. The string table is NUL-separated member names
followed by each member's defined global/weak symbol names. Every member
payload is a complete ELF32 big-endian `EM_SH` relocatable object with SH-2A
sections (`P_RGAH`, `D_RGAH`, `B_RGAH`, `C_RGAH`, `.rela*`, `$iop`, and DWARF
2 debug sections). The member records are validated against these
offsets, with module/symbol/function/literal tables following.

| Library | File bytes | Members | Member payload sizes (ELF bytes) |
|---|---:|---:|---|
| `RGAH.lib` | `0x1c6d8` (116440) | 6 | `rgah_api` `0x87e8`, `rgahdrv` `0xab9c`, `rgahdrv_interrupt` `0x1be4`, `rgahdrv_platform` `0x1bd4`, `rgahdrv_pshader` `0x3658`, `rgahdrv_vshader` `0x20c4` |
| `Release/RGA.lib` | `0x2c214` (180756) | 7 | `RGA` `0x5fab`, `RGA_CommonSrc` `0x52b3`, `RGA_Cpp` `0x8a14`, `RGA_RGAH` `0x10bdf`, `RGA_SH` `0x1c71`, `RGA_Sub_SH7269` `0x23e3`, `RGA_TestTool` `0x1d31` |
| `Debug/RGA.lib` | `0x39eae` (237230) | 7 | same seven modules with larger debug payloads: `RGA` `0x7899`, `RGA_CommonSrc` `0x6882`, `RGA_Cpp` `0xa2c1`, `RGA_RGAH` `0x18662`, `RGA_SH` `0x2826`, `RGA_Sub_SH7269` `0x2e4b`, `RGA_TestTool` `0x21a9` |

- Compiler/DWARF: Hitachi SHC `V9.04.00.001:SH2A-FPU`, source paths
  `...\MIDDLE\RGAH\src\rgah_api.c`, `rgahdrv.c`, `rgahdrv_interrupt.c`,
  `rgahdrv_platform.c`, `rgahdrv_pshader.c`, `rgahdrv_vshader.c`.
- HLIB opaque words differ per library/build: RGAH `0x5a656480..0x5a656483`
  (groups of 1), Release `0x5703658e..0x57036590`, Debug
  `0x5a097c07..0x5a097c09`. Their exact meaning is not established; they are
  not an ELF header field.
- Release vs Debug: the exported function sets are essentially identical
  (Release `RGA.lib` exports 206 global/weak symbols across the seven modules;
  Debug exports 207, adding debug support symbols such as
  `_GraphicsClass_debugSHS` and importing `_R_OSPL_IF_Macro_Sub`). Debug code
  sizes are larger, but the C API names, module split, and command-level
  structure are the same.
- RGAH exports: 17 `RGAH_*` API functions (`initialize`, `finalize`,
  `getVersion`, `initBmp`, `setClippingArea`, `resetClippingArea`, `fillRect`,
  `drawImage`, `bitBlt`, `bitBltFixedColor`, `resetMatrix`, `translate`,
  `scale`, `shear`, `rotate`, `projective`, `finish`), 11 `RGAHDrv_*`
  low-level functions, 4 interrupt functions, 7 platform state/ISR wrappers,
  9 pixel-shader generator/helper functions, and
  `RGAHDrv_vshader_generate`.
- RGA API layering: `R_GRAPHICS_*` C API (and `RGA_Cpp` Canvas2D wrapper) →
  `RGA_RGAH` bridge (`RGAH_*`) → `RGAHDrv_*` → `RGPNCG` porting layer
  (`NCGSYS_ReadReg/WriteReg`, state/ISR) → R-GPVG. Software paths
  (`RGA`, `RGA_Sub_SH7269`, `RGA_SH` JCU glue) handle operations outside the
  hardware subset.

### R-GPVG register aperture reconciliation `[SDK][STATIC]`

`RGAH.lib` constructs its R-GPVG base as `0xE8100000` (SH7269 address
constant built from `movi20 #-6128` shifted left 16). DY800 uses the same
offsets from `0xFE600000`. The offset match is direct and is the strongest
evidence that the DY800 `0xFE600000` block is the same R-GPVG IP family.

| Offset from R-GPVG base | RGAH SDK access `[SDK]` | DY800 access / match `[STATIC]` |
|---:|---|---|
| `+0x2000` | `RGAHDrv` display-list execute helper writes `0x107 \| (workIndex << 3)`; `workIndex` 0/1 selects the path double buffer; called from `RGAHDrv_setPath` and init | DY800 `0x8C27A98A` writes the same `0x107 \| (index << 3)` value after setting `+0x2070` and `+0x4020`; matched |
| `+0x2018` | init writes `1` | DY800 init template writes `1` through `0x19002018`; matched |
| `+0x201c` | init writes `1` | DY800 init template writes `1` through `0x1900201C` (computed as `0x19002018+4`); matched |
| `+0x2024` | init writes `42` (`0x2A`) | DY800 writes `0x12`; init template `0x19012024` writes `{0x12,0x12}` to `+0x2024/+0x2028`, path blocks use the single-register `0x19002024` |
| `+0x2028` | init writes `42` (`0x2A`) | DY800 writes `0x12` as the second word of `0x19012024`; matched |
| `+0x2070` | init writes work-buffer base, then display-list pointer; likely list/instruction base | DY800 `0x8C27A98A` writes the display-list pointer to `+0x2070`; init allocates a `0x3080`-byte block in `0x8C26D41C` and passes it to `0x8C27A7BE`; matched |
| `+0x207c` | init writes `stride` | DY800 init template `0x19012078` writes `{0, config key2}` to `+0x2078/+0x207c`; `0x8C26DC94`/`0x8C26DDC8` also write `+0x207c`; matched |
| `+0x208c` | init writes `1` | DY800 init template `0x19032088` writes a 4-word block to `+0x2088..+0x2094`; path builders write `+0x208c` with `0x1900208C` and adjacent pairs with `0x19012090`/`0x19012098`; SDK uses `0x1904208C` for `+0x208c..+0x209c`; matched |
| `+0x2090` | init writes `(height << 16) \| height` | DY800 init writes `(key1 << 16) \| key1`; path builders use `0x19012090`; matched |
| `+0x2094` | init writes `0` | Written as the fourth word of the init `0x19032088` block; matched |
| `+0x2098`, `+0x209c` | `RGAHDrv_getBounds` reads two packed bound values and derives the output rectangle | DY800 path builders write a two-register block with `0x19012098`; analogous bounds/data role `[HYP]` |
| `+0x20f8` | init writes `(stride - 8) >> 1` | DY800 init template `0x190520F8` writes a 6-word block to `+0x20f8..+0x210c` beginning with `(key2 - 8) >> 1`; allocator also writes `+0x20f8`; matched |
| `+0x20fc` | init writes `0` | Written by the same `0x190520F8` block; allocator reads it and path builders write it with `0x190020fc`; matched |
| `+0x2100`, `+0x2104`, `+0x2108` | init writes `0` | Filled from state fields in the init `0x190520F8` block; matched |
| `+0x2110`, `+0x2114`, `+0x2118` | init writes `0` | DY800 init `0x19022110` writes three zero words; matched |
| `+0x211c` | init writes `vertex-program-word-count * 8` | DY800 init `0x1900211C` writes an entry/count value shifted left by 3; matched |
| `+0x2130`, `+0x2134`, `+0x2138`, `+0x213c` | init writes `0`, `0`, `0`, `0x1000` | DY800 init `0x19032130` writes four config-derived words ending in `0x1000`; matched |
| `+0x2200` | init writes `1` | DY800 `0x8C27A7BE` writes `1`; matched |
| `+0x20218` | init writes `0xffff0000` | not yet matched to a DY800 access |
| `+0x4000` | register FIFO write port; all packets and some raw words | DY800 FIFO write port (`0xFE604000`) |
| `+0x4004` | init writes `0` (reset/control) | DY800 init writes `0` (`0xFE604004`) |
| `+0x4010` | `RGAHDrv_getVersion` reads this offset; RGAH init does not read it | DY800 init reads `0xFE604010` into state |
| `+0x4014` | interrupt mask write: `0x74f` normally, `0x73f` while bit `0x40` is active | DY800 writes `0x74f` / `0x73f` (`0xFE604014`) |
| `+0x4018` | interrupt status read (ANDed with state mask) | DY800 reads status (`0xFE604018`) |
| `+0x401c` | interrupt status clear write | DY800 writes status back (`0xFE60401c`) |
| `+0x4020` | not used by RGAH | DY800 `0x8C27A98A` writes `list_ptr & 0xE0000000` before `+0x2000`; matched as the companion high-address field `[HYP]` for the bus address |
| `+0x4024` | init read-modify-write clears bits 4..7 (`& 0xffffff0f`) then sets bit 4, 5, 6 in sequence | DY800 performs the same bits 4/5/6 sequence (`0xFE604024`), re-reading `0xFE629000`/`0xFE628000` and `0xFE604024` around each bit write |
| `+0x20064` | ISR/init writes `0x1ff` or `0x7f` | DY800 ISR writes `0x1ff` / `0x7f` (`0xFE620064`) |
| `+0x20068` | init/ISR writes `0xff` or `0x1ff` | DY800 writes `0x1ff` / `0xfb` (`0xFE620068`); `0xff` vs `0xfb` is a version difference |
| sub-block `0x8000`, `0x9000` (`0xFE628000`, `0xFE629000`) | not accessed by RGAH init | DY800 `0x8C26EB14` reads both after each `0x4024` bit set; confirms these are `0xFE620000 + 0x8000/0x9000` sub-block reads, still role-unknown |

The DY800 allocator base is `0xFE600000` and its offsets are `0x207c`,
`0x20f8`, `0x20fc` (so the addresses are `0xFE60207C`, `0xFE6020F8`,
`0xFE6020FC`), matching the RGAH init writes exactly. The
`0x20064/0x20068` registers are a separate sub-block at `0xFE620064/68`.
The `0x1900...` display-list register-write command writes a contiguous
block of 32-bit registers starting at the encoded 16-bit offset; its
count field is `n-1` and the payload length is `n` words.

Interrupt logic is also the same design: `rgahdrv_interrupt` uses event state
mask `0x74f`, status at `+0x4018`, clear at `+0x401c`, mask update at
`+0x4014`; status bit `0x40` switches to mask `0x73f`, `+0x20064=0x7f`,
`+0x20068=0x1ff`; bits `0x30` restore mask `0x74f`, `+0x20064=0x1ff`,
`+0x20068=0xff` (DY800 `0xfb`). Remaining status groups are
`0x104`/`0x001`/`0x60a`, matching the DY800 ISR in the previous section.

### Packet protocol and opcode correspondence `[SDK][STATIC]`

`__$write_reg32(opcode, count, payload)` in `rgahdrv` builds
`0xA0000000 | ((count - 1) << 16) | (opcode & 0xffff)` and emits `count`
words through the FIFO. A per-driver credit counter at `driver+0x18` starts at
`0x1ff`, is decremented by `count + 1`, and is reset to `0x100` after waiting
if insufficient. This is the same header formula and credit model as DY800
`0x8C26E0A4` (DY800 starts at `0x1b7` and refills to `0x104` through
`0x8C26DDA8`).

Common headers confirmed in both SDK and DY800:

| Header (base opcode) | Payload words | SDK source / observed role | DY800 match / difference |
|---|---:|---|---|
| `0xA0000024` (0x24) | 1 | init; SDK payload is the work-buffer stride (`workBufInfo+4`) | DY800 init `0x8C26EC44` |
| `0xA0000040` (0x40) | 1 | `__$set_mode(renderingMode, endianMode)` second packet (`endianMode`) | DY800 `0x8C26EA40` |
| `0xA0000054` (0x54) | 1 | init (`1`) and render setup tail | DY800 init `0x8C26EC44`, render `0x8C26FA84` |
| `0xA0000110` (0x110) | 1 | `__$set_mode` first packet; SDK ORs `0x00400000` into the mode word | DY800 `0x8C26EA40`/`0x8C26E76E`; DY800 ORs `0x80000000`; caller mode bits differ |
| `0xA000030C` (0x30c) | 1 | not emitted literally by RGAH; format selector (`0x10`/`0x20`/`0x30`) in DY800 | DY800 `0x8C26E76E` |
| `0xA0000638` (0x638) | variable n | not emitted by RGAH | DY800 `0x8C26E76E`; paired with `0xA0002000` variable payload |
| `0xA0002000` (0x2000) | variable n | not emitted by RGAH | DY800 `0x8C26E76E`/`0x8C27037C`; vertex or convolution-kernel data block |
| `0xA0008000` (0x8000) | variable n | `__$set_program` sends `size` words from `shader->program.alpha` | DY800 init `0x8C26EB14` sends `0xA0008000` + one zero; later main programs are uploaded by `0x8C26EADE` (which sends `0x9000` then `0x8000`) |
| `0xA0009000` (0x9000) | variable n | `__$set_program` sends `size` words from `shader->program.color` | DY800 init `0x8C26EB14` sends `0xA0009000` + one zero; main program upload uses `0x8C26EADE` |
| `0xA0xx9f00` (0x9f00), `0xA0xx8f00` (0x8f00) | variable | not emitted by RGAH | DY800 auxiliary program pair via `0x8C26EAA8`: `0x9F00` for the first stream and `0x8F00` for the second |
| `0xA0010130` (0x130) | 2 | init; payload `0,0` in RGAH | DY800 init `0x8C26EC44` (shared header; payloads are version-specific) |
| `0xA001021c` (0x21c) | 2 | `set_src`/`set_mask` source/coordinate setup | DY800 `0x8C26E3AA` uses computed 2-word `0xA001021C` or 3-word `0xA002021C` when flag `0x40` set |
| `0xA0010238` (0x238) | 2 | `set_src`/`set_mask` companion packet | DY800 uses 2-word `0xA0010238` or 3-word `0xA0020238` with flag `0x40` |
| `0xA0010228`, `0xA001024c` | 2 each | `set_src` transform/rect variants | not seen as literal in DY800; replaced by wider `0xA002...` variants `[HYP]` |
| `0xA001080c` (0x80c) | 2 | render scale/translate float packet | DY800 `0x8C26F012` |
| `0xA0020010` (0x10) | 3 | `__$set_dst` destination format/stride setup | DY800 `0x8C26E2C0` identical header + 3 words |
| `0xA002080c` (0x80c) | 3 | render second coordinate/float packet | not seen as literal in DY800 |
| `0xA00300f0` (0xf0) | 4 (floats) | `__$set_color`/`__$set_alpha`; `set_color(color,alpha)` scales bytes and alpha to four floats | DY800 `0x8C26E6E0` identical header + 4 floats |
| `0xA0050200` (0x200) | 6 | `set_src`/`set_mask` final draw/blit packet | DY800 `0x8C26E3AA` uses `0xA0060200` or `0xA0060300` (7 payloads; selector bit 8 plus extra caller word) |
| `0xA0010020`, `0xA0010604`, `0xA001060c`, `0xA0010614`, `0xA0000600`, `0xA000061c`, `0xA0000620`, `0xA0010630`, `0xA0010638`, `0xA0010818` | 1-2 | not emitted by RGAH | DY800-only path/geometry/fill state packets (`0x8C26E76E`, `0x8C26E904`, `0x8C26E9A8`, `0x8C26F0B2`, `0x8C26FA84`) |
| `0xA0ff2000` | variable | not emitted by RGAH | DY800 `0x8C270752`/`0x8C2709E2`; role unresolved |

Raw FIFO words (not preceded by an `A0` header) also match:

- `0xD8000000` and `0x080080xx`: RGAH `RGAHDrv_render` operation 0 emits
  `0xD8000000`, packed min/max coordinates, and raw `0x08008002`; DY800
  `0x8C26EE5E` emits `0xD8000000`, coordinates, and raw `0x08008022`; DY800
  `0x8C26F012` emits `0x08008026`; RGAH render also uses `0x08008006` and
  `0x08008086`, and DY800 uses `0x080080a6` (`0x8C26FA84`). These are
  standalone one-word commands with an unresolved bitfield; they are not
  `A0` packet headers.
- `0x09000000` and `0x08008000` appear in DY800 init/program setup
  (`0x8C26EC44`, `0x8C26E76E`, `0x8C26F0B2`, `0x8C26FF9C`, `0x8C27037C`);
  RGAH uses the corresponding `A0009000`/`A0008000` packet form. Exact
  revision mapping is unresolved `[HYP]`.

### DY800 ↔ SDK function correspondences `[STATIC][SDK]`

| DY800 function | SDK anchor / shared evidence | Interpretation |
|---|---|---|
| `0x8C26CE40` GPVG ISR | `rgahdrv_interrupt` `__$ir_isr` | Same state mask, status/clear/mask sequence and `0x20064/0x20068` handling; only `0xff` vs `0xfb` at `0x20068` differs |
| `0x8C26E0A4` packet emitter | `__$write_reg32` | Same `0xA0000000 \| ((n-1)<<16) \| opcode` framing; different FIFO credit values |
| `0x8C26E6E0` colour packet | `__$set_color` / `__$set_alpha` | Shared `0xA00300F0` + 4 floats |
| `0x8C26E2C0` destination packet | `__$set_dst` | Shared `0xA0020010` + 3 words |
| `0x8C26E3AA` blit/draw builder | `__$set_src` / `__$set_mask` | Shared opcode family (`0x21c/0x238/0x228`); DY800 widens payloads and adds selector/extra word |
| `0x8C26EA40` mode setter | `__$set_mode` | Shared `0xA0000110`/`0xA0000040` pair; OR flags differ (bit 22 vs bit 31) |
| `0x8C26EB14` init sub-sequence | RGAH init `0xA0009000`/`0xA0008000` + `0x4024` bit loops | Sends zero programs and a raw zero, invokes the sync helper, and sets `0x4024` bits 4/5/6; DY800 additionally reads sub-block `0xFE629000`/`0xFE628000` |
| `0x8C26EC44` init command sequence | `RGAHDrv_initialize` packet sequence | Shared `0xA0000054`, `0xA0000024`, `0xA0010130`, `0xA0000110` plus `0x08008000`/`0x09000000` style words |
| `0x8C26DC94`, `0x8C26DDC8` frame/work allocation | RGAH init writes `+0x207c/+0x20f8/+0x20fc` | Shared sub-block register offsets; strongly supports same R-GPVG register model |
| `0x8C27C07E` pixel-shader generator | `RGAHDrv_pshader_interpolate` | Exact constant set: `0x61100000`, `0x61e00000`, `0x65100000`, `0x65e00000`, `0x401aa1a0`, `0x40eaa1a0`, `0x401ff1a0`, `0x40eff1a0`; dual output arrays match RGAH `alpha_inst`/`color_inst` |
| `0x8C27C036`, `0x8C27C242`, `0x8C27C650`, `0x8C27C850`, `0x8C27C87C`, `0x8C27C8DC`, `0x8C27C998`, `0x8C27CAD0`, `0x8C27CC76` | RGAH pixel-shader generator family (`copy`/`multiply`/`blend`/`antialiase`/`premultiply`/`trap`) | Shared 32-bit instruction constants `0x6110xxxx`/`0x61e0xxxx`/`0x6510xxxx`/`0x65e0xxxx` and `0x6210xxxx`; RGAH additionally uses `0x4800xxxx`/`0x4810xxxx`/`0x48e0xxxx`; DY800 has more generator variants (OpenVG paths/strokes) |
| `0x8C279AC2`..`0x8C27B7C6` display-list builders | `RGAHDrv_setPath` / init display-list sequence | Shared `0x19002078`, `0x19002088`, `0x190020fc`, `0x19002024`, `0x1900208c`, `0x1900211c`, `0x59010000`, `0x59020000`, `0x14000001`; DY800 has extended `0x1901...`/`0x1902...` forms |
| `0x8C295A92` vertex-clear generator | `RGAHDrv_vshader_clear` | Shared `0x170f0000`, `0x89035bfc`, `0x89035aa8` sequence in the RGL area of the image |
| `0x8C26E76E`, `0x8C26F0B2` | `__$set_program` + pixel/vertex shader dispatch | DY800 program upload/dispatch uses newer opcodes and variable-length payloads; high-level semantics partly `[HYP]` |

### Rendering paths and pipeline summary `[STATIC][HYP]`

The detailed low-level reference is in
[`11-rgpvg-protocol.md`](11-rgpvg-protocol.md). The main DY800 path anchors
are:

- `0x8C26F0B2` is the per-draw command-list dispatcher. Its mode field
  `param_1[0x17]` selects `0x1B00` (fill), `0x1B01`/`0x1B02` (path/geometry
  builders `0x8C26E76E`/`0x8C26E9A8`) and `0x1B03` (image/blit using
  `0x8C26E3AA`). It emits the `A000020C`/`A0000044`/`A0000110` sequence
  around the builder, then `0x8C26EA40` (mode pair) followed by
  `0x8C26EADE` (program upload).
- Primary draw/fill submission is `0x8C270FAA`: estimate size with
  `0x8C27B37C`, build a display list with `0x8C27B400`, execute it through
  `0x8C27A98A`, then synchronize and run the per-draw `0x8C26F0B2` tail.
  `0x8C270CC4` is the secondary/split rectangle path using builder
  `0x8C27B5BC` and the same execution helper.
- `0x8C281A56`/`0x8C281DEE` are low-level path fill/stroke list
  submission paths using estimators `0x8C27ACD0`/`0x8C27B198` and
  builders `0x8C27AD6C`/`0x8C27B1E6`; path operand streams are decoded by
  `0x8C27A2A4` (8-bit) and `0x8C27A3C6` (16-bit); `0x8C270752`/
  `0x8C2709E2` are the 256-word LUT/mask fill builders reached from
  `0x8C2788BE`/`0x8C278CB2`.
- `0x8C278174` is the transform/projective image path: it converts a
  20-float coefficient block to five 9-word half-float blocks
  (`0x8C27BD1E`), uploads them through `0x8C26EAA8` (`0x9F00`/`0x8F00`),
  and runs `0x8C26FF9C` (`A0000110+0`, `0x09000000`, `0x08008000`,
  `E352`/`E2C0`, `E3AA`, `E02C`/`E170`, `E8CE`, `DA46`, `EADE`, `EA40`).
- `0x8C277D30` is the kernel-filtered image path: it allocates a 32-bpp
  scratch surface (`0x8C27248A`), runs the image pass `0x8C27021C`
  source→scratch, emits coordinate packets via `0x8C26F012`, and runs
  the filtered pass `0x8C27037C` scratch→destination, which uploads the
  kernel through `A0002000` and selects `0x8C27E21C` (2D kernel) or
  `0x8C27E504` (separable kernel). Kernel constructors are
  `0x8C27858E`/`0x8C278698`/`0x8C2787C8` using
  `0x8C290468`/`0x8C2904E6`/`0x8C290550`; unsupported or oversized
  cases fall back to CPU rows (`0x8C28613C`/`0x8C28A69E`/`0x8C290800`).
- Display-list execution is the register triplet written by `0x8C27A98A`:
  `+0x2070 = list_ptr`, `+0x4020 = list_ptr & 0xE0000000`,
  `+0x2000 = 0x107 | (index << 3)`. Init allocates a `0x3080`-byte block
  and fills a template through `0x8C27A7BE`; `0x8C26D7A4` teardown only
  disables interrupts and restores software state, not a full hardware
  reset.
- Surface descriptors embed two address fields at object `+0x44/+0x48`
  (descriptor `+0x1C/+0x20`); both are populated from the same
  memory-manager base (P3 pool `0xD1000000..0xD10A0000`, TLB identity
  mapped 1-MiB pages with `PTE.C=0`/uncached) and both advance by the
  same byte offset in sub-rectangle views. Full packet, shader-word,
  display-list and capability details are in `11-rgpvg-protocol.md`.

### Shader inventory and instruction boundaries `[SDK][STATIC]`

Two distinct generated-program families are present:

1. **Pixel shader: two 64-entry x 32-bit instruction streams.**
   `rgahdrv_pshader` reserves `alpha_inst[64]` and `color_inst[64]` (256 bytes
   each, 512 bytes total) and generates the same indexed operation into both
   streams with different format/alpha/color operands. The public generator
   functions (with entry sizes) are:

   | Function | Entry | Size | Observed role / anchors |
   |---|---:|---:|---|
   | `RGAHDrv_pshader_init` | `0x00` | `0x18` | binds `program.alpha`/`program.color`; computes `offset` = `pshader_f16(0x3b008080 ≈ 1/510)` = half-float `0x1804` |
   | `RGAHDrv_pshader_copy` | `0x18` | `0x21a` | format-dependent copy/pixel-conversion instruction sequences; constants `0x6110xxxx/0x61e0xxxx/0x4800xxxx/0x4810xxxx/0x48e0xxxx/0x6210xxxx` |
   | `RGAHDrv_pshader_interpolate` | `0x232` | `0x194` | 4-word blocks; format 1 uses `0x6110/0x61e0`, format 2 uses `0x6510/0x65e0`; mode words `0x401aa1a0/0x40eaa1a0/0x401ff1a0/0x40eff1a0` |
   | `RGAHDrv_pshader_multiply` | `0x3c6` | `0x82` | format-1/2 multiply/blend instruction pair; `0xc00001c0/0x611001c0/0x61e001c0` |
   | `RGAHDrv_pshader_blend` | `0x448` | `0x27c` | modes 0..5; calls `pshader_premultiply`; uses `0xc0008820/0xc0008000` and mode-dependent instruction streams |
   | `RGAHDrv_pshader_antialiase` | `0x6c4` | `0x6c` | writes `0xc0a08820` block; antialias edge/coverage operation |
   | `RGAHDrv_pshader_trap` | `0x730` | `0x20` | writes `0` into both streams at `index` and `index+1` (terminator/trap) |
   | `pshader_f16` | `0x750` | `0x60` | IEEE float → 16-bit half-float conversion (helper) |
   | `pshader_premultiply` | `0x7b0` | `0xd6` | premultiplied-alpha formats 1/2; uses `0x6110xxxx/0x61e0xxxx/0x6510xxxx/0x65e0xxxx` |

   Instruction word boundaries are fixed 32-bit words; generators return the
   next index, and `set_program` uploads `size` words from each stream.
   `11-rgpvg-protocol.md` documents the template word grouping and the
   half-float immediate family; the arithmetic/operand meanings of several
   opcode families remain open (see questions).

2. **Vertex/path display-list: 8-byte entries (two 32-bit words) and 32-bit
   display-list command words.**
   `RGAHDrv_vshader_generate(dl, pc)` writes 8-byte entries at `dl` and stores
   the base entry count at `*pc`. It chains:

   | Function | Entry | Size | Entries / anchors |
   |---|---:|---:|---|
   | `RGAHDrv_vshader_generate` | `0x000` | `0x96` | calls init → clear → rect_affine → rect_projective, then appends a 5-entry dispatch/terminator table referencing the generated section entry indices |
   | `vshader_init` | `0x0dc` | `0x5e` | 5 entries; `0xc0000000` with `0x410d97ff/0x410d9bff/0x410d9fff/0x410da3ff`, then `[0, 0x17000000]` |
   | `vshader_clear` | `0x13a` | `0x54` | 4 entries; `[0x170f0000, 0x89035bfc]`, `[0x170f0000, 0x89035aa8]`, `[0xc0000000, 0x410d5bff]`, `[0, 0x17000000]` |
   | `vshader_rect_affine` | `0x18e` | `0x212` | affine transform/rectangle program; uses `vshader_f24` for coefficients and literals `0x41039780/0x41079bfc/0x410b9aa8/...` |
   | `vshader_rect_projective` | `0x3a0` | `0x288` | projective transform/rectangle program; 3x3 coefficients at float constants 17.0 (`0x41880000`) / 18.0 (`0x41900000`) |
   | `vshader_f24` | `0x096` | `0x46` | float → packed 24-bit(?) conversion helper; exact format unresolved |

   In addition, `RGAHDrv_initialize` and `RGAHDrv_setPath` write **32-bit
   display-list command words** into the display-list work buffer:
   `0x14000001`, `0x19002078`, `0x19002088`, `0x190020fc`, `0x1904208c`,
   `0x19023110`, `0x19023130`, `0x59010000/1`, `0x59020002/3`, plus inline
   float matrix/coordinate payloads at fixed offsets and a `0x01000000`
   terminator. `__$exe_display_list(workIndex)` then writes
   `0x107 | (workIndex << 3)` to `+0x2000`. These words overlap the DY800
   `0x8C279ac2..0x8C27b7c6` builders, but DY800 also emits `0x19012090/98`,
   `0x19022110`, `0x19023140`, `0x19032088`, `0x190520f8` variants.

Shader and protocol reference points:

1. `0x8C27C07E` — exact constant match to
   `RGAHDrv_pshader_interpolate`; `11-rgpvg-protocol.md` gives the template
   word split and immediate-halfword layout.
2. `0x8C27C242`, `0x8C27C036`, `0x8C27C650`, `0x8C27C850`, `0x8C27C87C`,
   `0x8C27C8DC`, `0x8C27C998`, `0x8C27CAD0`, `0x8C27CC76`, `0x8C27D162` —
   pixel-shader generator family catalogued in `11-rgpvg-protocol.md`;
   exact opcode equations remain open.
3. `0x8C295A92` and the `0x8C2956CC`/`0x8C29893C` builders — vertex-clear
   sequence matching `vshader_clear` plus the two-stage 64-bit path program
   builder; block layout and stage map are in `11-rgpvg-protocol.md`.
4. `0x8C279AC2`..`0x8C27B7C6` — display-list builders (`0x1900` register
   blocks, `0x5901`/`0x5902` coordinate records, `0x5800` path commands,
   `0x1400` work-slot preamble); encoding summary in `11-rgpvg-protocol.md`.
5. `0x8C26E76E` / `0x8C26F0B2` / `0x8C26EC44` — vertex-data upload
   (`A0xx2000`/`A0xx0638` + `A000030C`), per-draw mode dispatch
   (`0x1B00..0x1B03`), and init state/auxiliary program upload; main pixel
   programs use `0x8C26EADE` (`0x9000`/`0x8000`) and auxiliary programs use
   `0x8C26EAA8` (`0x9F00`/`0x8F00`). Exact OpenVG/RGL call mapping remains
   open `[HYP]`.

### Capability matrix (SDK RGA/RGAH vs DY800) `[SDK][STATIC][DOC]`

| Capability | SDK RGA/RGAH `[SDK]` | DY800 in-image R-GPVG stack `[STATIC]` |
|---|---|---|
| Pixel formats | `RGAH_colorFormat` 0..5: RGB565, ARGB1555, ARGB4444, ARGB8888, ARGB8888_PRE, XRGB8888; 2 bytes/pixel for 0..2, 4 for 3..5; RGA raw formats additionally CLUT8/4/1, YUV422, A8/A4/A1; source/dest address and stride align 32 bytes (`RGA_Port_typedef.h`), JPEG align 8/16; documented max 1280x1024 | R-GPVG device uses same family; SDK OpenVG-format enum has `PIXEL_FORMAT_RGB565 = 3`, `ARGB8888 = 1`, `ARGB4444 = 5`, `A8 = 11`, `A4 = 14`, `A1 = 13`, `RGB888 = 15`; DY800 `0x8C26E116` normalizes low-6 format codes (`0/3→0x10`, `1/4/5→0x11`, `2→0x12`, `6→0x50`, `7→0x20`, `8→0x21`, `9→0x22`, `10/12→0x60`, other→1), `0x8C26E2C0` forwards low bits and returns `0x18` for bpp `0x10`, `0x8C26E3AA` returns base `0x1800` for selector 0 / `0x18` for selector 1 at bpp `0x10`; `0x8C26E76E` selects vertex format words `0x10/0x20/0x30`; LCDC/UI framebuffer is RGB565 528x320 |
| Solid fill / colour | `RGAH_fillRect`, `RGAH_bitBltFixedColor`; `set_color(color,alpha)` scales 8-bit channels and separate alpha to four floats; `0xA00300F0` | `0x8C26E6E0` same packet; OpenVG fill/stroke stack present |
| Image blit / drawImage | `RGAH_drawImage`, `RGAH_bitBlt`; transforms via matrix (`affine` and `projective`), tiling none/repeat, alpha mask (`setMask`), source CLUT/YUV via CPU conversions | OpenVG `VG_DRAW_IMAGE`/`VG_GPU_*` API names present; command builders match `set_src`/`set_mask` family with extended payloads |
| Blending | `RGAH_blendingMode` 0..6: `SRC`, `SRC_OVER`, `SRC_IN`, `SRC_OUT`, `DST_OVER`, `DST_IN`, `DST_OUT`; alpha-aware fallback (`__$blend_mode`) when source/dest has no alpha; premultiplied formats; pshader blend modes | OpenVG compositing (`globalCompositeOperation` in RGA Canvas2D; OpenVG Porter-Duff in R-GPVG stack); exact DY800 factor encoding unresolved |
| Clipping | one rectangle (`RGAH_setClippingArea` / `resetClippingArea`); Canvas2D table limits `.clip()` to one rectangle | OpenVG `VG_GPU_GET_RENDERING_RECT`/display-list state suggests scissor/rendering rectangle; exact state flags unresolved |
| Antialiasing / quality | `RGAH_renderingQuality` / `RGAH_imageQuality` non-antialiased/antialiased; `pshader_antialiase`; SDK table marks `.clip`, transforms, rect, fill, image, globalAlpha/composite as H/W | R-GPVG shader generators include antialias/edge terms (`0xC0A08820` family); OpenVG stack supports AA by API contract `[DOC]`, mapping not verified |
| Path / geometry | RGAH `setPath` + display-list/projective generator; RGA C API exposes only `BeginPath`/`Rect`/`Clip` for the accelerated subset; Canvas2D `.fill()`/`.stroke()`/text/lines are not exposed as hardware in the table | OpenVG `VG_DRAW_PATH` and internal `VG_GPU_START_DRAWING`/`LOCK_VERTEX_SHADER` APIs; richer display-list opcodes (`0x1901...`) present |
| Shader programmability | RGAH exposes generated pixel alpha/color streams and generated vertex/path program; no arbitrary user shader API in RGAH headers | DY800 internal `VG_GPU_LOCK_VERTEX_SHADER`/`LOCK_PIXEL_SHADER` plus extended generator family; shader programs are internal to OpenVG/RGL, no public add-in syscall |
| Work buffer | RGAH work buffer: `128 + 64 * ceil8(max_height) * 4 * 2` bytes (`R_RGA_CalcWorkBufferSize`), align 64; work buffer B for JPEG separately; max display list constant 128 words | OpenVG/RGL libraries allocate their own GPU work/display-list memory; no public layout/ABI exposed |
| Add-in reachability | RGAH needs direct R-GPVG MMIO plus OSPL/NCGSYS porting layer; not an add-in ABI | No public syscall/gateway found for `0x8C26xxxx`/R-GPVG; add-ins can only use framebuffer + OS graphics syscalls (`0x00..0x12`) unless calling fixed internal P1 addresses (unsupported) |

### Remaining shader/GPU RE questions `[HYP]`

1. **Pixel shader 32-bit instruction format:** the template word grouping
   and the main generator families are catalogued in
   `11-rgpvg-protocol.md`; the arithmetic/operand equations for each opcode,
   half-float immediate edge cases, the dual-stream alpha/colour relation
   and inactive-stream/terminator semantics remain to be fully decoded.
2. **Vertex shader 8-byte entry format:** `11-rgpvg-protocol.md` lists the
   observed control-word classes (`0xc0000000`, `0x170f0000`, `0x10000000`,
   `0x17000000`, `0x1b000000|count`, etc.) and the init-time block builders;
   the arithmetic/vector opcodes, branch patching semantics and `vshader_f24`
   output encoding remain partly unresolved.
3. **Display-list word format:** the register-block encoding, `0x5901`/`0x5902`
   coordinate records, `0x5800xxxx` path commands and `0x1400xxxx` work-slot
   words are described in `11-rgpvg-protocol.md`; the low-bit variants and
   exact fill/stroke/image selection per list opcode remain `[HYP]`.
4. **Register block `+0x2000..+0x202xx`:** the init template and path builders
   now match most RGAH init offsets; exact hardware meanings of many
   individual registers, the field roles inside multiword blocks and
   `+0x20218` remain unresolved.
5. **RGAH 1.01 vs DY800 R-GPVG 2.5.7 protocol deltas:** `11-rgpvg-protocol.md`
   records the wider DY800 draw payloads, selector bit `+0x100`, auxiliary
   `0x9F00`/`0x8F00` program bank, `A0xx2000`/`A0xx0638` data uploads and
   separate mode bits; whether each is a revision difference or driver
   feature choice is not established.
6. **DY800 high-level shader dispatch:** `0x8C26F0B2` modes `0x1B00..0x1B03`
   and the main pixel/vertex generator families are mapped at the packet
   level; the exact OpenVG/RGL API-to-path mapping and whether any generated
   programs are cached in the image remain open.

## Unresolved details and limits `[STATIC][HYP]`

- The `0xFD800xxx` slots themselves are outside the 16 MiB snapshot, but
  their startup contents (17 gateway stubs in `0xFD800320..0xFD800364`)
  and the in-image dispatch tables are recoverable statically. Syscall
  `0x01` resolves to `0x8C01F3BC`; its exact LCDC timing/flip-wait and error
  behavior are not established from the image.
- The exact DY800 silicon identity for the `0xFE600000` block is not
  confirmed by a public datasheet. The firmware calls it GPVG/OpenVG
  (`Cepheus5 R-GPVG`), but its interrupt codes `0x780/7A0/7C0` are those
  of SH7724 2DG in the public manual, while its registers are not the
  public SH7734 2DG map. The “GPVG/R-GPVG” name is firmware evidence plus
  public DP10 Linux cross-reference `[HYP]` where a specific chip block
  name is required.
- Public SH7734 R-GPVG documentation is NDA (only feature list and
  interrupt module-standby/reset notes are public). Exact GPVG opcode
  names, alpha-blend equations, ROP modes, display-list memory layout
  beyond the observed FIFO packets, and the roles of `0xFE604004`
  / `0xFE620064` / `0xFE620068` / `0xFE628000` / `0xFE629000` remain
  unresolved.
- The LCDC ISR extracts bit10 of `LDSR (0xFE94046C)` as a layer index,
  although the public SH7724 manual marks LDSR bits 15:9 reserved.
  Bit8 (`MRS`) matches the public side-select bit; bit10 may be a
  device-specific status bit or a firmware/register quirk. Its effect
  (layer index 0/1) is `[STATIC]`; the bit's public meaning is unresolved.
- The `0x480` LCDC event code and `0x780/7A0/7C0` GPVG event codes differ
  from public SH7724/SH7734 interrupt tables; the DP10 Linux port matches
  the firmware for LCDC, but a public DY800 register manual is not
  available.
- The exact semantics of OS UI syscalls `0x00`, `0x02`, `0x07`, `0x0D`,
  `0x0E`, `0x0F`, `0x10`, `0x11`, `0x12` are inferred from call sites
  and callee behavior; the names/operations marked `[HYP]` above remain
  unresolved.
- The snapshot contains no 2DG references (`0xFFE80000` absent); 2DG
  BitBLT is not established for DY800.
- The 528×320 framebuffer, RGB565, `+0x30` x-offset and `N=0x01`
  full-refresh behavior are hardware-verified `[HW]`; all other
  syscall/register paths are `[STATIC]`.
