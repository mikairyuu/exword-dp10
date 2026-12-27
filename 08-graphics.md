# Graphics subsystem: LCDC, GPVG/R-GPVG, 2DG and OS graphics interfaces

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses and firmware-specific command encodings
> are specific to this firmware image.
>
> Evidence labels: `[STATIC]` = read from disassembly/data of the DY800 P1
> image; `[HW]` = observed on XD-G4800 hardware or runtime; `[DOC]` = public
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
  command stream. SH7734 2DG display-list format is documented here only
  as public comparison material `[DOC]`.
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
| `0xFE604010` | read | read into driver state `+0x00` at init (capability/input status) |
| `0xFE604014` | write `0x74F` | interrupt enable/mask (`0x74F` also stored at state+0x24) |
| `0xFE604018` | read | interrupt/status register; ISR masks with state+0x24 (`0x74F`) |
| `0xFE60401C` | write status | interrupt/status clear; init writes value read from `0x4018` |
| `0xFE604024` | read-modify-write bits `0x10/0x20/0x40` | control register polled/set during init sequence |
| `0xFE620064` | write `0x1FF`/`0x7F` | sub-block register (base+`0x20064`) written at init and from ISR |
| `0xFE620068` | write `0xFB`/`0x1FF` | sub-block register (base+`0x20068`) written at init and from ISR |
| `0xFE62007C` | write `size` | memory/command region size in `0x8C26DC94` allocation path |
| `0xFE6200F8` | write `(size-8)>>1` | companion field written with `0xFE62007C` |
| `0xFE6200FC` | read | status with bit `0x80000000`; low 12 bits used as allocation size |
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
    to the callback at `state+0x14`, `status & 0x001` to the callback at
    `state+0xC4`, and `status & 0x60A` to the callback at `state+0x0C`;
    each callback is invoked only if its resultant value changes.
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
| `0x8C26E76E` | `0xA0000110` + 0; `0x09000000`; `0x08008000`; `0xA0010638` + `{0,1.0f}`; `0xA0002000\|((n-1)<<16)` + `n` words; `0xA0000638\|((n-1)<<16)` + `n` words; `0xA0010630` + `{mask,0}`; `0xA000030C` + format `0x10/0x20/0x30` (when `desc+0x1C != 2`); `desc+0x1C == 2` calls `0x8C27BCD8` and `0x8C26EAA8` with variable-count `0x9F00`/`0x8F00` packets | path/vertex-list and vertex-format setup; format selected as `0x10` when `*desc == 0x1C00`, `0x20` when `*desc == 0x1C010000`, else `0x30` | `[STATIC]` |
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
    discrepancy is unresolved beyond the labeling; do not assume the
    DY800 GPVG is a standard SH7724 2DG without verification.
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
  `0xFE940000`; direct register programming by an add-in would duplicate
  the driver state machine (sides, interrupts, partial windows) and
  conflict with the running OS. It is documented here for research, not
  as an add-in API.

### Practical minimum for an add-in `[HW][STATIC]`

1. Draw RGB565 big-endian pixels into the framebuffer window at
   `P2 0xACA00000` (528×320, stride 528 pixels, `0x52800` bytes), or use
   the OS UI syscalls `0x02..0x0C` for rectangles/lines/color fills.
2. Refresh the full panel with syscall `0x01` and arguments
   `r4=-48, r5=0, r6=528, r7=320`; pass a sub-rectangle
   `(x-48,y,w,h)` to refresh only part of the screen (coordinates are in
   the OS UI frame where physical x=0 corresponds to `x=-48`).
3. Do not assume `0xFD800328` service pointers, R-GPVG/OpenVG internal
   addresses, or LCDC state are stable across firmware versions; they are
   specific to DY800 BIOS 01.00 / OS 01.00.

## Unresolved limits and cautions

- The `0xFD800xxx` slots themselves are outside the 16 MiB snapshot, but
  their startup contents (17 gateway stubs in `0xFD800320..0xFD800364`)
  and the in-image dispatch tables are recoverable statically. Syscall
  `0x01` resolves to `0x8C01F3BC`; its exact LCDC timing/flip-wait and error
  behavior still require hardware verification.
- The exact DY800 silicon identity for the `0xFE600000` block is not
  confirmed by a public datasheet. The firmware calls it GPVG/OpenVG
  (`Cepheus5 R-GPVG`), but its interrupt codes `0x780/7A0/7C0` are those
  of SH7724 2DG in the public manual, while its registers are not the
  public SH7734 2DG map. Treat the “GPVG/R-GPVG” name as firmware
  evidence + public DP10 Linux cross-reference `[HYP]` where a specific
  chip block name is required.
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
  (layer index 0/1) is verified `[STATIC]`; the bit's public meaning is
  unresolved.
- The `0x480` LCDC event code and `0x780/7A0/7C0` GPVG event codes differ
  from public SH7724/SH7734 interrupt tables; the DP10 Linux port matches
  the firmware for LCDC, but a public DY800 register manual is not
  available.
- The exact semantics of OS UI syscalls `0x00`, `0x02`, `0x07`, `0x0D`,
  `0x0E`, `0x0F`, `0x10`, `0x11`, `0x12` are inferred from call sites
  and callee behavior; the names/operations marked `[HYP]` above should
  be validated by hardware experiments before being exposed as a stable
  add-in API.
- The snapshot contains no 2DG references (`0xFFE80000` absent); any
  claim that 2DG BitBLT is usable on DY800 requires hardware
  verification that is outside this static-analysis stage.
- The 528×320 framebuffer, RGB565, `+0x30` x-offset and `N=0x01`
  full-refresh behavior are hardware-verified `[HW]`; all other
  syscall/register paths are static-only `[STATIC]` in this stage.
