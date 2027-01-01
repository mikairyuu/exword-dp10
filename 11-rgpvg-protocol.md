# R-GPVG low-level protocol, shaders, display lists and pipeline

> Scope: CASIO EX-word XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00
> (2016-12-09), OS 01.00 (2016-12-16). GPU accesses described here are
> against the `0xFE600000` block and the in-image `Cepheus5 R-GPVG`
> OpenVG/RGL/RGA driver. Addresses are firmware-specific.
>
> Evidence labels: `[STATIC]` = read from the 16 MiB DY800 P1 image;
> `[SDK]` = public Renesas SH7268/SH7269 RGA/RGAH SDK (`RGAH.lib`,
> `RGA.lib`, headers/samples); `[DOC]` = public Renesas/SH or OpenVG
> documentation; `[HW]` = observed on XD-G4800 hardware. See
> `08-graphics.md` for LCDC/OS display details and the high-level summary.

This companion document expands the low-level R-GPVG interface. It
describes packet framing, command classes, shader program words, display
lists, surface descriptors, observed rendering paths and the constraints
that apply to direct MMIO access. It does not reproduce vendor binaries,
firmware routine bodies or generated shader programs.

## 1. Transport, registers and initialization `[STATIC][SDK]`

### 1.1 MMIO helpers and FIFO

- GPU register/FIFO access goes through two tiny helpers: a 32-bit
  aligned write to `base + offset` (`0x8C1724B6`) and an aligned read
  (`0x8C1724AC`). The R-GPVG base used by DY800 is `0xFE600000`.
- Command packets are written word-by-word to `0xFE604000` (base
  `+0x4000`); payload words are pushed directly by the CPU through the
  FIFO.
- A software credit counter at `0x8C6AE478` holds `0x1B7` in the
  initial image; `0x8C26EC44` later stores `0x1FF` before its direct
  12-word init sequence. Packet emitters subtract `payload_words + 1`;
  if the remaining credit is below the requested amount, they call
  synchronization helper `0x8C26DDA8` and reset the software counter to
  `0x104` words. The SDK uses the same credit/refill model with
  `0x1FF`/`0x100` values.
- Generic packet emitter `0x8C26E0A4(base_opcode, payload_count, ptr)`:
  ```
  header = 0xA0000000 | ((payload_count - 1) << 16) | (base_opcode & 0xFFFF)
  payload[0 .. payload_count-1] = ptr[0 .. payload_count-1]
  ```
  `payload_count` is in `1..256`, stored as `count-1` in bits 23:16.
  Header examples observed in code are shown as the resulting header
  word (for example `A00300F0` for base opcode `0x00F0` and 4 payload
  words).

### 1.2 Observed GPU register addresses `[STATIC]`

| Address | Access / value | Observed role |
|---:|---|---|
| `0xFE604000` | write | FIFO push port (all packets and raw words) |
| `0xFE604004` | write `0` | control/reset-like write during init |
| `0xFE60400C` | write `1 << slot` | per-work-slot enable/flag written by the fill submitter `0x8C26FA84` before its packet group |
| `0xFE604010` | read | capability/status value stored in driver state |
| `0xFE604014` | write `0x74F` / `0x73F` / `0` | interrupt mask/enable; `0` written at teardown |
| `0xFE604018` | read | interrupt status; masked by driver state `+0x24` |
| `0xFE60401C` | write | interrupt status clear (status written back) |
| `0xFE604024` | RMW bits 4..7 | init clears bits 4..7, then sets `0x10`, `0x20`, `0x40` one at a time, preserving other bits; live read with the clock enabled was `0x47`, stable across three enable/restore cycles and the RGB565 blit run; observed write sequence does not establish whether bits 4/5 self-clear or persist |
| `0xFE620064` | write `0x1FF`/`0x7F` | sub-block register, init and ISR |
| `0xFE620068` | write `0xFB`/`0x1FF` | sub-block register, init writes `0xFB`, ISR writes `0x1FF`/`0xFB` |
| `0xFE628000` | read | sub-block read after each `0x4024` bit write |
| `0xFE629000` | read | sub-block read after each `0x4024` bit write (read before `0xFE628000`) |
| `0xFE602000` | write `0x107 \| (index << 3)` | execute display-list/work buffer |
| `0xFE602018` | via display list | SDK init and DY800 init template write `1` (`19002018`) |
| `0xFE60201C` | via display list | SDK init and DY800 init template write `1` (`1900201C`, computed as `19002018 + 4`) |
| `0xFE602024`, `0x2028` | via display list | init `19012024` writes `{0x12, 0x12}` to the two-register block; path lists use `19002024` for `+0x2024` only |
| `0xFE602070` | write | display-list base pointer; written by `0x8C27A98A` before execution |
| `0xFE602078` | via display list | single-register `19002078` writes one word; init `19012078` writes a two-register block at `+0x2078/+0x207C` |
| `0xFE60207C` | write / via display list | work-buffer size in `0x8C26DC94`/`0x8C26DDC8`; the second word of init `19012078` is config key2 |
| `0xFE602088`–`0x2094` | via display list | init `19032088` writes `{6, 1, (key1<<16)\|key1, 0}`; path builders use `19002088` and the pair `19012090` (`+0x2090/+0x2094`) |
| `0xFE60208C`–`0x209C` | via display list | DY800 path builders write `+0x208C` singly with `1900208C` and pairs with `19012090` (`+0x2090/+0x2094`) and `19012098` (`+0x2098/+0x209C`); SDK `setPath` uses `1904208C` for a five-word block across this span |
| `0xFE6020F0`, `0x20F4` | via display list | path builder `190120F0` writes a two-word block |
| `0xFE6020F8`–`0x210C` | via display list | init `190520F8` writes a six-word block beginning with `(key2 - 8) >> 1`; allocator also writes `+0x20F8` |
| `0xFE6020FC` | read / via display list | bit 31 status plus low 12-bit value in `0x8C26DC94`; path lists write `+0x20FC` with `190020FC` |
| `0xFE602110`–`0x2118` | via display list | init `19022110` writes three zero words |
| `0xFE60211C` | via display list | init/path lists write an entry/count value via `1900211C` |
| `0xFE602130`–`0x213C` | via display list | init `19032130` writes four config-derived words ending in `0x1000` |
| `0xFE602200` | write `1` | written during init (`0x8C27A7BE`) |
| `0xFE603080`–`0x3088` | via display list | init `19023080` writes three floats (`8.0f`, `256.0f`, `0`) |
| `0xFE6030F0`–`0x3148` | via display list | 3-float transform/vector blocks; headers `190230F0`, `19023100`, `19023110`, `19023120`, `19023130`, `19023140` observed |
| `0xFE603E80` | read / via display list | read at init; `19003E80` writes `read(0x3E80) \| 0x60000000` |
| `0xFE604020` | write | high address bits `ptr & 0xE0000000` written by `0x8C27A98A` before `+0x2000` |

The display-list register-write encoding writes a contiguous block of `n`
32-bit registers starting at the encoded offset; the `n`-word payload is
described in section 4.3.

`+0x2070`, `+0x4020` and `+0x2000` form the work-buffer execution
triplet: helper `0x8C27A98A(ptr, index)` writes `ptr` to `+0x2070`,
`ptr & 0xE0000000` to `+0x4020`, then `0x107 | (index << 3)` to
`+0x2000`. This matches the SDK `__$exe_display_list(workIndex)` word
`0x107 | (workIndex << 3)` written to `+0x2000`.

### 1.3 Configuration and allocation state

`0x8C26DE0E` validates a list of `{key, value}` pairs and sets the
internal configuration words. Defaults and the runtime values captured in
the image differ; both are shown because the firmware updates them after
initialization.

| Global | Key | Default | Values in image | Constraint / observed use |
|---:|---:|---:|---:|---|
| `0x8C6B46C4` | `1` | `0x110` | `0xE0` | `8 < v < 0x401`, `v & 7 == 0`; first dimension used in allocation formula |
| `0x8C6B46C8` | `2` | `0x100` | `0x40` | `0x40 <= v <= 0x400`, `v & 0x3F == 0`; sent as `A0000024` payload and to `+0x207C` by reset path |
| `0x8C6B46D0` | `0x10` | `0x4004` | `0x2404` | nonzero; `(v - 4) & 0xF == 0` |
| `0x8C6B46D4` | `0x20` | `0x84` | `0x54` | nonzero; `(v - 4) & 0xF == 0` |
| `0x8C6B46DC` | `0x100` | `0x1400` | `0x4000` | `v >= 0x20`, `v & 0x1F == 0` |
| `0x8C6B46CC` | derived | — | `0xE000` | `key1 * key2 * 4` |
| `0x8C6B46E0` | derived | — | `0x22498` | `key1*key2*8 + key0x10 + key0x20 + key0x100 + 0x40` |

`0x8C26D41C` builds the key/value list, validates it, and uses
`0x8C26D01A` to allocate five pools through `0x8C29FB34`:

| Pool | Block size | Count | Alignment |
|---:|---:|---:|---:|
| 1 | `key1 * key2 * 4` | 2 | 64 bytes |
| 2 | `key1 * key2 * 4` | 4 | 64 bytes |
| 3 | config `0x10` value | 8 | 32 bytes |
| 4 | config `0x20` value | 16 | 32 bytes |
| 5 | config `0x100` value | 64 | 1 byte |

The exact object types stored in these pools are not all identified;
they are used by the in-image graphics/memory-manager layer rather than
being FIFO commands. `0x8C26D7A4` frees the pools and restores the
default configuration values on teardown.

### 1.4 Initialization and teardown order `[STATIC]`

`0x8C26D41C` (called from `0x8C26C674`) performs:

1. checks the initialized flag at `0x8C6B46C0`; if clear, collects the
   configuration block, calls `0x8C26DE0E`, allocates the five pools,
   and initializes software state;
2. writes `0` to `0xFE604004`;
3. reads `0xFE604010` into the driver state;
4. writes `0xFE620064 = 0x1FF`, `0xFE620068 = 0xFB`;
5. reads status `0xFE604018` and writes it back to `0xFE60401C` to
   clear pending status;
6. registers the GPVG ISR `0x8C26CE40` through the interrupt dispatcher
   (`0x8C172E00`) and writes `0xFE604014 = 0x74F` (also stored at state
   `+0x24`);
7. calls `0x8C26EB14` (zero-program upload, synchronization helper and control-bit sequence below);
8. calls `0x8C26EC44` (initial render-state packet sequence and initial
   auxiliary program upload);
9. allocates a `0x3080`-byte, 32-byte-aligned work/template block,
   calls `0x8C29FB80` and `0x8C29FB8C` on it, and passes the two returned
   values to `0x8C27A7BE` to build the initial display-list template
   (which writes `+0x2200 = 1`);
10. initializes the remaining R-GPVG OpenVG/RGL data structures.

`0x8C26EB14` emits:

- `A0009000` + `{0}`, `A0008000` + `{0}` (two zero program uploads);
- raw FIFO word `0` (through `+0x4000`), then calls `0x8C26DFE8`, which
  invokes `0x8C272426(handle, 1, 0)` and `0x8C272410(handle)` using the
  handle stored at `0x8C6ADF58`;
- read-modify-write of `FE604024`: read, mask with `0xFF0F` (clearing
  bits 4..7), then write with bit `0x10`, `0x20`, `0x40` set one at a
  time; after each write the code reads `FE629000`
  (`FE620000+0x9000`), then `FE628000` (`FE620000+0x8000`), and re-reads
  `FE604024` before setting the next bit.

`0x8C26EC44` clears a `0x24`-byte shader-generator state block at
`0x8C6AE054`, stores a half-float conversion of `1/510` at state `+0x20`,
initializes the state for the two 128-word program streams
(`0x8C6AE078` and `0x8C6AE278`), appends a 27-word auxiliary conversion
program (one 9-word block via `0x8C27BC48` and an 18-word block via
`0x8C27BC94`), uploads both streams with the `0x9F00`/`0x8F00` packet
pair, sets the software credit counter to `0x1FF`, and emits the 12-word
initial state sequence:

```text
A0000054  { 1 }
A0000024  { config key2 value }
A0010130  { 0, 0x03C0 }
A0000110  { 0 }
raw       0x09000000
raw       0x08008000
raw       0x00000000
```

The initial work/template builder `0x8C27A7BE` also constructs a
display list containing:

- `19003E80` + `{read(0xFE603E80) | 0x60000000}`;
- `19012078` + `{0, config key2}` (writes `+0x2078` and `+0x207C`);
- `190520F8` + six words beginning with `(key2 - 8) >> 1` (writes
  `+0x20F8..+0x210C`), `19022110` + three zero words, and `19032130` +
  four config-derived words ending in `0x1000`;
- single writes `19002018` + `{1}`, `1900201C` + `{1}`, and
  `19012024` + `{0x12, 0x12}` (writes `+0x2018`, `+0x201C`, and the pair
  `+0x2024/+0x2028`);
- two 64-bit vertex/path program blocks produced by `0x8C279A38`;
- `19023080` + `{8.0f, 256.0f, 0}` (writes `+0x3080..+0x3088`);
- `19032088` + `{6, 1, (key1 << 16) | key1, 0}` (writes
  `+0x2088..+0x2094`) and `1900211C` + an entry-offset/count value;
- two repetitions of `19002078` + one slot field, `59010000` + `key1`,
  `14000001`;
- a `0x01000000` terminator.

`0x8C26D7A4` teardown only disables the interrupt mask
(`FE604014 = 0`), restores the default configuration, frees allocated
pools/work buffers, and unregisters the ISR. It was not observed to
reset the control register `+0x4004`, the `+0x4024` bits, or the shader
program banks; a fresh init must reprogram them.

### 1.5 Synchronization objects, event patterns and status flow `[STATIC][SDK]`

The driver state at `0x8C6ADF48` (zeroed `0x104` bytes at init) holds
three OS synchronization handles created through `0x8C2723AE`
(`0x8C172318`) at `+0x04`, `+0x08` and `+0x30`, plus six event-state
objects created through `0x8C2723E0` (`0x8C172658`). The event-state
handles map as `+0x18=S1`, `+0x1C=S2`, `+0x10=S3`, `+0x0C=S4`,
`+0x14=S5`, `+0x20=S6`. The underlying state slots live at
`0x8C6AD904 + 20*index` (64 slots; each has an id, in-use flag, event
group/bitmask and a 32-bit pattern). Initial patterns observed in the
image are `S1=0x40`, `S2=0xF0000`, `S6=0xFFFF` and `S5=0x20`; `S3` and
`S4` start at zero.

- `0x8C272420(obj)` reads the current pattern (`obj+0x10`) directly.
- `0x8C272404(obj,value)` / `0x8C27240A(obj,value)` set the pattern
  (`SET=0x10`, with `CALL_INTERRUPT=0x01` for the latter);
  `0x8C272410(obj)` clears it to zero.
- `0x8C272426(obj,mask,flag)` waits with an infinite timeout. `flag=1`
  maps to wait mode 4 in `0x8C1727CC`, which tests
  `(pattern & mask) == mask` (all-bits, confirmed by the `0x8C1727CC`
  loop); `flag=0` maps to mode 0 and tests `(pattern & mask) != 0`
  (any-bit). The underlying wait `0x8C1727CC` has no timeout for `-1`;
  error codes are discarded by the wrapper. With a finite timeout the
  event layer uses `0xFF0A` (elapsed) and `0xFF01` (OS wait failure);
  the DY800 wrappers never use one. `0x8C26DDA8` therefore waits for
  all bits of `S5 & 0x124` (phase bit `0x20` plus status `0x104`) and
  returns the pattern without clearing it; the packet emitters that
  call it reset the software credit counter to `0x104` afterwards.
  `0x8C26DC94` similarly waits for all bits of `S4 & 0x40A`, then reads
  and clears `S4`, and checks bit `0x200` of the captured pattern.
- The three OS handles are used as locks around the graphics
  work/display-list paths (`0x8C2723D2` takes, `0x8C2723DA` releases).
  `0x8C26DAA2`/`0x8C26DAE2` and `0x8C26DB50`/`0x8C26DB8E` lock the
  handle at state `+0x04`; the work-buffer allocation sequence
  `0x8C26D2E4`/`0x8C26D330`/`0x8C26D34A` uses state `+0x30` and the
  state bitmask in `S6`.

The ISR `0x8C26CE40` reads `FE604018`, masks with `state+0x24`
(`0x74F` initially), acknowledges by writing the raw status value to
`FE60401C`, and then distributes the masked status as follows:

| Status bits | Event state | Observed handling |
|---:|---|---|
| `0x001` | `S3` (`+0x10`) | OR-accumulated; change invokes callback state `+0xC4` with the new value |
| `0x104` (`0x100\|0x004`) | `S5` (`+0x14`) | OR-accumulated with bit `0x20` toggled as the phase marker; `0x8C26DDA8` waits on mask `0x124` with any-bit mode and returns the pattern |
| `0x60A` (`0x400\|0x200\|0x008\|0x002`) | `S4` (`+0x0C`) | OR-accumulated; `0x8C26DC94` waits on mask `0x40A` with any-bit mode and tests `0x200` |
| `0x40` | phase bit | switches mask to `0x73F`, writes `FE620064=0x7F`, `FE620068=0x1FF`, `FE604014=0x73F`; clears `S5` bit `0x20` |
| `0x30` | phase bits | switches mask back to `0x74F`, writes `FE620064=0x1FF`, `FE620068=0xFB`, `FE604014=0x74F`; sets `S5` bit `0x20` |

The public SDK `ncg_vg_isr.h` defines interrupt vector numbers only; the
status grouping above is confirmed by code. `0x001`/`S3` is the
completion event the firmware waits for and clears around operations
(`0x8C26DFE8` waits on `S3` bit 0 with all-bits mode); hardware
observation confirmed a fresh `S3` bit after the RGB565 blit and no
`S3` change during create/clear.

At init the driver selects either OS-backed callbacks
(`state+0xC4=0x8C26D2DA`, `+0xC8=0x8C26D330`, `+0xCC=0x8C26D378`,
`+0xD0=0x8C26D3AC`, plus OS objects at `+0xBC`/`+0xC0`) when
`0x8C29B910(0)` returns 1, or the fallback set
(`+0xC4=0x8C26D2A2`, `+0xC8=0x8C26D2E4`, `+0xCC=0x8C26D34A`,
`+0xD0=0x8C26D38E`). In the image the selector reads `0x8C6B4718 = 0`,
so the fallback path is installed. The fallback callback chain stores a
pending callback slot at state `+0xB8` and uses events/state handshakes;
the callback is invoked from ISR context when `S3` changes.

Status polling: `0x8C26CE40` is the sole GPU-range reader of `FE604018`.
The waits observe event-state patterns updated by the ISR (or by
explicit state writes); direct `FE604018` reads and `FE60401C` writes
outside the ack/mask/state sequence leave the patterns observed by
`0x8C272426` unchanged. Task context uses waits and state handshakes
rather than manual ISR invocation.

### 1.6 Ownership and ownership boundary `[STATIC]`

Global graphics-library initialization is guarded by `0x8C6B42E4`:
`0x8C023494` initializes the `0xD1000000` pool and then calls
`0x8C26C674`, which chains `0x8C27500C`, `0x8C26C21A`, `0x8C26D41C` and
`0x8C276BC2`; its cleanup path `0x8C26C6BC` calls `0x8C276BE0`,
`0x8C26D7A4`, `0x8C26C286`, `0x8C27503C` and clears the guard.
`0x8C02365C` tears down the system subsystems and invokes
`0x8C26C6BC` among other finalizers. Library entry is through internal
firmware callers: the driver keeps its credit counter, work-slot
ping-pong, event states, shader generator state and program arrays in
P1 globals; concurrent direct MMIO use would corrupt those globals
unless the firmware library is stopped or its global state is preserved
and restored as a unit.

### 1.7 Clock gating and service state machine `[STATIC]`

The R-GPVG module clock is gated by `MSTPCR2` (`0xA4150038`) bit31.
The full cross-register access inventory is in `01-hardware.md`.

- `0x8C171AE4` clears bit31 and `0x8C171B7A` sets bit31 through the
  pointer at `0x8C6B426C` (`0xA4150038`; duplicate pointer word at
  `0x8C26A4A4`). `0x8C171AE4` also initializes a `0x44`-byte state
  block at `0x8C6AD8B0`.
- R-GPVG library init `0x8C29B940` checks `0x8C6B4708`, calls
  `0x8C29B5B0`, initializes its state arrays and sets `0x8C6B4708 = 1`
  when `0x8C29F866` returns 1. `0x8C29B5B0` calls `0x8C171AE4`, which
  clears bit31 (module clock enabled). Library shutdown `0x8C29B9C6`
  calls `0x8C29B5F6`, whose `0x8C171B7A` call sets bit31 (module clock
  stopped) and clears the library state.
- Graphics subsystem init `0x8C023494` calls `0x8C29B920(0)`,
  `0x8C29B940`, `0x8C29B4B4`, then the GPU driver init `0x8C26C674`.
  Graphics teardown `0x8C02365C` calls `0x8C29B4EE`, the GPU driver
  teardown `0x8C26C6BC`, then `0x8C29B9C6` (which sets bit31), then
  `0x8C17200A`.
- The direct clock helpers `0x8C03417C` (clear bit31, poll until 0) and
  `0x8C0341A2` (set bit31, poll until 1) are used by the font/text
  rendering service state machine `0x8C0341CE(arg)`. Its state variable
  is `0x8C603BF0`:
  - state 0: `0x8C034256` writes `0xA4600000 = 0x06060606`, calls
    `0x8C04F720`, sets state 1;
  - state 1: `0x8C03427E` calls `0x8C023494`, sets state 2;
  - state 2: `0x8C03429A` calls `0x8C0349AA(0x8C603BB0)`,
    `0x8C033C72` and `0x8C033E56`, sets state 3;
  - after state handling, if state is greater than 2 and `arg == 1`,
    `0x8C0341CE` calls `0x8C03417C` to clear bit31 and reopen the
    module clock. The font/text gateway entries `0x8C03437C` and
    `0x8C03441C` call `0x8C0341CE(1)` in a retry loop before their
    text/font operations.
- `0x8C0342D4` (`FD800360[3]`, wrapper `0x8C57EBE4`) runs the state
  machine through state 3 and then calls `0x8C0341A2`, leaving bit31
  set (module clock stopped). `0x8C034316` (`FD800360[4]`) calls
  `0x8C033CCC`, `0x8C034A66(0x8C603BB0)` and `0x8C02365C` (full
  graphics teardown). `0x8C0493EC` calls `0x8C0341CE(0)` up to three
  times and then calls `0x8C034316`.
- `0x8C04A694` (called through `0x8C04A062` and `0x8C04A0A6`) calls
  `0x8C0341A2` on its `param_2` not-2/not-0 branch and on the
  `param_2 == 0, param_3 != 0` branch. On the same branch it later
  reaches `0x8C0341CE(0)` and `0x8C02838C`. If the state is already 3
  and bit31 was set by `0x8C0341A2`, `0x8C0341CE(0)` skips the
  `arg == 1` reopen path, so MSTPCR2 bit31 can remain set while the
  software initialization flags (`0x8C6B42E4`, `0x8C6B46C0`,
  `0x8C6B42CC`) and state variable remain initialized.
- While `MSTPCR2` bit31 is set, direct and helper reads of
  `FE604010`, `FE604014`, `FE604018` and `FE604024` return zero, while
  the cached driver state, guards and ISR metadata remain initialized
  (`[HW]`; see `01-hardware.md` and section 1.8). Clearing bit31 with a
  bounded read-modify-write made the live registers readable while the
  cached driver state, guards, allocator, event, work-slot, arena and
  `SR`/`VBR` state stayed unchanged; restoring bit31 returned the live
  reads to zero. Three consecutive clear/restore cycles showed the same
  live values and retention behavior (`[HW]`).

### 1.8 Runtime state snapshot `[HW]`

Read-only runtime sampling on XD-G4800 (DY800, BIOS/OS 01.00) confirmed
the initialized state described above:

- Environment at the sampling point: `SR=0x40000101`, `VBR=0x8C0B2808`,
  `MMUCR=0xA4004981`, `PASCR=0x80000000`, `PVR=0x10300B00`,
  `PRR=0x00004E00`, `[0x74000000]=0x8C5381C4` and
  `[0x8C5381D0]=0x8C5B6DC0`. A later sample reported
  `MMUCR=0x7800E181` while `AT` (bit 0) remained set; the other gate
  values were unchanged.
- Graphics guards: `0x8C6B42E4=1`, `0x8C6B46C0=1`,
  `0x8C6B42CC=1`, `0x8C6B42D0=0x8C26CE40`, `0x8C6B4718=0`.
- Pool and credit: `0x8C6B428C=0xD1000000`, `0x8C6B4290=0x000A0000`,
  `0x8C6B4294=0xADD203F0`, `0x8C6B4298=0xADD20C40`,
  `0x8C6AE478=0x000001B7`. The words at `0x8C6B46E4` and
  `0x8C6B46E8` both read `0`. A runtime allocation of `0x800` bytes with `0x20`
  alignment returned `0`, with record pointer `0xADD2D5B0`, base
  `0xD104A380` and span `0x00000800` (record fields `+8`, `+0xC` and
  `+0x10` also `0xD104A380`). The list heads read free `0xADD203F0` /
  allocated `0xADD20C40` before the call, free `0xADD203F0` / allocated
  `0xADD2D5C8` after allocation, and the original two heads again after
  release; release returned `0`.
- Configuration words: `0x8C6B46C4=0xE0`, `0x8C6B46C8=0x40`,
  `0x8C6B46CC=0xE000`, `0x8C6B46D0=0x2404`,
  `0x8C6B46D4=0x54`, `0x8C6B46DC=0x4000`,
  `0x8C6B46E0=0x22498`.
- Driver state: `[0x8C6ADF48]=0x10052821`, fields `+0x04=0x1D`,
  `+0x08=0x1C`, `+0x24=0x74F` and `+0x30=0x1B`. Work-slot
  `+0x10` fields read `0xD1092000` for slot 0 and `0xD1084000` for
  slot 1. Driver-state tail words at `0x8C6AE01C` and `0x8C6AE028`
  read `0xD107DB98` and `0xD1081B80`.
- CPG and live GPU readback in the same initialized state:
  `MSTPCR0=0x000E3086`, `MSTPCR1=0`, `MSTPCR2=0xD7DFF78C` (bit31 set),
  `FRQCR=0x0F202203`, `STBCR=0`; direct and `0x8C1724AC` reads agree;
  live `FE604010/14/18/24` read zero while `[0x8C6ADF48]` and the
  service state/guards remain initialized. Values are stable across
  logging and display refresh.
- Clock-enable observation `[HW]`: clearing `MSTPCR2` bit31 changed
  `0xD7DFF78C` to `0x57DFF78C` with `FRQCR` unchanged. Live reads then
  returned `FE604010=0x10052821`, `FE604014=0x0000074F`,
  `FE604018=0x00000000` and `FE604024=0x00000047`, matching direct and
  `0x8C1724AC` reads. Restoring bit31 changed `0x57DFF78C` back to
  `0xD7DFF78C`; live reads returned to zero and cached/software state
  stayed unchanged. Three consecutive enable/restore cycles gave the
  same values and poll status, and `FE604024` stayed `0x47` across
  cycles. `FE604024=0x47` does not establish whether bits 4/5 are
  self-clearing, and `0x70` is not required by the init stream.
- CPU identity fields vary while their predicate invariants hold:
  `MMUCR` was observed at values including `0x78009581`, `0x78002D81`,
  `0xA4004981`, `0x7800E181`, `0xE0004581`, `0xE0007981`,
  `0xE0003D81`, `0x18006981` and `0x1800B981`, always with `AT`
  (bit 0) set; `SR` kept `MD` (bit 30) set and `PASCR` kept bit 31 set.
  Per-field sampling across repeated snapshots and display refreshes
  showed `MMUCR` changing raw value on every snapshot and `SR` changing
  only its low bit in one restore snapshot (`0x40000101` -> `0x40000100`
  then back), while `SR.MD` and `MMUCR.AT` stayed set, `PASCR` bit 31
  stayed set, and `VBR`, the display pointer, `PVR`, `PRR` and the
  dispatcher literal table stayed constant. Identity checks therefore
  use predicates for `SR`, `PASCR` and `MMUCR` and exact values for the
  remaining fields.
- Event states: all six handles stored at state offsets
  `+0x18`, `+0x1C`, `+0x10`, `+0x0C`, `+0x14` and `+0x20` resolved
  to valid entries of the 64-slot array at `0x8C6AD904 + 20*i`.
  Observed patterns were `S3=0x0001`, `S4=0x0000`, `S5=0x0020` and
  `S6=0xFFFF`.
- Code-entry reads: byte-wise checks over the first 32 bytes of 15
  routine entry points matched the image values for all 15, including
  the 2-byte-aligned entries `0x8C26E3AA`, `0x8C26F0B2`,
  `0x8C27248A` and `0x8C17207A`. SH-4A requires 4-byte alignment for
  32-bit loads, so code-prefix checks use 8-bit loads.

## 2. FIFO packet reference `[STATIC][SDK]`

### 2.1 Packet families and observed roles

Counts are payload words. Header shown as the literal word for that
count; where a variable count is used, the header base is given.

| Header / base | Count | Observed payload / role | Evidence |
|---|---:|---|---|
| `A0000024` | 1 | init work/config value (`key2`) in `0x8C26EC44`; SDK init sends work-buffer stride with this opcode | `[STATIC]`; SDK init uses same packet |
| `A0000040` | 1 | second word of mode pair (`0x8C26EA40`) | `[STATIC][SDK]` |
| `A0000054` | 1 | init fixed value `1`; in `0x8C26FA84` carries the selected work-slot index (`0`/`1`) | `[STATIC][SDK]` |
| `A0000110` | 1 | mode/flags; DY800 `0x8C26EA40` ORs `0x80000000`, SDK `__$set_mode` ORs `0x00400000`; also sent with `0` in init/path setup | `[STATIC][SDK]` |
| `A0010130` | 2 | init words `{0, 0x03C0}` (SDK init sends `{0, 0}`) | `[STATIC][SDK]` |
| `A0010020` | 2 | DY800 fill/work-slot packet in `0x8C26FA84`; payload is `{slot+0x10, slot+0x08}` from the selected `0x1C`-byte slot record (observed base pointer and size field) | `[STATIC]` |
| `A0010028` | 2 | `{desc+0x1C, desc+0x14}` surface/state pair (`0x8C26E352`) | `[STATIC]` |
| `A0020010` | 3 | destination/surface format: `{desc+0x1C, desc+0x14, format_word}` (`0x8C26E2C0`) | `[STATIC][SDK]` |
| `A000020C` | 1 | payload `0`; emitted at start of `0x8C26F0B2` draw builder | `[STATIC]` |
| `A0000044` | 1 | return value from the preceding `0x8C26E3AA` call; emitted in `0x8C26F0B2` mode `0x1B03` | `[STATIC]` |
| `A00300F0` | 4 | colour/alpha floats (`0x8C26E6E0`); raw word bytes map to float order byte0, byte3, byte2, byte1, each divided by `255.0f` | `[STATIC][SDK]` |
| `A0000600`, `A000061C` | 1 each | DY800 fill/state scalar packets emitted by `0x8C26FA84` | `[STATIC]` |
| `A001060C` | 2 | DY800 fill/state pair emitted by `0x8C26FA84` | `[STATIC]` |
| `A0010604` | 2 | descriptor parameters (`0x8C26E904`, `0x8C26E9A8`) | `[STATIC]` |
| `A0010614` | 2 | second coordinate/parameter pair (`0x8C26E9A8`) | `[STATIC]` |
| `A0000620` | 1 | float scalar (`0x8C26E9A8`) | `[STATIC]` |
| `A0010638` | 2 | fixed `{0, 1.0f}` in `0x8C26E76E`; also used as a state pair by `0x8C26F0B2`/`0x8C26FED8` | `[STATIC]` |
| `A000030C` | 1 | vertex/format selector: `0x10` for the 16-bit descriptor tag `0x1C00`, `0x20` for `0x1C01`, else `0x30` | `[STATIC]` |
| `A0010630` | 2 | vertex active-entry bitmask: for `n <= 32`, `{ (1 << (n-1)) - 1, 0 }`; for `n > 32`, `{ 0xFFFFFFFF, (1 << (n-33)) - 1 }` | `[STATIC]` |
| `A0xx2000`, `A0xx0638` | variable `n` | vertex data upload streams in `0x8C26E76E`; header uses `(n-1)<<16`. `0x2000` sends the second word of each 8-byte entry, `0x0638` sends the first word | `[STATIC]` |
| `A0FF2000` | 256 | table upload using base opcode `0x2000` with count 256: `0x8C270752` packs four 8-bit input arrays into 256 words `(a<<24)\|(b<<16)\|(c<<8)\|d`; `0x8C2709E2` sends 256 host 32-bit words | `[STATIC]` |
| `A001021C`, `A0010238` | 2 each | SDK `set_src`/`set_mask` coordinate packets; DY800 `0x8C26E3AA` emits the computed 2-word form when its 3-word flag (`0x40`) is clear | `[SDK][STATIC]` |
| `A002021C`, `A0020238` | 3 each | DY800 `0x8C26E3AA` widened coordinate packets used when the `0x40` flag is set (extra transform/coordinate component) | `[STATIC]` |
| `A0030228`, `A0030328`, `A0030244`, `A0030344` | 4 each | DY800 transform packets (two matrices/offsets) in `0x8C26E3AA` scale/rotate modes | `[STATIC]` |
| `A0050200` | 6 | SDK final `set_src`/`set_mask` draw packet | `[SDK]` |
| `A0060200`, `A0060300` | 7 | DY800 final draw packet; selector `param_4` adds `0x100`; fields: `{desc+0x1C, desc+0x14, desc+0x04, mode_word, ((w-1)<<16)\|(h-1), (x<<16)\|y, param_9}` | `[STATIC]` |
| `A001080C` | 2 | writes two raw IEEE-754 floats to `US0R0` (`0x2080C`) and `VS0R0` (`0x20810`): TX0 fractional coordinate offsets applied after the linear transform; floor-sampled (`texel = floor(linear_columns * local_xy + offset)`); defaults `0.5f/0.5f`; TX0 only | `[STATIC][SDK][HW]` |
| `A002080C` | 3 | SDK render second coordinate packet | `[SDK]` |
| `A0010818`, `A0020800` | 2 / 3 | DY800-only transform/state packets in `0x8C26F0B2` | `[STATIC]` |
| `A0xx9000`, `A0xx8000` | variable | main program upload pair; `0x8C26EADE` emits `0x9000` first and `0x8000` second. SDK `__$set_program` emits `0x8000` then `0x9000` | `[STATIC][SDK]` |
| `A0xx9F00`, `A0xx8F00` | variable | auxiliary program upload pair; `0x8C26EAA8` emits first stream with base `0x9F00`, second with `0x8F00`; DY800-specific auxiliary bank | `[STATIC]` |

The program-upload helpers `0x8C26EAA8` and `0x8C26EADE` append two zero
32-bit words to each stream and include those two zeros in the packet
count. The vertex-data uploads in `0x8C26E76E` send exactly `n` words and
do not add terminators. `0x8C26E0A4` itself is also used for fixed
packets; only the program-upload helpers add termination zeros.

### 2.2 Raw (non-`A0`) FIFO words

The following single 32-bit FIFO words are emitted directly rather than
through a packet header. These are internal field names; their
values and contexts are repeatable `[STATIC]`:

| Word | Context / emitted by |
|---:|---|
| `0xD8000000` | followed by packed rectangle words and a `0x080080xx` word (`0x8C26EE5E`, `0x8C26F012`, `0x8C26FA84`) |
| `0x08008000` | init/render setup (`0x8C26EC44`, `0x8C26E76E`, `0x8C26F0B2`, `0x8C26FF9C`, `0x8C27037C`) |
| `0x08008002`, `0x08008006`, `0x08008086` | SDK render variants |
| `0x08008022`, `0x08008026`, `0x080080A6` | DY800 render variants (`0x8C26EE5E`, `0x8C26F012`, `0x8C26FA84`) |
| `0x09000000` | init/program/geometry setup preceding `0x08008000` |
| `0x00000000` | zero raw FIFO word during reset; also appears in byte/metadata sequences if interpreted as plain words, not packet headers |

`0x080080xx` low-byte variants appear to be a family of command/control
words; these raw words are distinct from packet headers because their
top byte is `0x08`/`0x09`/`0xD8`, not `0xA0`.

### 2.3 DY800 vs SDK protocol deltas `[STATIC][SDK]`

- DY800 keeps the SDK packet framing and the surface/colour/state
  opcodes, but adds wider payloads (`A002021C`/`A0020238` count 3 instead
  of 2, draw count 7 instead of 6) and selector bits (`+0x100`) in the
  coordinate/draw headers.
- DY800 introduces a vertex-data upload mechanism (`A0xx2000` +
  `A0xx0638` + `A0000630` + `A000030C`); RGAH places path/vertex input in
  a host work buffer/display list instead.
- DY800 has an auxiliary program bank (`0x9F00`/`0x8F00`) used for the
  programs produced before the main blend program; RGAH uses the
  `0x8000`/`0x9000` pair.
- DY800 mode-set packet ORs `0x80000000` into the mode word; RGAH ORs
  `0x00400000`. It also sends raw `0x09000000`, `0x08008000` and
  `0x080080xx` variants; RGAH's set uses `0x08008000`, `0x08008002`,
  `0x08008006` and `0x08008086`.
- DY800's initial control sequence explicitly writes
  `FE620068 = 0xFB` and reads `0xFE628000`/`0xFE629000` around the
  `0xFE604024` bit sequence; RGAH init toggles the same `0x4024` bits
  with the two sub-block reads as DY800-specific steps.
- Both paths clear bits 4..7 of `FE604024` before sequencing bits 4, 5
  and 6. DY800 reads `FE604010` and writes `FE604004 = 0` during init;
  the SDK helper exposes `0xFE604010` through `RGAHDrv_getVersion`.

## 3. Pixel-shader program architecture `[STATIC][SDK]`

### 3.1 Streams, upload and termination

- DY800 has two 512-byte program arrays at `0x8C6AE078` and
  `0x8C6AE278` (128 32-bit words each), a generator state block at
  `0x8C6AE054` and a program-upload helper pair.
- Program generators write matching instruction positions into both
  arrays. `0x8C26EADE` uploads the first array with base opcode `0x9000`
  and the second with `0x8000`; auxiliary programs generated before the
  main blend program use `0x9F00` and `0x8F00` (`0x8C26EAA8`). Each
  upload adds two zero words after the generated words and includes them
  in the packet count. DY800 uploads the first array with `0x9000` and the second with
  `0x8000`; the public SDK header declares alpha/colour streams without
  fixing an order for these two base opcodes.
- A zero word `0x00000000` is the program terminator/trap value.
  `0x01000000` is an inactive-stream filler/NOP emitted where the other
  stream contains a real instruction.
- The generator state block stores per-program instruction counters and
  register-allocation cursors (fields at `+0x0C`, `+0x10`, `+0x14`,
  `+0x18`, `+0x1C`, etc.). The instruction counter is reset per builder
  sequence; aux and main programs are therefore separate uploaded
  programs.

### 3.2 Instruction word layouts `[STATIC][SDK]`

The public RZA1H archive's DWARF `.debug_macro` records (GCC 4.9.3,
`rgahdrv_pshader.o` / `rgahdrv_vshader.o`) expose the exact shader
encoders. They supersede the earlier 7-bit-opcode grouping inferred only
from DY800 constants: the shader opcode is an **8-bit field in bits
31:24**, and the lower fields have fixed encodings.

Pixel-shader (32-bit word) encoders:

```
R1(op,mask,imm,s0,d)  = op<<24 | mask<<20 | imm<<12 | s0<<5 | d
R2(op,mask,s1,s0,d)   = op<<24 | mask<<20 | s1<<10 | s0<<5 | d
I6(op,mask,imm,s0,d)  = op<<24 | mask<<20 | imm<<10 | s0<<5 | d
I16(op,imm,s0,d)      = op<<24 | imm<<10 | s0<<5 | d
I16M(op,imm,mask,d)   = op<<24 | imm<<10 | mask<<5 | d
M(op,s3,s2,s1,s0,d)   = op<<24 | s3<<20 | s2<<15 | s1<<10 | s0<<5 | d
MM2(op,mask,s2,s1,s0,d)= op<<24 | mask<<20 | s2<<15 | s1<<10 | s0<<5 | d
F(op,imm)             = op<<24 | imm
```

Known PSI opcodes: `N2P=0x61`, `ASAT=0x65`, `FADD=0x35`, `FSUB=0x36`,
`FMUL=0xD0`, `MOVC=0x40`, `MOVCB=0x4A`, `MOV=0x48`, `MOVI=0x80`,
`MOVIM=0x84`, `MAC=0xC0`, `MACS=0xC4`, `MACB=0xC8`, `MAD=0xC2`,
`MSU=0xCA`, `GRR=0x92`, `GRW=0x93`, `RPC=0x50`, `NOP=0x01`, `TRAP=0x00`.
For example, `0x61100000` is `N2P(mask=1)` and `0x61E00000` is
`N2P(mask=0xE)`. `0x401AA1A0` is
`MOVC(mask=1, imm=0xAA, s0=0x0D, d=0)`, and `0x401FF1A0` is the same
`MOVC` with `imm=0xFF`; `0x8000001E` is `MOVI(imm=0, s0=0, d=0x1E)`.

Vertex-shader instructions are 64-bit `{HI, LO}` pairs for instruction
index `i`: `HI = dl[2*i+1]`, `LO = dl[2*i]`:

```
HI_I24 = op<<24 | mask<<16 | d0<<10 | swz0<<2 | (s0>>4)
LO_I24 = s0<<28 | imm
HI_R2  = op<<24 | mask<<16 | d0<<10 | swz0<<2 | (s0>>4)
LO_R2  = s0<<28 | swz1<<20 | s1<<14
```

Known VSI opcodes: `MOV=0x41`, `RCP=0x46`, `DP3=0x85`, `MUL=0x89`,
`MOVI=0x01`, `BRA=0x15`, `BRM=0x1A`, `TRAP=0x17`. Known VSR IDs include
`IN0..2=0..2`, `UA=16`, `UD=17`, `ED=22`, `V0..3=37..40`, `TMP0..3=43..46`,
`MTX0..2=53..55`, `OMZ=60`; PSR IDs include `ZERO=0`, `ONE=1`,
`MINUS_ONE=2`, `HALF=3`, `T0..T3=4..7`, `DST=8`, `MASK=9`,
`COVERAGE=10`, `UV=13`, `COLOR=14`, `PALETTE=17`, `TMP_START=18`,
`END=30`.

### 3.3 Observed instruction families `[STATIC]`

With the 8-bit opcode layout, the observed PSI opcode families are:

| Opcode | Common words | Generator evidence |
|---|---|---|
| `0x40` (`MOVC`) | `0x401AA1A0`, `0x40EAA1A0`, `0x401FF1A0`, `0x40EFF1A0`, `0x401B11A0`, `0x40EB11A0`, `0x401003DD`, `0x40E003DD`, `0x407003DD` | paired ALU/mux/format selection; conditional on format flags and source/destination modes |
| `0x4A` (`MOVCB`) | `0x4A1AA1A0`, `0x4AEAA1A0`, `0x4A1551B1`, `0x4AE551B1`, `0x4A1001B1`, `0x4AE001B1` | auxiliary/format conversion computations (`0x8C27B...`/`0x8C27E...`) |
| `0x61` (`N2P`) | `0x61100000`, `0x61E00000`, `0x61100100`, `0x61E00100`, `0x611001C0`, `0x61E001C0` | register import / format copy / interpolate; paired mask |
| `0x65` (`ASAT`) | `0x65100000`, `0x65E00000`, `0x65100100`, `0x65E00100` | second format/alpha variant |
| `0x69` | `0x69100000`, `0x69E00000`, `0x69100080`, `0x69E00080` | copy/format variant |
| `0x6D` | `0x6D100000`, `0x6DE00000`, `0x6D100080`, `0x6DE00080` | copy/format variant |
| `0x80` (`MOVI`) | `0x8000001E`, `0x8000001D`, `0x80...` with `half_word << 10` | load half-float constant into the low 5-bit destination register |
| `0x92` (`GRR`), `0x93` (`GRW`) | `0x92000C00`, `0x92000400`, `0x92000800`, `0x93000FA0`, `0x930003A0`, `0x930007A0`, `0x93000BA0` | immediate/state/constant operations |
| `0xC0` (`MAC`) | `0xC0008000`, `0xC0100000`, `0xC0000000`, `0xC0108000`, `0xC0008820`, `0xC0A08820`, `0xC010C400` | blend/composite arithmetic; antialias variants use `0xC0008820`/`0xC0A08820` |
| `0xC4` (`MACS`) | `0xC4108020`, `0xC4008000` | paired arithmetic/compositing |
| `0xC8` (`MACB`) | `0xC8209820`, `0xC82090A0`, `0xC8600000`, `0xC8028918` | premultiply/blend sequence |
| `0xCA` (`MSU`) | `0xCAAB0000`, `0xCAA80000`, `0xCAA84000` | matrix/coverage/compositing constants (`0x8C27E...`/`0x8C27D...`) |
| `0xE1...`/`0xF...` words | `0xE11...`/`0xF...` constants | auxiliary conversion blocks generated through `0x8C27BB80`; operands not decoded |

`FMUL` (`0xD0`) and `0x69`/`0x6D` are further opcodes in the public
RZA1H macro set; semantics for the non-assigned words remain
static-only.

Generator call sites and mode selectors identify which stages use each
opcode family; the arithmetic equations are not encoded in these
constants alone.

### 3.4 DY800 shader generators `[STATIC][SDK]`

The generator family in `0x8C27B888..0x8C27E8CE` is the DY800
counterpart of the RGAH `rgahdrv_pshader` generator family. Sizes below
are words emitted into each stream (when both streams are updated), not
bytes.

| Entry | Words (per stream) | Dependencies / observable behavior | Observed role / call site |
|---:|---:|---|---|
| `0x8C27B888` | variable | helper; updates `+0x1C` counters and emits paired register/setup words | Shared helper used by `0x8C27CC76` and `0x8C27D162` |
| `0x8C27BFF2` | 3 | converts a coordinate/size difference via `0x8C27F466`; uses `0x1000000`, `0x8000001E`, `0x401003DD/40E003DD`, `0x93000FA0` | coordinate/scale setup |
| `0x8C27C036` | 0-1 | tests state flags bits 0 and 1; emits `0x61100100/0x61E00100` or `0x65100100/0x65E00100` | conditional format/source select |
| `0x8C27C07E` | 11 | 4 register copies + 7 fixed mux/ALU words; uses `0x401AA1A0/40EAA1A0/401FF1A0/40EFF1A0`, `0xC4108020` | constant match to SDK `pshader_interpolate` |
| `0x8C27C242` | 24 | large format-dependent sequence with many branches; uses `0x92000C00`, `0x48F00000`, `0x48E00000`, `0x401B11A0/40EB11A0`, `0x40DB100D`, `0x40EB100D` | sky image-format copy; SDK `pshader_copy` counterpart |
| `0x8C27C650` | 7 or 11 | same structure as `0x8C27C07E` but with `0x6910/0x69E0` and `0x6D10/0x6DE0` families | alternate format copy/interpolate variant |
| `0x8C27C850` | 1 | tests state flag bit 1; selects pair `0x6D100080`/`0x6DE00080` vs `0xC8101000`/`0x6DE00080` | simple source/format select |
| `0x8C27C87C` | 4 | shared sequence using `0xC8209820`, `0x92000C00`, `0x92001000`, `0xC8600000` | premultiply/alpha stage |
| `0x8C27C8DC` | 9 | uses `0x4A1551B1/4AE551B1`, `0xC82090A0`, `0x4AE001B1`, `0x48100220/48E00220`, `0x4A1001B1`, `0xC410C400`, `0xC0008000` | multiply/blend/alpha sequence |
| `0x8C27C998` | variable (2..) | tests flags; emits `0xC0100000`, `0x65100000/65E00000` and paired select words | conditional combine |
| `0x8C27CAD0` | variable (5+) | mode-dependent with `0x92000400/0800`, `0x33100400/34100000`, `0x33E00400/34E00000` | blend/alpha stage |
| `0x8C27CC76` | variable (mode dispatch) | `param_4` = `0x2000..0x2008` plus fallback; 1..9+ words; uses `0x40100000/C4108020/40E00000/C0008000` and other paired templates; calls `0x8C27B888` | compositing/blend mode dispatch |
| `0x8C27D162` | variable (large) | same `0x2000..0x2008` mode dispatch, invokes `0x8C27B888`; long per-mode sequences using `0x92000C00`, `0x9300...`, matrix/coverage constants | second compositing/blend variant |
| `0x8C27D8C0` | 4 | special word sequence with `0x01000000` and a word carrying `0x0A000000` flag | destination/shift setup helper |
| `0x8C27D8E8` | 1 | single pair into both streams | simple register/format op |
| `0x8C27D902` | 2 | two paired words using `0xC0000000` template | simple register/format op |
| `0x8C27D990` | 2-4 | mode/flag-dependent pair with half-float/constant bits in F4 | conditional setup |
| `0x8C27DA46` | variable | destination-format clamp/convert stage; reads state `+4`, `+8`, `+0x20`; handles formats with `0x40FFF000/40EFF000`, `0x61100000/61E00000`, `0x69100000/69E00000`, `0x48100000/48E00000`; called by every draw builder | format conversion / clamp at draw tail |
| `0x8C27DE38` | 1-4 | mode-dependent using `0x401E7000/40EE7000`, `0xC4108020`, `0xC4008000`, `0x48100000/48E00000`, `0x40100000/40E00000` | special draw/format stage |
| `0x8C27E02C` | 15 | fixed paired sequence with `0x40100000/40E00000`, `0xC4108020`, `0xC0008000`, `0x33100000/34100000` families | used by `0x8C26FF9C` |
| `0x8C27E170` | 3 | `0x52000000`, `0x40100000/40E00000`, `0x33100000/34100000` template | used by `0x8C26FF9C` |
| `0x8C27E21C` | 32 | unrolled pattern with looped `0x9200...`, `0x33.../0x34...` constants and paired register updates | 2D-kernel convolution program used by `0x8C27037C` |
| `0x8C27E504` | 39 | long fixed paired program; uses `0x82000000` and many `0x33/0x34` constants | separable-kernel convolution program used by `0x8C27037C` |
| `0x8C27E7EA` | 1 | `param_4` 8/4/2/other maps to `0xFF/0xAA/0x55/0` shifted left 12, ORed into both streams | 1/2/4/8-bit alpha-mask bit expansion |
| `0x8C27E8CE` | 1-4 | conditional final pair; uses `0x65100000/65E00000`, `0x48000000`, `0xC0100000` | final blend/coverage stage; shared by draw builders |
| `0x8C27BB80` | 9 | builds a 9-instruction converter block from four 16-bit half-float words; loads immediate into register `0x1E` and uses fixed template registers `0x1D`/`0x1E` | auxiliary colour/coordinate conversion |
| `0x8C27BC48` | 9 | converts four float constants (`0.2126`, `0.7152`, `0.0722`, `1.0`, Rec.709 luma coefficients) via `0x8C27F466` and calls `0x8C27BB80` | luminance/alpha conversion block used by init |
| `0x8C27BC94` | 18 | appends two 9-instruction blocks using caller half-word values | auxiliary conversion block; used by init/F0B2 |
| `0x8C27BCD8` | 18 | appends two 9-instruction blocks using `desc+4`/`desc+0xC` data | special vertex/format conversion path in `0x8C26E76E` |
| `0x8C27BD1E` | 45 | appends five 9-instruction blocks using `desc+8..+0x20` fields | conversion block used by `0x8C26FF9C` |
| `0x8C27BDD8` | variable | uses `0x8C27F466` half-float conversion for kernel/scale parameters, then `0x8C27BB80` blocks | convolution-kernel conversion used by `0x8C27037C` |

`0x8C27F466` is a float-to-half-float converter used by the auxiliary
generators; `0x8C27F466` is the DY800 counterpart of the SDK
`pshader_f16` helper. The SDK `pshader_interpolate` constant set
(`0x61100000`, `0x61E00000`, `0x65100000`, `0x65E00000`, `0x401AA1A0`,
`0x40EAA1A0`, `0x401FF1A0`, `0x40EFF1A0`) and DY800 `0x8C27C07E`
correspond directly; the other DY800 generators extend that family for
OpenVG paths, masks and destination-format conversion.

## 4. Vertex/path 64-bit programs and display lists `[STATIC][SDK]`

### 4.1 64-bit program entries

The work/display-list buffer and the vertex/path program builders use
8-byte entries, two 32-bit words `{w0, w1}`. Control and data roles are
entry-dependent rather than fixed to one word: some entries put an
operation/target in `w1`, while block headers and flag carriers put it in
`w0`. Observed value classes include `[STATIC]`:

- **`0x17xxxxxx`**: end/control. `{0, 0x17000000}` terminates init/clear and
  other generated blocks; clear entries instead use
  `{0x170F0000, 0x89035BFC}` and `{0x170F0000, 0x89035AA8}`, so the low
  part of the first word also carries flags/operands.
- **`0x14xxxxxx`**: branch/link. Entries such as `{target, 0x14000000}`
  point to another entry index; SDK `vshader` dispatch tables use the same
  class.
- **`0x13xxxxxx` / `0x15xxxxxx`**: conditional/branch and
  branch/return-style targets in composite programs, usually in `w1` with
  the target index in `w0`.
- **`0x1B000000`**: block/parameter marker. `0x8C279A38` writes it as a
  block header in `w0`; stage helpers also use it as `w1` with a
  context/parameter word in `w0` (e.g. `value, 0x1B000000`).
- **`0x1C000000`**: section/block-closing marker, usually `w1` with flags
  such as `0`, `0x20000000`, `0x30000000` or `0x40000000` in `w0`.
- **arithmetic/vector constants and opcodes**: values with top bytes such
  as `0x41`, `0x89`, `0x85`, `0xAE`, `0x8C`, `0x48`, `0x4A`, `0xC5`,
  `0x82`, `0xCB`, `0xCA`, `0xBE`, `0xBF`, `0xBB`, `0xDE`, `0x9B`, `0x6B`,
  `0x6E`, `0x7B`, `0x84`; their exact operand fields are not fully decoded.

The SDK `RGAHDrv_vshader_clear` sequence is reproduced by DY800
`0x8C295A92`: two `{0x170F0000,0x89035BFC}`/`{0x170F0000,0x89035AA8}`
clear entries, an entry `{0xC0000000,0x410D5BFF}` from helper
`0x8C295A40`, and `{0,0x17000000}` terminator. The SDK `vshader_init`
entries use the same `0xC0000000` plus `0x410D97FF/9BFF/9FFF/A3FF`
family. DY800 helper `0x8C295AE0` emits a larger init block using
`0x4103AF80`, `0x41035B82`, `0x4107AFFC` and `0x410BAEA8` with flag
words such as `0x10000000`, `0xB0000000`, `0x20000000` and
`0x40000000`, then calls `0x8C295A40` before terminating with
`{0,0x17000000}`.

### 4.2 DY800 composite program builders

Two large builders assemble the 64-bit vertex/path program at
initialization:

- Wrapper `0x8C279A38` calls `0x8C2956CC` (first block) and `0x8C29893C`
  (second block), writes block headers and returns the total word length.
- `0x8C2956CC` allocates an `0xE0`-byte stack context, clears it, calls
  roughly 60 helper stages (helper addresses from `0x8C2908C4` through
  `0x8C2954E0`), and copies selected context start indices back into the
  caller's state object.
- `0x8C29893C` allocates an `0xA4`-byte context and calls ~40 stages
  (`0x8C295A92` through `0x8C298872`), storing each stage's starting
  entry index at context offsets. The context starts with a copy of the
  first word of the state object at `0x8C6AE4E4`. Recorded offsets:

| Context offset | Stage entry | Context offset | Stage entry |
|---:|---:|---:|---:|
| `+0x04` | `0x8C295A92` | `+0x3C` | `0x8C297086` |
| `+0x08` | `0x8C295AE0` | `+0x40` | `0x8C297146` |
| `+0x0C` | `0x8C295BB4` | `+0x44` | `0x8C297182` |
| `+0x10` | `0x8C295C98` | `+0x48` | `0x8C297250` |
| `+0x14` | `0x8C295DB8` | `+0x4C` | `0x8C2972D0` |
| `+0x18` | `0x8C295E40` | `+0x50` | `0x8C297348` |
| `+0x1C` | `0x8C295F98` | `+0x54` | `0x8C2973D0` |
| `+0x20` | `0x8C296172` | `+0x58` | `0x8C29745C` |
| `+0x24` | `0x8C296284` | `+0x5C` | `0x8C29751C` |
| `+0x28` | `0x8C2964F8` | `+0x60` | `0x8C2975F8` |
| `+0x2C` | `0x8C29664A` | `+0x64` | `0x8C297704` |
| `+0x30` | `0x8C296C80` | `+0x68` | `0x8C297788` |
| `+0x34` | `0x8C296E9C` | `+0x6C` | `0x8C29784A` |
| `+0x38` | `0x8C296F86` | `+0x70` | `0x8C297930` |
| — | — | `+0x74` | `0x8C297A3C` |

The stage helpers append blocks, record branch targets, and patch
indices in the context. The program is built once at initialization
(`0x8C27A7BE` is reached only from the GPU init path), not regenerated
for every draw; per-draw variation is supplied through display-list
register writes and state registers.

`0x8C279A38` wraps the two builders in 64-bit block records:

```text
word 0: 0x1B000000 | (N - 1)
word 1: 0
N * 2 words: 64-bit vertex/path entries from 0x8C2956CC

word 0: 0x1B000000 | (M - N - 1)
word 1: N
(M - N) * 2 words: 64-bit entries from 0x8C29893C
```

Thus the first block starts at vertex-entry index 0 and the second block
continues at index `N`; `0x1B000000` combines a block/count tag with
payload words when interpreted as a 32-bit command.

### 4.3 32-bit display-list command vocabulary `[STATIC][SDK]`

| Form | Encoding | Observed use |
|---|---|---|
| Register block write | `0x19000000 \| ((n-1)<<16) \| reg16`, followed by `n` words | Writes `n` 32-bit words to the contiguous register block starting at offset `reg16`. DY800 examples: `19002088` + 1 word -> `+0x2088`; `19012090` + 2 words -> `+0x2090/+0x2094`; `190230F0` + 3 floats -> `+0x30F0..+0x30F8`; `190520F8` + 6 words -> `+0x20F8..+0x210C`. SDK `1904208C` + 5 words -> `+0x208C..+0x209C` |
| `0x5901xxxx` / `0x5902xxxx` | `0x59010000` + one packed `(x<<16)\|y` word, or `0x59020000` + two packed words per record | Path/vertex coordinate command; `0x59020000` is repeated before each two-word coordinate pair. SDK uses `0x59010001` and `0x59020002/03`; the low 16-bit field varies across observed lists |
| `0x5800xxxx` | `0x58000000 \| op` followed by opcode-dependent coordinate/immediate words | Path/stroke geometry stream; the low byte is a path command (e.g. `0x02` end marker), with several builders reading 8-, 16- or 32-bit coordinate arrays (`0x8C27A2A4`, `0x8C27A3C6`, and neighboring builders) |
| Block marker | `0x1B000000 \| (count-1)` or `0x1B000000` with payload | Vertex-program block header in `0x8C279A38` or link/parameter entry in list builders such as `0x8C27A0A0`, `0x8C27A1C2`, `0x8C27B7C6` |
| Work-slot preamble word | `0x14000000 \| (0x4000 << slot)` (`0x14004000` for slot 0, `0x14008000` for slot 1), followed by two words | Emitted in the per-draw/path list preamble by `0x8C27AD6C`, `0x8C27B1E6`, `0x8C27B400`, `0x8C27B5BC` |
| Terminator | `0x01000000` | End-of-list marker; generated lists end with this word |

### 4.4 Registers written through display-list `0x19` commands

The `0x19` header selects a contiguous register block; the table groups
the observed payloads by base offset. Observed payloads by base offset:

| Register block | Words | Observed payload / context |
|---:|---:|---|
| `+0x2018` | 1 | Init template writes `1` (`19002018`) |
| `+0x201C` | 1 | Init template writes `1` (`1900201C`, computed as `19002018+4`) |
| `+0x2020` | 1 | Path byte/coordinate builders write a header/list value |
| `+0x2024`, `+0x2028` | 1 or 2 | Init `19012024` writes `{0x12, 0x12}`; path lists use `19002024` for `+0x2024` only |
| `+0x2078` | 1 | Single-register write in per-draw and path lists (`19002078`) |
| `+0x2078`, `+0x207C` | 2 | Init `19012078` writes `{0, config key2}`; `+0x207C` is also written directly by `0x8C26DC94`/`0x8C26DDC8` |
| `+0x2088` | 1 | Path/list setup writes counts such as `6`, `5` (`19002088`) |
| `+0x2088`..`+0x2094` | 4 | Init `19032088` writes `{6, 1, (key1<<16)\|key1, 0}` |
| `+0x208C`..`+0x209C` | 1+2+2 | DY800 path builders write `+0x208C` with `1900208C`, `+0x2090/+0x2094` with `19012090`, and `+0x2098/+0x209C` with `19012098`; SDK `1904208C` writes all five as one block |
| `+0x2090`, `+0x2094` | 2 | Path builder `19012090` writes a coordinate/rectangle pair |
| `+0x2098`, `+0x209C` | 2 | Path builders `19012098` write a two-word block |
| `+0x20F0`, `+0x20F4` | 2 | Path builder `190120F0` writes a clip/coordinate pair (includes `0`, `0x07FF07FF` in observed paths) |
| `+0x20F8`..`+0x210C` | 6 | Init `190520F8` writes six words; first is `(key2-8)>>1`, then `0`, three state fields and `1` |
| `+0x20FC` | 1 | Single-register write in path/list setup (`190020FC`); also read by allocator `0x8C26DC94` |
| `+0x2110`..`+0x2118` | 3 | Init `19022110` writes three zero words |
| `+0x211C` | 1 | Entry/count or offset index (`entryCount << 3` in observed init/path lists) |
| `+0x2130`..`+0x213C` | 4 | Init `19032130` writes four config-derived words ending in `0x1000` |
| `+0x3080`..`+0x3088` | 3 | Init `19023080` writes floats `8.0`, `256.0`, `0` |
| `+0x30F0`..`+0x3148` | 3-float groups | Transform/vector blocks; observed block headers address `+0x30F0`, `+0x3100`, `+0x3110`, `+0x3120`, `+0x3130`, `+0x3140` |
| `+0x3E80` | 1 | First command of init template: `read(0xFE603E80) \| 0x60000000` |

The `0x19` register-write form is a compact embedded register-write
command, not a separate packet header; it is consumed by the GPU's
display-list processor rather than written directly to `+0x4000`.

### 4.5 Work-buffer execution and ping-pong

- `0x8C27A98A(ptr, workIndex)` is the only observed execution kick:
  write `ptr` to `+0x2070`, `ptr & 0xE0000000` to `+0x4020`, then
  `0x107 | (workIndex << 3)` to `+0x2000`.
- `0x8C27A9EC` toggles the software ping-pong word at `0x8C6AE598`
  (`^= 1`); `0x8C27A9D6` clears the first word of each 16-byte
  work-item record reachable from the pointer at `0x8C6AE580+8`.
- Per-slot descriptors are 0x1C-byte records at `0x8C6ADF10` (two
  slots, selected by the toggled index). `0x8C27AD6C`, `0x8C27B1E6`,
  `0x8C27B400`, and `0x8C27B5BC` choose the active slot, adjust the
  remaining-space fields, build a list, and emit the
  `0x14004000`/`0x14008000` preamble word followed by two words.
- `0x8C26D41C` allocates a `0x3080`-byte, 32-byte-aligned template block
  through `0x8C29FB34`, calls `0x8C29FB80` and `0x8C29FB8C` on it, and
  passes the returned values to `0x8C27A7BE` to fill it; `0x8C27A7BE`
  itself does not allocate. `0x8C26D41C` also initializes the allocator
  state used by `0x8C26DC94`.
- Completion is interrupt/callback based (`0x8C26CE40` dispatches status
  groups to three callbacks in driver state). The RGB565 blit path raises
  status bit `0x001`/`S3`; create/clear does not raise `S3`.

## 5. Surface descriptors, formats, rendering paths and memory `[STATIC][SDK]`

### 5.1 Descriptor model and validation

The in-image driver uses a view/draw descriptor and a deeper bitmap
object `[STATIC]`:

| Offset in draw/view descriptor | Meaning / observed use |
|---:|---|
| `+0x20`, `+0x24` | view origin/offset `(x, y)`; added to coordinates in high-level draw paths |
| `+0x2C` | pixel-format enum (low 6 bits; flags in upper bits) |
| `+0x30` | bits per pixel: `32`/`0x20`, `16`/`0x10`, `8`, `4`, `2`, `1` observed (`0x8C271724` handles all) |
| `+0x34`, `+0x38` | width, height in pixels |
| `+0x3C` | stride in bytes; must be 32-byte aligned and within signed range per edge validator |
| `+0x40` | flags / format extension field copied into sub-views |
| `+0x44`, `+0x48` | two parallel pixel-data address fields; both are set to the same allocated base and advanced by the same byte offset when a sub-rectangle view is created (`0x8C271724`) |
| `+0x4C`, `+0x50` | additional copied fields |
| `+0x54` | source handle/back-reference |
| `+0x58` | pointer to the owning bitmap/buffer object |

The owning buffer object at `+0x58` contains an embedded GPU surface
descriptor at object offset `+0x28`. Its fields are those used by
`0x8C26E2C0`, `0x8C26E352`, `0x8C26E3AA` and `0x8C26ED50/ED74`:

| GPU descriptor offset | Meaning |
|---:|---|
| `+0x04` | pixel-format enum + flags; `0x8C26ED74` rejects values `0xC`, `0xD`, `0xE` for normal surfaces |
| `+0x08` | bits per pixel (`8`, `0x10`, `0x20`; 1/2/4-bit packed masks also handled by `0x8C271724`) |
| `+0x0C` | width in pixels |
| `+0x10` | height in pixels |
| `+0x14` | stride in bytes; validator requires 32-byte alignment and signed range `(-0x2001, 0x2001)` |
| `+0x18` | flags copied from view `+0x40` |
| `+0x1C` | address A (sent to GPU packets as the surface/base address) |
| `+0x20` | address B; validator requires 32-byte alignment (`& 0x1F == 0`) and CPU/software row code reads `*(object+0x48)` (which is descriptor `+0x20`) as the row base |

The two address fields are the same words viewed from two offsets:
view `+0x44`/`+0x48` are the embedded GPU descriptor's `+0x1C`/`+0x20`
(object+0x28). In the only observed allocation path
(`0x8C2710EA` → `0x8C27248A`) the backing store is obtained from
`0x8C29FB34` (the `0x8C17207A` pool allocator in P3
`0xD1000000..0xD10A0000`); the allocator's 20-byte record stores the
same base address at `+0`, `+8`, `+0xC` and `+0x10`. `0x8C27248A`
copies the `+0` and `+8` getters into descriptor `+0x1C` and `+0x20`,
so both fields are equal at creation. The optional bottom-up adjustment
`0x8C26C334` adds `stride * (height-1)` to both fields and negates the
stride; sub-view creation (`0x8C271724`) copies both and adds the same
byte offset to each. Both fields carry one address used for GPU packets
(`+0x1C`) and CPU/software row access (`+0x20`, via the owner object). The
P3 pool is identity-mapped by the TLB with `PTE.C=0` (uncached), and the
observed GPU target is the P3 pool with both fields using the same numeric
address for CPU and GPU access.

### 5.1.1 Hardware-observed surface lifecycle `[HW]`

A runtime 32x32 RGB565 surface creation through the firmware image API
(`format=3`, `width=32`, `height=32`, `quality=1`) on XD-G4800 confirmed
the descriptor and ownership model above:

- Create returned handle `0x10000001` and allocated a `0x800`-byte backing
  at `0xD104A380` (span `0x800`). Descriptor fields read format `3`,
  16 bpp, `32x32`, stride `0xFFFFFFC0`, addresses `+0x1C`/`+0x20` both
  `0xD104AB40` (`base + 0x7C0`), flag `1`, quality `1`, and owner self at
  descriptor `+0x30`. The object reference count was `0x10000002` while
  the surface was retained in the context active list, with the object
  tree root and active-list head/tail all pointing at the object.
- Writing a deterministic 1024-pixel RGB565 pattern through the
  descriptor row base (`+0x20`) and stride (`-64`) and reading it back
  verified every pixel (CRC-32 `0x9204BDE8`), including after a bounded
  delay, confirming the uncached P3 backing view.
- The firmware create call ran the internal GPU clear path (consuming 20
  software FIFO credit words, `0x1B7 -> 0x1A3`) and left context
  `+0xBCC = 1`; no reboot or direct MMIO was involved.
- The active-list reference must be released before public destroy for
  immediate reclamation: after releasing it and destroying the handle,
  the object-tree root and active list returned to zero, pool free and
  allocated list heads returned to `0xADD203F0`/`0xADD20C40`, pool `USED`
  returned to `0` (`MAX` retained `0x800` as peak), and object-allocator
  current bytes returned to `0xF040` with peak `0xF0A4` and generation `1`
  (100 accounting bytes for the 96-byte object). Context `+0xBCC` remained
  `1` because destroy does not reset the last-clear path state.
- Two-surface RGB565 blit on hardware `[HW]`: after bounded clearing of
  `MSTPCR2` bit31 (`0xD7DFF78C` -> `0x57DFF78C`) and live verification
  (`FE604010=0x10052821`, `FE604014=0x0000074F`, `FE604018=0`,
  `FE604024=0x47`), two 32x32 RGB565 surfaces were created
  (handles `0x10000001`/`0x10000002`, backing bases
  `0xD104A380`/`0xD1049B80`) and filled through their descriptor row
  bases. Source pattern CRC-32 was `0x8AD44D6F`; destination fill CRC was
  `0x3293EFA5`. One opaque unscaled full-surface blit through the
  internal draw path wrote the source pattern exactly to the destination
  (CRC `0x8AD44D6F`, 0 mismatches), left the source unchanged, set
  `+0xBCC = 1`, consumed packet credit (`0x18F` -> `0x169`), and raised a
  fresh `S3` bit only after the copy plus zero-word fence. After release
  and destroy of both surfaces, the object tree and active list were
  empty, pool `USED=0` (`MAX=0x1000`), object-allocator current was
  `0xF040` with peak `0xF108` and generation `2`, and context `+0xBCC`
  remained `1`. Bounded restore of `MSTPCR2` bit31 (`0x57DFF78C` ->
  `0xD7DFF78C`) returned live reads to zero; post-restore refresh and
  state comparisons matched.
- Large-surface allocation limit `[HW]`: a 240x160 RGB565 create
  (`format=3`, `quality=1`) succeeded and allocated a `0x12C00`-byte
  backing store at `0xD1037F80`. A following 480x320 RGB565 create
  (307200-byte backing store) returned handle `0` without consuming
  packet credit (`0x1A3` unchanged); the 32-byte-aligned pool allocator
  rejected the request. A 240x160 + 320x240 pair (`0x12C00` +
  `0x25800` bytes) is within the observed working range, so the
  240x160 -> 480x320 target surface cannot be allocated in this runtime
  configuration through the standard create API. Direct allocator observations
  with no user surfaces live succeeded up to `0x40000` and returned
  `0xFFFFFF06` at `0x4B000`, placing the largest idle free block at
  `0xD1000000..0xD104AB80` (`0x4AB80` bytes); details are in
  `03-memory-mmu.md`.

- Two-surface 240x160 + 320x240 RGB565 hardware measurement `[HW]`:
  the 240x160 create returned handle `0x10000001` with `0x12C00`
  backing at `0xD1037F80`; the 320x240 create returned handle
  `0x10000002` with `0x25800` backing at `0xD1012780`. Pool `USED` was
  `0x38400` (`MAX=0x38400`) while both surfaces were live. Both
  surfaces were released from the active list and destroyed; final pool
  `USED=0`, `MAX=0x38400`, object-allocator current `0xF040`, peak
  `0xF108`, and restore of `MSTPCR2` bit31 returned `D7DFF78C` with
  post-restore `FLAGS=0000 DIFF=00`.

- Verified RGB565 blit throughput `[HW]`: selector 65 opaque unscaled
  blits copy pixel-exactly (mismatch 0, expected CRCs) at 32x32
  (`CRC=0x8AD44D6F`), 96x96 (`CRC=0x1F1F629D`) and 160x120
  (`CRC=0xFBC4BD8F`). Each blit consumed `0x26` software FIFO credit
  words (`0x169 -> 0x143 -> 0x11D -> 0xF7` across the three sizes),
  set `+0xBCC=1`, and raised a fresh `S3` after the zero-word fence.
  A fourth-phase repeat set of 160x120 blits (`SUS1`..`SUS4`) preserved
  the same CRC and zero mismatches.

| Operation | Pixels | Submission (`SUB`) | Completion wait (`WT`) | Total | Throughput |
|---|---:|---:|---:|---:|---:|
| GPU 32x32 blit | 1024 | 7 ticks | 3 ticks | 10 ticks / 305 us | 3276.8 fps |
| GPU 96x96 blit | 9216 | 5 ticks | 21 ticks | 26 ticks / 793 us | 1260.3 fps |
| GPU 160x120 blit | 19200 | 5 ticks | 45 ticks | 50 ticks / 1526 us | 655.4 fps |
| GPU 160x120 sustained (4x avg) | 19200 | ~5 ticks | ~44.75 ticks | 49.75 ticks / 1518 us | 658.7 fps |
| GPU 160x120 sustained (200 blits, 50 bursts) | 19200 | ~4.2 ticks | ~41.7 ticks | 45.98 ticks / 1403 us | 712.6 fps |
| CPU 240x160 copy (64x) | 38400 | — | — | 8788 us/frame | 113.8 fps |
| CPU 320x240 fill (16x) | 76800 | — | — | 3307 us/frame | 302.4 fps |
| CPU 240x160->320x240 nearest scale (8x) | 76800 | — | — | 56019 us/frame | 17.9 fps |
| CPU 240x160->480x320 2x nearest (16x) | 153600 | — | — | 23855 us/frame | 41.9 fps |
| CPU 64x64 rotate (64x) | 4096 | — | — | 1788 us/frame | 559.2 fps |

  Timer is TMU5 at nominal 32768 Hz (30.52 us/tick). Per-pixel
  throughput at 160x120 is about 12.6 Mpix/s (~2.9x the measured
  240x160 CPU copy rate of 4.37 Mpix/s); 32x32 is dominated by
  submission overhead (`SUB=7` ticks, total 305 us). The 200-blit
  sustained run reached 13.7 Mpix/s with credit reset to `0x104` only
  after each confirmed `S3` completion/clear. A full-screen
  `sys_refresh(-48,0,528,320)` took 1020 ticks (31.1 ms) and returned
  `1`. Submission time and wait time are accounted separately; CPU is
  idle during the wait loop except for event polling.

- Solid-fill and alpha-fill observation `[HW]`: a direct call to
  `0x8C273CF6` using a 9-word colour pseudo-descriptor passed both
  descriptor validators (`D=1`, `S=1`) and completed on the GPU path
  (`S3` fresh, `COST=0x26`, `BCC=1`, `S1=0x40`) for `0xFFFF0000`
  opaque red. The 320x240 destination was not a uniform fill
  (`MISM=0x12BB5`, `CRC=0xD1CA8F00`, samples `0xA629` and `0xD07B`).
  That pseudo-descriptor test recorded no alpha-fill result and did
  not establish a solid-fill or alpha-blend pixel result through this
  path. The direct fill path `0x8C2747BC` is separately verified in
  5.1.2. Entry `66`/`0x270FAA` is the image-draw path; its normal image
  mode is hardware-verified in 5.1.2.

- Selector 79 colour-matrix observation `[HW][STATIC]`: the 20-float
  block is a 4x4 RGBA colour matrix followed by four RGBA offsets, not
  geometric scale/rotation coefficients. The CPU fallback applies the
  first 16 values (scaled by 256) as a 4x4 matrix and the last four
  (scaled by 65280) as per-channel offsets in `0x8C277818`/`0x8C277944`.
  Hardware calls with two normalized candidate blocks returned
  validation result `0`, fresh `S3`, `BCC=1`, and `COST=0xAE` packet
  words each (`0x18F -> 0xE1 -> 0x33`); their output did not match
  nearest-neighbour scale or rotation expectations
  (`SCALE MIS=0x95FE`, `ROT MIS=0x95FF`). No pixel-exact colour-matrix
  output has been measured. Detail is in section 5.6.

- App-RAM/LCD framebuffer GPU observation `[HW]`: 64x64 RGB565 descriptors
  over add-in BSS (`0x74000060`, stride `-128`) and the LCD framebuffer
  (`0xACA00000`, row0 `base+63*1056`, stride `-1056`) both validated
  (`1`). One direct 64x64 transfer from the app descriptor to the LCD
  descriptor completed with fresh `S3`, `COST=0x26`, `BCC=1`, but
  readback mismatched all 4096 pixels (`MIS=0x1000`, `PX=0x0000`).
  The measured readback did not match the expected pattern for either
  the app-RAM source or the LCD framebuffer target; the public path
  remains CPU writes to the framebuffer plus syscall `0x01`.

- Path/paint rendering `[HW]`: path creation (selector `36`), append
  (selector `42`), fill draw (selector `50`, mode `2`) and destroy
  (selector `38`) completed through the firmware API; details are in
  5.1.2. Stroke/fill+stroke modes and selectors `72..78` were not
  exercised on hardware.

### 5.1.2 Hardware-observed fill, geometry, memory and sustained operation `[HW]`

- Direct solid fill through `0x8C2747BC`: on a 320x240 RGB565
  destination, full-surface `0xFF0000FF` produced uniform `0xF800`
  (`MIS=0`, `CRC=0xB25F6A94`), full-surface `0x00FF00FF` produced
  `0x07E0`, and a 32x32 `0x0000FFFF` rectangle at `(16,16)` over the
  green surface left all other pixels `0x07E0` (`MIS=0`,
  `CRC=0x00B63CE7`). Each fill completed through the GPU path (fresh
  `S3`, `+0xBCC=1`, `S1=0x40`) and consumed `0x1A` software FIFO credit
  words.
- Direct fill colour/alpha observation `[HW]`: with integer parameter
  `0x1104=0x2001`, a 64x64 fill using `0xFF000080` over green produced
  uniform `0xF800` across the rectangle (`MIS=0`,
  `CRC=0xAC065D22`) while pixels outside remained `0x07E0`. The direct
  fill path wrote the RGB components opaquely and did not blend the
  `0x80` alpha byte into the destination in this test.
- Path fill observation `[HW]`: S_16 absolute triangle paths built with
  command bytes `02 04 04 00` appended through selector `42` had exact
  segment/coordinate counts (`4` commands and `6` coordinates per
  triangle), no append error, and fill mode `2` through selector `50`
  completed with fresh `S3` and `ERR=0` for 4-64-triangle paths and for
  12/24/200-triangle scenes. At 320x240, a 12-triangle cube took
  `SUB=0x9A`, `WT=0xC`, total `0x13CA` ticks (`5.07 ms`); the
  24-triangle overlap took total `0x1463` ticks (`5.22 ms`); and the
  200-triangle perspective floor took total `0x3EB4` ticks (`16.05 ms`),
  each with credit cost `0x28`. A strict 4-triangle 240x160 check
  reported `MIS=0x3AC` (940) of `0x92E4` checked pixels; edge
  anti-aliasing or boundary convention was not separated from the
  interior/sentinel comparison. Repeating 64 identical triangles as 64
  separate selector-50 draws with per-draw matrix changes completed all
  64 at average `SUB=0xA`, `WT=5`, total `0xF` ticks (`64*15` ticks,
  `29.3 ms` total), while the same 64 triangles in one compound path
  took `SUB=0x3D23`, `WT=0x18` (total about `478 ms`, `ERR=0`,
  `COST=0x4C`). Larger batched paths (`N=100` at 320x240 and
  `N=500/1000/3000` at all tested sizes) and the 200-triangle pattern
  paint returned context error `0x1002` (written by selector `50` when
  its fill builder returns `0`; the same code is used for path buffer
  growth failure). `N=1000/3000` appended correct counts but selector
  `50` returned in `3.1/9.0 ms` with `COST=1`; `N=100/500` returned
  after `0.47-0.71 s`. A 20-frame 500-triangle run averaged `0x638D`
  ticks (`777.7 ms`) per frame with wait `<=1` tick, showing that
  selector `50` performs internal synchronization before returning.
  Pattern paint type `0x1B03` bound to a 240x160 source ran with the
  bound surface reference count unchanged (`0x10000002` before and
  after) but latched `0x1002` for the 200-triangle path; a small
  2-triangle pattern fill is pixel-exact under the identity matrix
  (section 5.6.1).
  CPU fixed-point reference rasterization of the tiled scenes took
  `51.6 ms` (`N=100`, 320x240), `61.9 ms` (`N=500`, 320x240) and
  `34.5 ms` (`N=500`, 240x160). On the 320x240 target, selector-66
  identity and 2x nearest image draw each matched the populated
  240x160 source (`MIS=0`, `RC=2`, `ERR=0`; `0xAF` and `0x10A` ticks);
  matrix load/readback matched identity; a projective 3x3 matrix with
  nonzero third row returned `RC=2`, `ERR=0` in `0xAE` ticks without
  pixel comparison.
- Context matrix and paint state verified on hardware: after selecting
  matrix mode `0x1401`, identity plus scale(2,2) returned
  `[0x40000000,0,0, 0,0x40000000,0, 0,0,0x3F800000]`; a rotate input of
  `0x3FC90FDB` returned `[0x3F7FE75F,0x3CE08F69,0,
  0xBCE08F69,0x3F7FE75F,0, 0,0,0x3F800000]`, matching a 1.5708-degree
  rotation (selector 28 consumes degrees, section 5.3.2). Paint
  creation returned handle `0x20000002`; set/get colour round-tripped
  `0x11223380`; pattern attachment incremented the surface reference
  count `0x10000002 -> 0x10000003`; active fill slot `+0xB84` held the
  paint object and selector 54 returned `0x20000002`; detach, clear and
  destroy restored `+0xB84=0` and the surface reference count to
  `0x10000002`. Detailed state-transition facts are in section 5.3.2.
- Image draw and geometric scaling observation `[HW]`: selector `66`
  (`0x8C2767A4` -> `0x8C271A5C`) is an OpenVG-style image draw. Its one
  handle is the source image surface; the destination is the context's
  embedded current-target descriptor at `ctx+0xB88`, not the passed
  surface handle and not the LCD framebuffer. The initialized target
  descriptor read format `3` (RGB565), bpp `0x10`, width `0x1C0` (448),
  height `0xE0` (224), stride `-0x380` (`-896`), flags `1`, and
  addresses A/B `0xD107D800`. With `-896` stride and 224 rows, that row
  base corresponds to the pool backing span
  `0xD104CB80..0xD107DB80` (`0x31000` bytes). Context `+0xBC4` pointed to
  a 4-word rectangle `(0, 0, 448, 224)`.
  With default normal image mode (`ctx+8=0x1F00`), identity image matrix
  (`0x1401`), and a 240x160 pattern source, selector 66 produced exact
  source pixels over 240x160 on that target (`MIS=0`, samples
  `P00=0xA5C3`, `P10=0x38D3`, `PL=0xA3C4`; 25 ticks, error word 0,
  credit `0x4A -> 0x13`). With the same source and image matrix
  scale(2,2), selector 66 produced pixel-exact nearest-neighbour 2x
  output over the target's full 448x224 clipped viewport against
  `pat_pixel(x>>1, y>>1)` (`MIS=0` in `0x1C0 x 0xE0` = 0x18800 tested
  pixels; samples `P00=0xA5C3`, `P10=0xE3C4`, `PL=0xBF64`; 26 ticks,
  error word 0). The LCD framebuffer CRC over 480x320 was unchanged
  before and after both draws (`0x68902AF9`), and an independently
  created 320x240 destination surface stayed untouched (`0` changed
  pixels). The default context target is therefore the 448x224 P3
  surface. Its descriptor can be repointed to another P3 rectangle (next
  bullet), and direct LCDC presentation from a P3 buffer with a 480-pixel
  stride was hardware-verified; a full 480x320 contiguous P3 buffer
  still exceeds the idle free block by `0x480` bytes.
- Context target redirection and direct LCDC presentation `[HW]`:
  `0x8C26BD6C(ctx, view)` copies a 32-word view into `ctx+0xB88`:
  view `+0x04` format to `+0x04`, `+0x08` width to `+0x0C`, `+0x0C`
  height to `+0x10`, `+0x10` flag to `+0x18`, `+0x18` bpp to `+0x08`,
  `+0x1C`/`+0x20` address bases to `+0x1C`/`+0x20`, and `+0x28` stride
  to `+0x14`. A flag value of `1` runs `0x8C26C334`, adding
  `(height-1)*stride` to both address fields and negating stride; view
  `+0x64`/`+0x68` are copied to `ctx+0xA58`/`ctx+0xA5C`, and a zero
  `+0x68` skips the temporary-view/clear path. Return bit0 reports a
  width/height change and bit1 a format change.
  A crafted view (format 3, 16 bpp, 480x32, positive stride 960, base
  `0xD1000000`, flag 1) produced target fields F=3, BPP=0x10, W=0x1E0,
  H=0x20, ST=-0x3C0, A=`0xD1007440`, FL=1; setting `ctx+0xBB4/+0xBB8`
  to 480/32 and drawing the 240x160 source with selector 66 scale(2,2)
  matched `pat_pixel(x>>1, y>>1)` over all `0x3C00` pixels (`MIS=0`,
  P00=0xA5C3, P10=0xE3C4, PL=0x2364) using the normalized layout
  `p16[(31-y)*480+x]`. Restoring the saved 13 descriptor words and
  `ctx+0xA58/+0xA5C` restored the default 448x224 target.
  Direct LCDC config through `0x8C03D260(0,0,&cfg,0)` with address
  `0xD1000000`, stride 480 pixels, w=480, h=32, format `0x0302` and
  callback `0x8C03FC60` returned 0, completed one-shot
  (`0x8C604DEC=1`), and programmed `MLDMLSR=0x3C0` (960 bytes),
  confirming the custom 480-pixel stride. A following 528x320 config to
  the LCD framebuffer (`0x0CA00000`) returned 0 and restored
  `MLS=0x420`, `HC=0x00420047`, `VL=0x01400158` within `0x20E` ticks
  (about 16.0 ms; the 480x32 update took `0x60` ticks, about 2.9 ms).
- Strip target and partial LCDC presentation `[HW]`: a raw positive-stride
  target view (view flag `0`, stride `+960`, base `0xD1000000`; stored
  target ST=`0x3C0`, A=`0xD1000000`, FL=`0`) accepted selector-66 draw
  and matched a 240x160 source scaled 2x over the full 480x80 strip
  (`MIS=0` over `0x9600` pixels). On that target, selector 25
  `translate(0,-80)` followed by selector 26 `scale(2,2)` produced
  `pat_pixel(x>>1,(y+80)>>1)` over all 480x80 pixels (`MIS=0`),
  confirming the per-strip mapping. Four 480x80 strips were then
  rendered through one reused P3 buffer at `0xD1000000`, each presented
  with direct LCDC config: stride 480, `x=24`, `y={0,80,160,240}`,
  `w=480`, `h=80`, and a shifted source base
  `0xD1000000 - y*960 - 48` so `0x8C03D260` added
  `(stride*y+x)*2` back to `MLDSA1R=0xD1000000`. The panel visibly
  retained all four one-shot updates and showed the eight source colour
  bands stacked top-to-bottom in the 480-wide window centered at
  physical columns 24..503. A normalized negative-stride target with
  negative Y scale mismatched pixel matching (`MIS=0x4F66`), so the
  verified strip path uses raw positive-stride targets. One-shot completion waits for the 480x80 updates were
  `0x286/0x106/0xBD/0xDA` ticks (~19.7/8.0/5.8/6.6 ms at 30.52
  us/tick); selector-66 submission was mostly 13-17 ticks with one
  `0xBCA`-tick outlier, and CPU buffer checks immediately after
  selector-66 observed not-yet-written rows (the GPU write is
  asynchronous relative to later CPU reads), so a completion fence is
  required before reusing or scanning a strip buffer.
- External image-draw target check `[HW]`: using the same crafted target
  view, a 64x64 selector-66 destination was pointed at the LCD
  framebuffer tile aliases (physical `0x0CA423A0`, P1 `0x8CA423A0`, P2
  `0xACA423A0`) and the add-in BSS tile aliases (physical `0x0C9D2060`,
  P1 `0x8C9D2060`, P2 `0xAC9D2060`, virtual `0x74002060`). After drawing
  the 240x160 identity source, all `0x1000` pixels in each destination
  region remained the `0x1234` sentinel (`CH=0`, `MF=MU=0x1000`, no
  error). Selector-66 image draw therefore stays within the P3 target;
  the tested external aliases remain unchanged, and the verified writable
  target is P3 pool memory.
- Descriptor stride observation `[HW]`: a 240x160 RGB565 descriptor
  whose row base pointed at the last source row and whose stride was
  `+480` (the created surface's own descriptor has stride `-480`)
  passed validation and transferred through `0x8C273CF6` with zero
  mismatches against the vertically reversed source pattern (fresh
  `S3`, `+0xBCC=1`, `COST=0x26`). Created negative-stride surfaces and
  the hand-built positive-stride descriptor both work on the GPU path.
- Unscaled direct draw geometry `[HW]`: a 240x160 RGB565 source drawn
  into a 320x240 destination rectangle via `0x8C273CF6` filled the
  entire rectangle. The top-left 240x160 region matched the source
  pixel-for-pixel (samples `(0,0)=0xA5C3`, `(1,1)=0x96E4`,
  `(10,10)=0x38D3`), and `(319,239)=0xA3C4` equaled source `(239,159)`;
  only 1 destination pixel equaled the pre-fill value `0x1234`.
  Nearest-neighbour scaling matched only 7 of 76800 pixels
  (`MISSCALE=0x12BF9`), while copy-plus-background expectation missed
  38400 pixels (`MISCOPY=0x9600`). The unscaled direct draw path uses
  source-coordinate clamping/edge extension instead of nearest-neighbour
  geometric scaling; the region beyond the source dimensions repeated the
  edge values.
- Physical-address coherence observations `[HW]`: hand-built RGB565
  descriptors with masked physical addresses passed the source/
  destination validators and completed the GPU path (fresh `S3`,
  `+0xBCC=1`, `COST=0x26`), but CPU/GPU readback did not match.
  - GPU write of a 240x160 pattern to LCD physical `0x0CA00000`
    (stride 1056) followed by CPU read at P2 `0xACA00000` after `ocbi`
    mismatched `0x95FF` of `0x9600` pixels, with first pixel `0x0000`.
    CPU write of `pattern^0x5A5A` to P2 after `ocbp`, followed by GPU
    read from physical `0x0CA00000`, mismatched all `0x9600` pixels.
  - Add-in DATA base/backing read `0x74000000`/`0x8C9D0000`, mapping
    `0x74002060 -> 0x0C9D2060` and `0x74000060 -> 0x0C9D0060`. GPU read
    from the source physical descriptor mismatched `0xFFF` of `0x1000`
    pixels both without and after `ocbp`; GPU write to the destination
    physical descriptor left all `0x1000` CPU pixels mismatched before
    and after `ocbi`.
- CPU scaling and presentation `[HW]`: a 32-bit-store 2x
  nearest-neighbour scaler copying 240x160 RGB565 into a 480x320
  centred region (x offset 24) of the 528x320 framebuffer produced
  pixel-exact output (`MIS=0`) over 16 repetitions in 12507 ticks
  (`381683 us` total, about `23855 us/frame`, `41.9 fps`). One
  full-screen `sys_refresh(-48,0,528,320)` returned `1` and took 1020
  ticks (`31128 us`).
- Other accelerator comparisons `[HW]`: VEU copies a 240x160 RGB565
  P3 surface in 31 ticks, scales 2x to 480x320 into ordinary SDRAM in
  164 ticks (59 ticks for 4/3 320x240), and filters with LPF/deblock/
  median; BEU copies 240x160 in 34 ticks, blends fixed alpha in 6 ticks
  at 64x64, and composites three layers in 4 ticks. With 2D-DMAC,
  240x160 1:1 BEU and DMAC transfers overlapped to 63 ticks total
  (standalone 34 and 39 ticks), while 2x VEU and DMAC scaling
  serialized (321 ticks total versus 164/164 standalone) because of
  shared SDRAM bandwidth. Continuous-mode LCDC with side A/B register
  flipping uses identical 528x320/stride-1056 geometry on both sides and
  scans each buffer from its base (only `MLDSA1R` may differ; the centered
  2D-DMAC destination is base `+0x30`); earlier mismatched-stride runs
  completed flips but rolled visibly on the panel. The corrected path
  gives stable, non-rolling atomic frame-end buffer switches.
  2D-DMAC 1:1 copies take `0x191` ticks for 600 8x8 rectangles and
  `0x97` ticks for 128 16x16 rectangles; Cmod2A 1bpp expansion takes
  `0x24B` ticks for 600 8x8 tiles (CPU LUT `0x70`) and `0x1C9` ticks
  for 128 16x16 transparent sprites (CPU `0x117`), pixel-exact. See
  `08-graphics.md` for display timing, VEU/BEU registers and the
  BLT/Cmod2A hardware observations.
- Sustained blit and credit flow `[HW]`: 50 bursts of four 160x120
  selector-65 blits (200 blits total) completed with zero mismatches.
  Software FIFO credit was set to `0x104` initially and after each
  confirmed `S3` completion and clear; total time was 9196 ticks
  (`280.6 ms`), about `1403 us` per blit (`712.6 fps`,
  `FPSX100=0x11661`), with average submission 4 ticks and average wait
  41 ticks per blit.
- Teardown cleanup `[HW]`: active-list references are released before
  destroy, object tree/active list return to empty, pool `USED=0`
  (`MAX=0x38400`), object allocator current is `0xF040` with peak
  `0xF1D0`, and `MSTPCR2` restores `0x57DFF78C -> 0xD7DFF78C`. Live GPU
  reads return zero, post-restore state delta is 0, and identity
  predicates hold (SR transient `0x40000101 -> 0x40000100`; MMUCR raw
  value changes with AT set).

### 5.1.3 Fixed-size blit workloads, affine draw and 8bpp source formats `[HW]`

- Selector-65 RGB565 blits on 240x160 source and 320x240 target:
  one 8x8 blit reported submission `0x0B` ticks and wait 0. 600 serial
  8x8 blits took `0xCB6` ticks; batching four per `S3` clear/flush/wait
  group took `0xA8C` ticks (about 17% less), both `MIS=0`. 128 16x16
  blits took `0x2B4` serial and `0x23C` batched by four, both `MIS=0`.
  CPU RGB565 opaque copy baselines over the same 128 sprites took
  `0xD9` ticks; a CPU transparent-key baseline took `0x215` ticks.
  Selector-65 copies are opaque in these runs (no source keying).
- Complete 128-sprite selector-65 grid with event clear/flush/wait and
  credit reset per batch: batch sizes `1/2/4/6` took
  `0x2A1/0x25E/0x23D/0x232` ticks, all `MIS=0` (single-draw credit cost
  `0x26`; batch `8` would cost `0x130` and was not run against the
  `0x104` window).
- 2D-DMAC copies the same rectangle sizes faster than GPU selector-65
  blits (`0x191` ticks for 600 8x8 copies and `0x97` ticks for 128
  16x16 copies, both pixel-exact), because each tiny GPU draw has
  higher submission/completion overhead. See `08-graphics.md` for the
  2D-DMAC and Cmod2A register/result details.
- Affine image draw through selector 66 (image-matrix mode `0x1401`,
  target 320x240, `ctx+8=0x1F00`): rotating a 240x160 source by 90
  degrees without translation produced no rendered pixels (`N=0`).
  Applying selector 25 `translate(+160.0,0)` before selector 28
  `rotate(90.0 degrees)` rendered the rotated source over bounding box
  `(0,16)..(159,239)` in `0x2F5` ticks with every non-background pixel
  matching `dst(x,y)=src(239-y,159-x)`. The reverse order (rotate then
  translate) produced `N=0`. Context stored target dimensions
  `+0xBB4=0x140` and `+0xBB8=0xF0`; the matrix helper `ctx+0xBC4`
  remained a pointer. In this sequence, translation had to be applied
  before rotation to bring the rotated geometry into the positive
  target quadrant.
- Selector-66 scale(2,2) over a 240x160 target/source produced exact
  nearest-neighbour pixels `dst(x,y)=src(x>>1,y>>1)` (`MIS=0`) in
  `0x93` ticks (submission `0x19`, wait `0x78` ticks), versus a
  `0x167`-tick CPU scale-2 baseline from 128x128 to 240x160. Applying
  selector 25 translate(120,80) then selector 28 rotate(30 degrees)
  rendered `0x1CEF` non-background pixels in `0x2FDF` ticks; that
  arbitrary-angle case was not pixel-compared.
- 8bpp source formats with selector 65 and RGB565 destination (sampled
  at x = `0,1,2,3,7,8,15,16,31,32,63,128`):
  - Format 6: fixed grayscale reduction `R=x>>3`, `G=x>>2`, `B=x>>3`
    (`0000,0000,0000,0000,0020,0841,0861,1082,18E3,2104,39E7,8410`).
  - Format 10: fixed grayscale conversion
    (`0000,0861,10A2,18E3,2965,3186,4228,4228,630C,630C,8C51,BDF7`),
    closely following sRGB encoding of linear `x/255` before 5/6/5
    quantization.
  - Format 11: `0xFFFF` for all sampled values.
  - Formats 6/10/11 use fixed conversions in the observed selector-65
    path; `A0FF2000` table packets serve the gradient/LUT fill and
    mask-expansion builders.

### 5.2 Format normalization and pixel operations

- `0x8C26E116(format&0x3F)` maps the low 6-bit pixel format to an
  internal shader/normal form:

  | Low 6-bit format | Normal form |
  |---:|---:|
  | `0`, `3` | `0x10` |
  | `1`, `4`, `5` | `0x11` |
  | `2` | `0x12` |
  | `6` | `0x50` |
  | `7` | `0x20` |
  | `8` | `0x21` |
  | `9` | `0x22` |
  | `10`, `12` | `0x60` |
  | others (`11`, `13`, `14`, ...) | `1` (default/unsupported path) |

- `0x8C26E2C0` preserves format bits above bit 5 and normalizes the low
  six-bit value: low values `0`, `2`, `7`, `8`, `9` are sent as `1`;
  other low values are sent unchanged. It also returns `0x18` when the
  descriptor's bpp field at `+8` is `0x10`, otherwise `0x10`.
- `0x8C26E3AA` returns a base surface word chosen from the bpp field at
  descriptor `+8`: for selector 0, `0x20` bpp -> `0x1000`, `0x10` bpp ->
  `0x1800`, otherwise `0x1C00`; for selector 1, the corresponding returned
  bases are `0x10`, `0x18`, `0x1C`. Selector 1 also adds `0x100` to the
  draw/coordinate/transform packet opcodes. `0x8C26E17C` returns
  `0x10`/`0x20` (depending on a flag) ORed with `1`/`2` (depending on
  another flag).
- `0x8C26E192` performs optional channel remapping/grayscale/alpha
  normalization using byte lookup tables and format flags
  (`0x40`, `0x10`, `0x20`, `0x02`); cached per-format conversion results
  are stored through a small state cache.
- `0x8C271724` computes pixel byte offsets for a view from `x`,`y` and
  the view origin: `bpp==32` -> `x<<2`; `bpp==16` -> `x<<1`; `bpp==8`
  -> `x`; `bpp==4` -> `(x + (origin_x & 1)) >> 1`; otherwise `(x +
  (origin_x & 7)) >> 3`, then adds `y * stride`; the resulting offset is
  added to both `+0x44` and `+0x48`.
- The source/destination bitmap format model is bitmap-oriented (base,
  stride, width, height, pixel format, two addresses); coordinates are
  supplied by descriptors and transform commands, and image filtering is
  implemented as kernel convolution over bitmap surfaces.

### 5.3 Observed rendering paths `[STATIC]`

| Entry / range | Observed call path and behavior | Observed function |
|---|---|---|
| `0x8C26EF3C` | surface pair setup (`E352`/`E2C0`), `E3AA` draw, `EADE` programs, `EA40` mode; called by `0x8C26C12A` and `0x8C273CF6` | simple direct draw/blit/fill helper |
| `0x8C26FED8` | surface setup, `E3AA`, `DE38` shader stage, `EADE`/`EA40`; called by `EA3A`/`EC8C` | simple transformed/masked draw helper |
| `0x8C26FA84` | rectangle/colour/transform setup and per-draw rectangle/state packets (`A0010020`, `A001060C`, `A0000600`, `A000061C`, `A0000054`, `D8000000`, packed min/max, `0x080080A6`); called by `270CC4` and related paths | fill/rectangle execution callback |
| `0x8C27021C` | `E2C0`/`E3AA` surface+draw packets, color/alpha byte transform, `DA46`, `EADE`/`EA40`; called by `0x8C277D30` | image draw pass (source→scratch) with minimal format/clamp shader tail |
| `0x8C27037C` | `E352`/`E2C0`, `BDD8` kernel/coefficient generator + `EAA8` upload, inline `A0xx2000` kernel data upload, `E21C` (2D kernel) or `E504` (separable kernel), `DA46`/`E8CE`, `EADE`/`EA40`; called by `0x8C277D30` | convolution-filtered image second pass |
| `0x8C270752` | `E352`/`E2C0`, `A0FF2000` 256-word packed 4-channel table upload, shader tail `E8CE/DA46`; called by `0x8C2788BE` | gradient/ramp/LUT fill variant |
| `0x8C2709E2` | `E352`/`E2C0`, `A0FF2000` 256-word 32-bit table upload, `E7EA` bit-depth mask expansion, `E8CE/DA46`; called by `0x8C278CB2` | precomputed LUT/mask fill variant |
| `0x8C270CC4` | lock/buffer allocation (`B578`), alternate list builder `B5BC`, execute `A98A`, `FA84`, ping-pong; recursively splits rectangles; called by `270FAA` and itself | secondary/fallback rectangle fill path |
| `0x8C270FAA` | lock, size estimate `B37C`, list builder `B400`, execute `A98A`, wait/sync, shader builder `F0B2`, `DC94` buffer step; called by `271A5C`/`27933C` | primary image-draw submission path; context target descriptor at `ctx+0xB88` |
| `0x8C271340` | validates bitmap and colour descriptor, clips rectangle, invokes software/accelerated rectangle helper at `0x8C271708` | CPU-side rectangle/colour API wrapper |
| `0x8C271724` | validates view coordinates, creates sub-view, computes byte offset, invokes `0x8C270C48` | sub-bitmap/view creation |
| `0x8C273CF6` | large high-level primitive dispatcher; uses software fast paths `C5E/C82`, `2747BC`, GPU helpers and transform/clip; called from `0x8C26BD6C`/`C3C0` and R-GPVG paths | high-level 2D render dispatcher |
| `0x8C2747BC` | iterates clip/list, calls helper at `0x8C27476E`; called by `273CF6`/`271296`/`27EA3A`/`27EC8C` | scan/clip row processor |
| `0x8C277D30` | orientation modes `0x1D00..0x1D03`, filters pixels through a separable/2D kernel; allocates a 32-bpp scratch descriptor (`0x8C27248A`), calls `0x8C27021C` source→scratch, `0x8C26F012` coordinates, then `0x8C27037C` scratch→destination with kernel upload; CPU row fallback for unsupported formats/sizes | filtered (kernel-convolution) image draw |
| `0x8C278174` | validates source/dest bitmaps (`ED74`), converts a 20-float 4x4 RGBA colour-matrix plus offsets block through `0x8C27BD1E` half-float blocks, invokes `0x8C26FF9C` (auxiliary `0x9F00`/`0x8F00` upload, `E352`/`E2C0`, `E3AA`, `E02C`/`E170`, `E8CE`, `DA46`, `EADE`/`EA40`); CPU row fallback otherwise | colour-matrix image draw (4x4 RGBA plus offsets); geometric/projective transforms use the image matrix path |
| `0x8C2788BE` | validates two surfaces, builds `270752` LUT fill; called from R-GPVG paths | gradient/LUT draw between surfaces |
| `0x8C278CB2` | validates destination formats (`6`, `10`, `0xB..0xE`), mask depth `1/2/4/8`, calls `2709E2`; builds `E7EA` mask pattern | masked/alpha-table fill |
| `0x8C281912` / `0x8C281C64` / `0x8C281FD4` | path draw dispatch targets from table `0x8C29A54C` (`{stroke, fill, fill+stroke}`), selected by `0x8C282320`; primary fill uses whole-path estimator `0x8C27AA64`, builder `0x8C27AAC8`, executor `0x8C27A98A`, callback `0x8C28B7A6`, state builder `0x8C26F0B2`, wait `0x8C26DC94`, and `0x8C26FA84`; primary stroke/fill+stroke follow the same pattern (`0x8C27AA64`/`0x8C27AAC8` mode 1/3) | path fill / stroke / fill+stroke draw entries (primary and fallback) |
| `0x8C281A56` / `0x8C281DEE` | fallback/chunked submission wrappers called when the primary work-slot check reports status `1`; use bitmap allocation `0x8C27248A`, estimators `0x8C27ACD0` (fill) / `0x8C27B198` (stroke), list builders `0x8C27AD6C` (fill) / `0x8C27B1E6` (stroke), execution kick `0x8C27A98A`, and `0x8C26FA84` synchronization | chunked path/fill list submission with allocated buffers |
| `0x8C2793B4`/`2797D0`/`2796B2` etc. | path-object lookup, per-segment record access and glyph/segment draw helpers; `0x2796B2`/`0x2797D0` call `0x27933C`, which dispatches typed path objects to `0x282320` and image objects to `0x270FAA` | path-object and glyph/segment support |

The high-level dispatcher entries (`0x8C273CF6`, `0x8C270FAA`,
`0x8C281A56`, `0x8C281DEE`) are identified by their observable packet
sequences and descriptor fields. `0x8C281A56`/`0x8C281DEE` are the
chunked retry paths reached from the primary draw handlers
`0x8C281912`/`0x8C281C64` when `0x8C26DC94` reports status bit 0
(`status & 0xFFFEFFFF == 1`), not the normal fill/stroke entry path.

### 5.3.1 Selector API table `[STATIC]`

The public-style graphics API table at `0x8C299ED0` has 99 pointer entries
(indices `0..98`) through `0x8C29A058`, each pointing to a small wrapper in
`0x8C276254..0x8C276B54` (index `98` points to `0x8C276B54`). Each wrapper unpacks an argument block in `r4`
and tail-calls or calls an internal implementation. Verified entries used
by hardware/static observations or relevant to rendering:

| Index | Wrapper | Target | Observed ABI / role |
|---:|---:|---:|---|
| `36` | `0x8C2764B6` | `0x8C28236C` | Create path data: seven arguments `{path_format=0, datatype=0..3, scale_float, bias_float, segment_capacity_hint, coord_capacity_hint, capabilities}`. Rejects nonzero path format (`0x1005`), rejects datatype outside `0..3` (`0x1001`), and creates a path object with datatype at `+0x18`, capabilities (`mask 0xFFF`) at `+0x1C`, scale/bias double at `+0x20`/`+0x24`, two growable buffer headers `{element_size, capacity, count, data_ptr}` at `+0x28` (segments) and `+0x38` (coordinates), and per-datatype conversion callbacks at `+0x48`/`+0x4C`. Coordinate element size at `+0x38` is `4` for datatypes `2`/`3`, `2` for datatype `1`, and `1` for datatype `0`. Returns a path handle. |
| `37` | `0x8C2764D8` | `0x8C2824E2` | Clear path: `{path_handle, capabilities_mask}`; resets segment count `+0x30` and coordinate count `+0x40` to zero and replaces capabilities at `+0x1C` with `mask & 0xFFF`. |
| `38` | `0x8C2764E8` | `0x8C28251C` | Destroy path: one path handle; looks up the object, decrements object field `+0x14` by `0x10000000`, and releases the object and its command/coordinate buffers through `0x2822A4`. |
| `39` | `0x8C2764F6` | `0x8C28255A` | Clear path capability bits: `{path_handle, mask}`; clears `mask` bits at object `+0x1C`. |
| `40` | `0x8C276506` | `0x8C282592` | Get path capabilities: one path handle; returns object `+0x1C` or `0` on bad handle. |
| `41` | `0x8C2765B0` | `0x8C2825BC` | Append path: `{dst_path, src_path}`; requires dst capability bit `2` and src capability bit `1`, verifies/extends dst buffers, copies src segment/coordinate data, and adds src counts to dst `+0x30`/`+0x40`. |
| `42` | `0x8C2765C0` | `0x8C2826CC` | Append path data: `{path_handle, num_segments, segment_ptr, coord_ptr}`; requires capability bit `2`, rejects zero segments/null pointers and unaligned coordinate pointers, validates each command family (`cmd >> 1 < 13`, coordinate counts `{0,2,2,1,1,4,6,2,4,5,5,5,5}` for families `0..12`), grows both buffers to fit, copies segment bytes, and copies/inserts coordinates. For `F_32` datatype (`3`) each 32-bit input word is converted to float and scaled/biased using `+0x20`/`+0x24` before storing as a 32-bit float; other datatypes are copied as raw element-size bytes. |
| `43` | `0x8C2765D4` | `0x8C282836` | Modify path coordinates: `{path_handle, start_segment, num_segments, coord_ptr}`; requires capability bit `4`, validates segment range and coordinate pointer alignment, computes the coordinate offset from `start_segment` through the segment table, and copies or float-converts/scale-biases the new coordinate data into the existing coordinate buffer. |
| `49` | `0x8C276660` | `0x8C282E74` | Path object/matrix query: looks up the object via `0x8C28225C`, requires object flag `+0x1C & 0x800`, reads matrix mode `0x1400`, transforms points through `0x2816C2`/`0x28D6E0` and writes four float outputs (bounds/point results). |
| `50` | `0x8C27667A` | `0x8C282F7E` | Draw path `{path_handle, paint_mode}`; `paint_mode` accepts only `1` (stroke), `2` (fill), `3` (fill+stroke). Looks up the path object through `0x8C28225C(ctx, handle, 1)`, obtains path matrix slot `0x1400` through `0x28D568`, resolves the draw mode through `0x2818AC`, and calls `0x8C282320`, which indexes the draw table `0x8C29A54C`. |
| `51` | `0x8C27668A` | `0x8C272BC0` | Create paint: allocates a paint/state object, links it into the context, and returns its handle; error path calls `0x8C26C328(ctx, 0x1002)`. |
| `52` | `0x8C276690` | `0x8C272C06` | Destroy paint: takes one paint handle, drops its owning reference, and releases it through `0x8C272612`. |
| `53` | `0x8C27669E` | `0x8C272C42` | Set paint: `{paint_handle, paint_mode}`; `paint_mode` is `1` (stroke), `2` (fill) or `3` (both). Releases the previous reference, increments the new paint reference at object `+0x14`, and stores the object pointer at context `+0xB80` (stroke) and/or `+0xB84` (fill). A zero handle with a mode clears/releases the selected slot(s). |
| `54` | `0x8C2766AE` | `0x8C272D3E` | Get paint: takes paint mode `1` (stroke) or `2` (fill), reads the active object pointer at context `+0xB80` or `+0xB84`, and returns its handle (or `0`). |
| `55` | `0x8C2766B4` | `0x8C272D8C` | Set colour: `{paint_handle, rgba_word}`; stores the raw word at paint object `+0x20` and four normalized floats at `+0x24..+0x30` (bytes R, G, B, A from the packed `0xRRGGBBAA` word). |
| `56` | `0x8C2766C4` | `0x8C272E22` | Get colour: takes one paint handle, looks up the paint object, and returns the raw colour word at paint object `+0x20`. |
| `57` | `0x8C2766CA` | `0x8C272E4A` | Paint pattern: `{paint_handle, pattern_handle}`; `pattern_handle` is a surface handle looked up through `0x8C270E6C`. Stores the pattern surface object at paint object `+0xBC`, adjusting references on replacement or clear (null handle). |
| `58` | `0x8C2766DA` | `0x8C2710EA` | Create RGB565 surface: `{format, width, height, quality}`; returns handle `0` or `0x10000000 + generation`. |
| `59` | `0x8C2766E6` | `0x8C271256` | Destroy surface: `{handle}`; wrapper returns `0`. |
| `60` | `0x8C2766F4` | `0x8C271296` | Five arguments; clips a rectangle against a surface and calls `0x8C2747BC(ctx, surface_desc, rect, origin, 0)`. |
| `61` | `0x8C27670E` | `0x8C271340` | Eight arguments `{dst_handle, src_ptr, stride, format, x, y, w, h}`; builds a stack source descriptor with `+0x14=stride`, `+0x18=1` when stride is negative, `+0x1C=(src_ptr & 0x5FFFFFFF)`, `+0x20=src_ptr`, width `w`, height `h`, format and derived bpp, then calls `0x273CF6(ctx, dst_desc, pseudo_src, rect, 0, 0, 0)` inside `0x8C26DB8E`/`0x8C26DC38` ... `0x8C26DB50`. `src_ptr` is a pointer to caller pixel data, not a colour word; see section 5.6. |
| `62` | `0x8C276734` | `0x8C27152C` | Eight arguments with the same pseudo source descriptor shape; clipped variant calling `0x273CF6` inside the same lock/synchronization wrappers. |
| `63` | `0x8C27675A` | `0x8C271724` | Five arguments; computes a sub-view/offset view descriptor using `bpp` and stride. |
| `64` | `0x8C276774` | `0x8C27185C` | One handle; dispatcher path to bitmap view/draw helper. |
| `65` | `0x8C27677A` | `0x8C2718BC` | Opaque unscaled blit: `{dst_handle,dst_x,dst_y,src_handle,src_x,src_y,w,h,reserved}`; calls `0x273CF6` directly without the `0x8C26DB50` wrapper. |
| `66` | `0x8C2767A4` | `0x8C271A5C` | Image draw: one source-image surface handle; looks up the source surface object, obtains the image matrix slot at context `+0x84` (`0x1401`) through `0x28D568`, checks `0x270C94`, and calls `0x270FAA(ctx, src_surface_obj, image_matrix)`. In normal image mode the source image is drawn into the context's embedded target descriptor at `ctx+0xB88`; verified in 5.1.2. |
| `67` | `0x8C2767B2` | `0x8C271ADC` | Seven arguments; validates destination handle, clips, and calls draw helper `0x8C273CF6` or equivalent via context pointers. |
| `68` | `0x8C2767D4` | `0x8C271C36` | Seven arguments; validates a paint/colour handle and destination handle, clips and calls render helper. |
| `69` | `0x8C2767F6` | `0x8C271DD8` | Seven arguments; similar rectangle/colour draw variant. |
| `70` | `0x8C276818` | `0x8C271F46` | Seven arguments; similar masked/colour rectangle draw variant. |
| `71` | `0x8C27683A` | `0x8C27210E` | Six arguments `{x, y, x2, y2, w, h}`; clips and calls context rectangle helper `0x8C272250`. |
| `72` | `0x8C276858` | `0x8C279460` | One argument validated `>= 0`; allocates a `0x18`-byte handle object through `0x275202` and links it into the manager list at `*(ctx+0xBD4)+0x14` via `0x8C279100`; returns the object handle. |
| `73` | `0x8C27685E` | `0x8C2794B8` | One handle; looks up the object in the manager list, subtracts `0x10000000` from field `+8`, and releases it through `0x8C2793F2`. |
| `74` | `0x8C27686C` | `0x8C2794FC` | Six arguments; writes/overwrites one `0x18`-byte segment record in the object's 32-slot bucket pool via `0x8C2791D2`; optional arg2 is resolved through `0x8C28225C`, and the record holds `{object_or_0, flags, x0, y0, x1, y1}`. |
| `75` | `0x8C276914` | `0x8C27957C` | Five arguments; same segment-record writer variant; optional arg2 is resolved through `0x8C270E6C` instead of `0x8C28225C`. |
| `76` | `0x8C27692E` | `0x8C27961C` | Two handles; clears/removes the indexed segment record and decrements the object's record count. |
| `77` | `0x8C27693E` | `0x8C2796B2` | Three meaningful arguments `{object_handle, segment_id, mode_flags}` (wrapper accepts four; the last is unused). Requires `mode_flags & ~3 == 0`, looks up the segment record, applies glyph matrix mode `0x1404` and `0x8C2792D6` mode normalization, calls `0x27933C` to draw, and updates pen position context `+0x48/+0x4C`. When `mode_flags == 0`, only the pen-position update is done. |
| `78` | `0x8C276952` | `0x8C2797D0` | Six arguments `{object_handle, count, segment_id_ptr, x_ptr_or_0, y_ptr_or_0, mode_flags}`; requires `count > 0`, validates all segment IDs (`0x279186`), draws each through `0x27933C` using glyph matrix `0x1404`, and advances pen position `+0x48/+0x4C`; optional coordinate arrays offset/advance the pen. |
| `79` | `0x8C276974` | `0x8C278174` | Three arguments `{dst_handle, src_handle, matrix_ptr}`; looks up both handles, checks format compatibility, accepts a non-null 4-byte-aligned pointer, validates/copies 20 32-bit entries via `0x8C2777CC` into context `+0xCEC`, converts them to 20 half-float entries, and submits the colour-matrix image draw path (4x4 RGBA matrix plus 4 offsets; not geometric transform). |
| `80` | `0x8C276986` | `0x8C27858E` | Nine arguments including floating values (`fr4/fr5`) and a mode in `0x1D00..0x1D03`; orientation/filtered image draw path. |
| `81` | `0x8C2769B4` | `0x8C278698` | Image draw variant with floating parameters. |
| `82` | `0x8C2769E6` | `0x8C2787C8` | Image draw variant with two floating parameters. |
| `83` | `0x8C276A00` | `0x8C2788BE` | Gradient/LUT surface draw path. |
| `84` | `0x8C276A26` | `0x8C278CB2` | Masked/alpha-table draw path. |
| `85` | `0x8C276A44` | `0x8C26C436` | Lifecycle/query entry. |
| `86` | `0x8C276A4C` | `0x8C26C5CA` | Lifecycle/query entry. |
| `87` | `0x8C276A60` | `0x8C272264` | One argument; context helper. |
| `88` | `0x8C276A66` | `0x8C26C6E8` | Lifecycle/teardown entry. |
| `89` | `0x8C276A6E` | `0x8C26E000` | Context/state entry. |
| `90..97` | `0x8C276A7C..0x8C276B2E` | `0x8C28E238..0x8C28EB00` | Additional high-level rendering/state wrappers. |
| `98` | `0x8C276B54` | `0x8C28EB00` | Additional high-level rendering/state wrapper. |

#### Path draw and segment/glyph entries `[STATIC]`

- **Selectors `36..43` build and edit path data.** Selector `36`
  (`vgCreatePath`-style) takes `{path_format=0, datatype, scale, bias,
  segment_capacity_bytes, coord_capacity_bytes, capabilities}` and creates
  an object whose field layout matches the OpenVG-style path model:
  `+0x18` datatype (`0=S_8, 1=S_16, 2=S_32, 3=F_32`), `+0x1C`
  capabilities, `+0x20`/`+0x24` scale/bias, two 16-byte growable
  `{element_size, capacity, count, data_ptr}` headers at `+0x28`
  (segments) and `+0x38` (coordinates) grown by `0x281600`, and
  conversion callbacks at `+0x48`/`+0x4C`. Thus segment count/pointer
  are `+0x30`/`+0x34`, coordinate element size is `+0x38`, and
  coordinate count/pointer are `+0x40`/`+0x44`. Selector `37` clears data
  and sets capability bits; `38` destroys the object; `39`/`40` clear and read capability
  bits; `41` appends another path; `42` appends segment/coordinate arrays;
  and `43` modifies existing coordinates. Selector `42` enforces the
  segment command family limit `(cmd >> 1) < 13` and uses the coordinate
  count table at `0x8C29A518` (`{0,2,2,1,1,4,6,2,4,5,5,5,5}` for
  families `0..12`, matching `CLOSE_PATH`, `MOVE_TO`, `LINE_TO`,
  `HLINE_TO`, `VLINE_TO`, `QUAD_TO`, `CUBIC_TO`, `SQUAD_TO`,
  `SCUBIC_TO`, and four arc commands). Command bit 0 is the relative flag
  (`VG_ABSOLUTE=0`, `VG_RELATIVE=1`), so absolute `MOVE_TO`/`LINE_TO`
  commands are bytes `2`/`4`; command byte `0x40`-style formats are
  rejected. For `F_32` datatype the append path converts each 32-bit
  input word through `0x27F33C` and applies scale/bias; other datatypes
  copy raw elements and interpret them at render time.
- **Selector `50` (`0x8C282F7E`) is the path draw entry.** It takes
  `{path_handle, paint_mode}` and accepts paint modes `1` (stroke),
  `2` (fill) and `3` (fill+stroke). It resolves the path object via
  `0x8C28225C(ctx, handle, 1)` (tree lookup under
  `*(*(ctx+0xBD4)+0x10)`), obtains the path user-to-surface matrix slot
  (`0x1400`) through `0x28D568`, normalizes the draw mode through
  `0x8C2818AC`, and calls `0x8C282320(ctx, path_obj, matrix, mode,
  callback)`. `0x8C282320` requires `path_obj+0x30 > 0` (nonzero segment
  count) and dispatches through the three-entry table at `0x8C29A54C`,
  indexed by `mode - 1`: `[0]=0x8C281C64` stroke, `[1]=0x8C281912`
  fill, `[2]=0x8C281FD4` fill+stroke. Primary fill (`0x8C281912`, mode
  2) estimates with `0x8C27AA64`, allocates with `0x8C26D88E`, builds
  with `0x8C27AAC8`, executes with `0x8C27A98A`, runs callback
  `0x8C28B7A6`, builds state with `0x8C26F0B2`, checks/programs the
  work slot with `0x8C26DC94`, and finishes with `0x8C27B6FA`/
  `0x8C26FA84`; if `0x8C26DC94` returns status `1` it invokes the
  chunked fallback `0x8C281A56` (estimator `0x8C27ACD0`, builder
  `0x8C27AD6C`). Primary stroke (`0x8C281C64`, mode 1) and fill+stroke
  (`0x8C281FD4`, mode 3) use the same whole-path `0x8C27AA64`/
  `0x8C27AAC8` builders and fall back to `0x8C281DEE` (estimator
  `0x8C27B198`, builder `0x8C27B1E6`) or the fill/stroke fallback pair.
  Fill and stroke use the active paint objects at context `+0xB84` and
  `+0xB80` (selector `53`) and the path matrix mode `0x1400`. The path
  command-stream helper `0x8C27A2A4` emits raw command bytes as
  `0x58000000 | cmd` and consumes coordinate operands by `cmd & 0xFE`;
  path geometry is carried as command/coordinate records and rendered
  through path objects. Hardware fill
  mode `2` completed with fresh `S3`; large batched paths and pattern
  paint can return context error `0x1002` (5.1.2). `[STATIC][HW]`
- **Selectors `72..78` manage a lighter path/segment object family.**
  Selector `72` allocates a `0x18`-byte handle object through
  `0x275202` and links it into the manager list at
  `*(ctx+0xBD4)+0x14`; selector `73` releases it. Selectors `74`/`75`
  write/overwrite one `0x18`-byte segment record in a pool reached from
  object `+0x10`/`+0x14`, indexed by segment ID bits `[4:0]` within a
  bucket (`segID >> 5`); each record contains six words:
  `{object_or_0, flags, x0, y0, x1, y1}`. Flag bit `1` marks a live
  record and bit `2` is set when the record's trailing flag argument is
  nonzero; a nonzero `object_or_0` increases reference count `+0x14` on
  that object. Selector `76` clears a record and decrements the live
  count at object `+0xC`. Selectors `77`/`78` are glyph/segment draw
  helpers (not path draw): selector `77` draws one segment after
  applying glyph matrix mode `0x1404` and `0x8C2792D6` mode
  normalization; selector `78` draws an array of segment IDs with
  optional pen-coordinate arrays and updates the context pen position at
  `+0x48/+0x4C`. Both call `0x27933C`, which sends typed path objects to
  `0x282320` and image objects to `0x270FAA`.

### 5.3.2 Context parameters, matrices and paint state `[STATIC][HW]`

The low selector entries expose a global graphics-context parameter and
matrix API using OpenVG-style parameter IDs:

- Indices `0..2` (`0x26C368`, `0x26C388`, `0x26C3A4`) provide
  error-get/clear and no-argument flush/finish-like context operations.
- Index `3` (`0x280B1C(type, float)`) sets a float context parameter;
  index `4` (`0x280B78(type, int)`) sets an integer context parameter.
  Index `5` (`0x280BDE(type, count, float *)`) and index `6`
  (`0x280C9C(type, count, int *)`) set vector parameters. Indices `7`
  (`0x280D28(type)`) and `8` (`0x280D86(type)`) read scalar parameters.
- Integer parameter `0x1104` is `VG_BLEND_MODE`; accepted values are
  `0x2000..0x2009` and are stored at context `+0x14`. Both the fill-state
  builder `0x28B812` and the shader generators `0x27CC76`/`0x27D162`
  dispatch on this value. On hardware, the initialized graphics context
  read `ctx+0x14=0x2001`, and selector 4 with `(0x1104, 0x2001)`
  left/set that field to `0x2001`. `[HW]`
- Integer parameter `0x1100` is `VG_MATRIX_MODE`; accepted values are
  `0x1400` (path), `0x1401` (image), `0x1402` (fill paint), `0x1403`
  (stroke paint) and `0x1404` (glyph), stored at context `+0x58`.
  `0x28D150(ctx, mode)` maps these modes to five 0x28-byte matrix slots:
  `0x1400 -> ctx+0x5C`, `0x1401 -> ctx+0x84`, `0x1404 -> ctx+0xAC`,
  `0x1402 -> ctx+0xD4`, and `0x1403 -> ctx+0xFC`. Each slot starts with
  a cached transform-class word followed by nine 32-bit floats (`+4..+36`).
  `0x28D194(ctx, slot)` maps the same slots to companion blocks at
  `0x124/0x14C/0x174/0x19C/0x1C4`, which hold the normalized/converted
  matrix representation used by the shader builders. On hardware the
  initialized graphics context read `ctx+0x58=0x1400`, and selector 4
  with `(0x1100, 0x1401)` stored `0x1401` there. `[HW]`
- Indices `21..28` operate on the matrix selected by `VG_MATRIX_MODE`:
  `21` (`0x28DB40`) loads identity, `22` (`0x28DBAC`) loads a 3x3
  matrix from a 4-byte-aligned float pointer, `23` (`0x28DC66`) copies
  the current 3x3 float matrix to a caller buffer, `24` (`0x28DCB2`)
  multiplies by a caller 3x3 matrix, `25` (`0x28DF04`) translates,
  `26` (`0x28DF9E`) scales, `27` (`0x28E03C`) shears, and `28`
  (`0x28E0FE`) rotates. The rotate handler multiplies its input by
  `0x3C8EFA35` (`pi/180` at `0x8C28E1E8`) before calling the
  sine/cosine helpers `0x8C0B1784`/`0x8C0B1710`, so selector 28 takes
  its angle in degrees. The stored matrix is column-major 3x3; affine
  translation updates the third column, and the projective third row
  is also updated when the current mode is `0x1401` (image matrix). The
  normal image-draw path `0x270FAA` contains a projective
  corner-denominator check on the transform input before list building,
  matching the RGAH SDK's `RGAH_projective` ->
  `vshader_rect_projective` sequence; selector `66` therefore remains
  the geometric/projective image-draw entry. Hardware round-trip through
  selectors 21/26/23 and 21/28/23 returned the exact scale(2,2) diagonal
  and a 1.5708-degree rotation for input `0x3FC90FDB`; see 5.1.2.
  `[STATIC][HW]`
- Paint objects created by selector `51` use field `+0x18` for paint
  type (`0x1B00` solid colour, `0x1B01`/`0x1B02` non-solid gradient
  paint paths, `0x1B03` pattern), `+0x1C` for paint flags, `+0x20` for
  the raw colour word, `+0x24..+0x30` for normalized RGBA floats, and
  `+0xBC` for the pattern surface object. For pattern paint (`0x1B03`
  with a non-null pattern surface), `0x28B54C` selects the pattern path
  and `0x28B5F4` combines the fill/stroke paint matrix
  (`0x1402`/`0x1403`) with the **path matrix** (`0x1400`, the callback
  argument from `0x8C28B7A6`, not the image matrix `0x1401`) through
  `0x28D8D8`/`0x28D914` into the inverse-affine block at context
  `+0x1EC`. Selectors 51..57 were exercised on
  hardware with the expected paint-handle, colour, pattern-reference
  and active-slot transitions (`5.1.2`). The fill-state builder
  `0x28B812` only calls `0x28B5F4` to load paint when image mode
  (`ctx+8`) is not `0x1F00`; in normal image mode it sets fill-state
  type `+0x5C` to `0x7FFFFFFF` and bypasses active paint. `[HW][STATIC]`
- The primary image-draw entry
  `0x270FAA(ctx, source_surface_obj, image_matrix_slot)` builds a
  display list with `0x27B400`, executes it with `0x27A98A`, builds the
  draw state at context `+0xBD8` with `0x28B812`, emits pixel-shader
  packets with `0x26F0B2` (normal image mode uses the `0x7FFFFFFF`
  sentinel path; paint modes `0x1B00..0x1B03` are loaded only when
  image mode is not `0x1F00`), calls `0x26DC94` (which waits on
  `S4 & 0x40A` all-bits without a timeout), and submits the work-slot
  group with `0x26FA84` followed by `0x26DAE2`. The destination surface
  descriptor is the embedded target at context `+0xB88` (pointed to by
  work state `+0x10`), while `source_surface_obj` supplies the source
  image. `0x26FA84` can call the unbounded `0x26DDA8` credit refill when
  the software FIFO credit is insufficient. Normal-mode image draw and
  scale(2,2) into the 448x224 context target are hardware-verified
  (`5.1.2`).
- For solid paint (`0x1B00`, non-normal image mode), `0x26F0B2` takes
  the raw colour word from fill state `+0x60` and converts it through
  `0x26E6E0` to the four `A00300F0` colour/alpha floats. The fill-state
  builder also reads context `+0x14` (blend mode), `+0x08` (image
  mode), `+0x0C`/`+0x04` (rendering/image quality) and the active fill
  paint at `+0xB84`.
Entry `61` constructs a colour source descriptor at stack offsets `+0..+0x20`
and passes it to the same `0x8C273CF6` dispatcher used by blit entry
`65`. Both `0x8C26ED74` (destination) and `0x8C26ED50` (source) must pass
before the distinct-descriptor branch at `0x8C273EEA` reaches the GPU path:
bitwise alignment requires `(src+0x20)&0x1F == 0` and
`(src+0x14)` 32-byte aligned and in `(-0x2001,0x2001)`. Otherwise the
dispatcher takes the `0x8C274026` fallback path. Entries `61`, `62`, `68`
and `70` enter `0x8C26DB8E`/`0x8C26DC38` ... `0x8C26DB50`, whose
`0x8C26CFC4` helper waits on `S3` without a timeout. Entries `67`, `69`
and `71` call `0x8C273CF6` directly without that `S3` wrapper. Entry `66`
calls `0x270FAA`, which contains the unbounded `S4` wait in `0x26DC94`
and can enter the unbounded `S5` credit refill in `0x26FA84`.

Entry `79` (`0x8C278174`) loads two object handles from `r4` (destination)
and `r5` (source), requires `r6` to be non-null and 4-byte aligned, and
takes a 20-float block in five groups of four entries: a 4x4 RGBA
colour matrix and four RGBA offsets. It copies the 20 words into context
`+0xCEC` (`0x8C27F3C4`), validates them through `0x8C2777CC` against the
half-float maximum `65504.0` (returned by `0x8C27F4C2`) and `+/-32.0`,
converts all 20 entries to 16-bit half-floats through `0x8C27F466`, and
stores them after the source block at context `+0xCEC+80`. The 20
half-floats are passed to `0x8C26FF9C` as five groups of four
(`0x8C27BD1E` -> five `0x8C27BB80(..., 3..7, 0x1D)` blocks). `0x8C278174` also rejects source/destination object pairs that
fail `0x8C277708` and requires destination descriptor validation through
`0x8C26ED74`.

When descriptor validation succeeds and the matrix validation result is
not `2`, `0x8C278174` takes the GPU path directly: `0x8C2733CC`
clips the source rectangle against the destination descriptor,
`0x8C2752CA` adds destination then source to the active list,
`0x8C26DAA2` starts submission, `0x8C26FF9C` emits the transformed-image
packets, `0x8C26F012` emits the coordinate/rectangle packet, and
`0x8C26DAE2` signals completion; it sets context `+0xBCC = 1` and does
not enter `0x8C26DB8E`/`0x8C26DB50`. The `0x8C26DB8E`/`0x8C26DB50`
unbounded waits occur only in the CPU row-fallback branch (validation
result `2` or failed descriptor validation). The fallback converts the
first 16 coefficients to fixed 8.8 integers by multiplying by `256.0`
and the last four by `65280.0`, then performs per-row copies. It does not
use the `0x8C270FAA` fill path.

Hardware confirmation `[HW]`: the bounded selector-79 submission path
(no `0x8C26DB8E`/`0x8C26DB50`) executed RGB565 matrix submissions on the
240x160/320x240 surface pair with fresh `S3` and packet-credit
accounting. The verified normalized-block result is in section 5.1.1:
validation returned `0`, each call consumed `0xAE` credit words, and
the tested scale/rotate expectation blocks did not produce geometric
scale/rotate output. Selector 79 performs a colour-matrix operation;
geometric transforms use the image matrix path.

### 5.4 Fill/blit/scale/rotate/alpha/path flow summary

- **Image draw / fill path (`0x270FAA`):** `0x8C270FAA` acquires the
  state lock, estimates list size (`0x8C27B37C`), allocates two
  display-list chunks from the `0x4000` pool (`0x8C26D88E`), builds the
  list (`0x8C27B400`), executes it through `0x8C27A98A`, builds the
  paired pixel programs with `0x8C26F0B2`, checks/waits the work slot
  with `0x8C26DC94`, and submits the work-slot group with `0x8C26FA84`;
  `0x8C270CC4` is the lock/allocate/execute retry and
  rectangle-splitting path. In normal image mode (`ctx+8=0x1F00`,
  `0x28B812` sets type `0x7FFFFFFF`), this draws the source image
  surface to the embedded context target at `ctx+0xB88`; hardware
  verification of the unscaled and scale(2,2) nearest-neighbour draws is
  in 5.1.2. For non-normal image/paint modes, `0x26F0B2` mode `0x1B00`
  emits
  `A000020C {0}`, destination surface `A0020010` via `0x8C26E2C0`,
  optional mask `A0010028`, colour/alpha `A00300F0` via `0x8C26E6E0`,
  mode pair `0x8C26EA40` (`A0000110`/`A0000040`) followed by pixel
  program upload `0x8C26EADE` in the observed `0x8C26F0B2` order.
  `0x8C26FA84` writes
  `FE60400C = 1 << slot`, then sends `A0010020` with `{slot+0x10,
  slot+0x08}`, `A0000054` with the slot index, raw `D8000000`, packed
  min/max rectangle words, and raw `0x080080A6` (plus the
  `A0000600`/`A001060C`/`A000061C` state words when its optional
  transform state is populated).
- **Blit / image (including RGB565):** three observed image entry
  paths exist. `0x8C278174` handles 4x4 colour-matrix image draws:
  it validates the descriptors, converts its 20-float coefficient block
  to five 9-word half-float auxiliary blocks (`0x8C27BD1E`, uploaded
  with `0x8C26EAA8` as `0x9F00`/`0x8F00`), emits `A0000110+0`,
  raw `0x09000000`/`0x08008000`, destination/source setup
  (`0x8C26E352`/`0x8C26E2C0`), `0x8C26E3AA` coordinate/draw packets,
  image shader stages `0x8C27E02C`/`0x8C27E170` + `0x8C27E8CE` +
  `0x8C27DA46`, then `0x8C26EADE`/`0x8C26EA40`. `0x8C277D30` handles
  kernel-filtered image draws: it creates a 32-bpp scratch descriptor
  with `0x8C27248A`, runs `0x8C27021C` source→scratch, emits
  coordinate/scissor packets with `0x8C26F012`, then runs
  `0x8C27037C` scratch→destination with kernel data uploaded through
  `A0002000` and `0x8C27E21C` (2D kernel) or `0x8C27E504` (separable
  kernel). The simple image pass `0x8C27021C` itself emits `A0020010`
  via `0x8C26E2C0`, `0x8C26E3AA` coordinate/transform/draw packets,
  `0x8C27DA46` destination-format conversion, paired program upload via
  `0x8C26EADE`, and final pair `0x8C26EA40`
  (`A0000110 {0x80001001}`, `A0000040 {flags}`). For an RGB565
  destination (`pixel_format_t = 3`, bpp `0x10`), `0x8C26E116` maps the
  low 6-bit format to `0x10`, `0x8C26E2C0` emits format word `3`
  (stride in `A0020010`) and returns `0x18`, and `0x8C26E3AA` returns
  surface base `0x1800` for selector 0; the simple pass's final
  `A0000040` word is therefore `0x1818`. `0x8C26E3AA` emits (in order)
  optional `A0030228`/`A0030244` (selector `+0x100` → `A0030328`/
  `A0030344`) 4-word transform packets when modes 2/3 are used,
  computed 2-word `A001021C`/`A0010238` or 3-word `A002021C`/
  `A0020238` coordinate packets depending on the `0x40` flag, and the
  final 7-word
  `A0060200`/`A0060300` draw packet listed in section 2.1.
- **Scale/rotate:** encoded by `0x8C26E3AA` mode 2/3 (`0x00AC0022` /
  `0x00AC0033` mode words) with transform packets `A0030228/0328` and
  `A0030244/0344` and the 7-word final draw packet; orientation variants
  in `0x8C277D30` use mode tags `0x1D00..0x1D03` and pre-transform the
  rectangle.
- **Alpha/colour:** `0xA00300F0` carries four normalized floats; channel
  order from the packed word is byte0, byte3, byte2, byte1. Alpha
  blending/masking uses generated pixel-shader families
  (`0x8C27C8DC`, `0x8C27CC76`, `0x8C27D162`) and optional destination
  `mask` descriptor in `0x8C26F0B2`/`0x8C26E3AA`.
- **Path/geometry:** CPU-side path processing (`0x8C2797D0` and
  neighboring routines) creates point/segment records; display-list
  builders (`0x8C279AC2..0x8C27B7C6`, `0x8C27AD6C`, `0x8C27B1E6`) emit
  `0x1900` register writes, `0x5901/0x5902` coordinate commands,
  `0x5800` point records, and `0x1B` vertex-program block references;
  the composite 64-bit program is prebuilt at init.
- **Gradients/masks:** `0x8C270752`/`0x8C2709E2` upload 256-word tables
  via `A0FF2000`; `0x8C27E7EA` expands 1/2/4/8-bit alpha into byte
  masks; `0x8C2788BE`/`0x8C278CB2` provide the validated surface paths
  around them.

### 5.5 Off-screen targets and coherence

- Surface descriptors reference arbitrary P3 pool surfaces independently
  of the LCDC framebuffer. Every
  low-level draw path takes an arbitrary surface descriptor with address,
  stride, width/height and format, while the high-level image-draw path
  (`0x270FAA`) uses the embedded context target descriptor at `ctx+0xB88`;
  `0x8C271724` creates offset sub-views of an
  existing bitmap; `0x8C27248A` allocates packed bitmap/mask backing
  storage with a computed 32-byte-aligned allocation size and stores two
  address forms. The GPU can therefore render to off-screen memory
  targets described by the same packets.
- The "two-address" fields (`+0x44`/`+0x48` in views, GPU descriptor
  `+0x1C`/`+0x20`) share one P3 pool address: both are written from
  the same allocator base and advanced identically (`0x8C26C334`,
  `0x8C271724`). The allocated pool `0xD1000000..0xD10A0000` is P3,
  TLB identity-mapped in 1-MiB pages with `PTE.C=0` (uncached); CPU and
  GPU use the same numeric address through that uncached mapping, and the
  GPU code, allocator and FIFO kick sequence rely on it. The observed
  writable GPU target is the P3 uncached pool: redirecting the
  selector-66 context target to LCD framebuffer or add-in BSS aliases
  left every tested pixel unchanged (`5.1.2`), and hand-built
  descriptors with masked physical addresses over the LCD framebuffer or
  add-in DATA passed validation but failed CPU/GPU readback. Within P3,
  the context target descriptor can be repointed to a custom rectangle;
  direct LCDC presentation from P3 with a 480-pixel stride is
  hardware-verified (`5.1.2`).

### 5.6 Additional rendering API findings and verification state `[STATIC]`

- **Direct solid-fill path `0x2747BC`.** `0x2747BC(ctx, dst_desc, rect,
  colour_word, clip_list)` validates the destination descriptor with
  `0x26ED74`, brackets the draw with `0x26DAA2`/`0x26DAE2`, calls
  `0x26EDE0(dst_desc, colour_word)` then `0x26EE5E(rect)`, and sets
  context `+0xBCC = 1`. `0x26EDE0` emits the destination surface
  (`0x26E2C0`/`0x26E352`), the colour packet `A00300F0` via `0x26E6E0`,
  a `0x27DA46` shader tail, `0x26EADE` program upload and
  `0x26EA40(0x1000, 0x18)` mode. `0x26EE5E` emits the raw rectangle
  sequence `D8000000`, packed min, packed max, `0x080080xx`. The
  `0x276F0C` CPU colour converter maps `0xRRGGBBAA` words (R in bits
  31:24, G in 23:16, B in 15:8, A in 7:0) from source format to
  destination format; for format `3` (RGB565) it packs R bits 31:27 into
  15:11, G bits 23:18 into 10:5, and B bits 15:11 into 4:0. This matches
  the paint colour fields and `0x26E6E0` colour packet conversion. This
  path is independent of the pseudo source descriptor test; pixel output
  of `0x2747BC` is hardware-verified in 5.1.2 (pixel-exact RGB565 fills,
  with an alpha-tagged colour written opaquely under parameter
  `0x1104=0x2001`).
- **Selector 61 raw-image pointer path.** `0x271340` checks the
  source-pointer alignment using `0x270C70` (`4`-byte for 32 bpp,
  `2`-byte for 16 bpp), derives bpp with `0x276C70`, and stores
  `src_ptr & 0x5FFFFFFF` in descriptor address A (`+0x1C`) while
  keeping the unmodified `src_ptr` in address B (`+0x20`). The mask
  clears bits 31 and 29; for P1 `0x8Cxxxxxx` and P2 `0xACxxxxxx`
  aliases it produces the corresponding low `0x0Cxxxxxx` masked
  address (for example `0xACA00000 -> 0x0CA00000`) while
  leaving P3 `0xD1xxxxxx` mapped to `0x51xxxxxx` only through this
  pseudo-descriptor path. Normal surface descriptors keep writing the
  full P3 address directly to `+0x1C`. This establishes that selector
  61 accepts arbitrary caller pixel pointers and uses the masked
  address for the GPU packet; direct GPU access to app-RAM/LCD memory
  still requires hardware readback verification.
- **Image filter path is convolution.** Selectors
  `80..82` pass 1..7 × 1..7 16-bit kernel matrices, float parameters,
  and orientation/border mode `0x1D00..0x1D03` to `0x277D30`.
  `0x290468`/`0x2904E6` convert the kernel matrix to float weights;
  `0x277D30` allocates a 32-bpp scratch surface, runs
  `0x27021C` into the scratch and `0x27037C` (separable/2D kernel)
  back to the destination. The filter path preserves destination
  geometry; geometric affine/projective transforms are provided by the
  context matrix API in section 5.3.2 combined with the image-draw path
  (`0x270FAA`; scale(2,2) verified in 5.1.2).
- **Pool allocation layout facts.** `0x26D01A` allocates five pools
  through `0x8C29FB34` while graphics initializes; the recorded
  `0x8C6B46E0` derived total is `0x22498` bytes for the default
  configuration. Surface backing stores are allocated separately
  from `0x8C17207A` (top-down first-fit over the `0xA0000` byte pool
  at `0xD1000000`). A `480x320` create after a `240x160`
  create fails because of a contiguous-free-block/allocator constraint,
  not a total pool-size overflow. Direct hardware allocator observations
  place the idle largest free block at `0x4AB80` bytes
  (`0xD1000000..0xD104AB80`), smaller than the `0x4B000`-byte 480x320
  backing store; see `03-memory-mmu.md`.
- **Selector/event status facts.** `0x272426` `flag=1` waits for all
  bits of the mask; `flag=0` waits for any bit (section 1.5).
  `0x26DDA8` waits for `S5 & 0x124` all-bits and does not clear the
  pattern; packet builders reset `0x8C6AE478` to `0x104` after it
  returns. `0x26DC94` waits for `S4 & 0x40A` all-bits, reads and
  clears `S4`, tests bit `0x200`, reads `FE6020FC`, and programs the
  work-slot registers through `0x8C1724B6`.
- **Hardware verification status:** direct solid fill through
  `0x2747BC`, context parameter storage, matrix identity/scale/rotate
  state round-trips, paint object/colour/pattern/active-slot operations,
  positive- and negative-stride surface descriptors, selector-65 blits
  up to 200 sustained operations with explicit credit reset after
  confirmed `S3`, normal-mode selector-66 image draw and 2x
  nearest-neighbour image scaling into the context 448x224 target
  (`0x270FAA`/`0x26F0B2`), redirecting the context target to a verified
  480x32 P3 slice with scale(2,2), direct LCDC one-shot presentation
  with a 480-pixel stride and restoration of the 528x320 LCD framebuffer
  config, pixel-exact CPU 2x nearest-neighbour scaling and full-screen
  refresh timing are hardware-verified (`5.1.2`). Selector-66 target
  writes to tested LCD framebuffer and add-in BSS aliases left all
  pixels unchanged; raw positive-stride 480x80 strip draws and four
  retained/centered LCDC strip updates were verified visually. Path
  construction/data selectors `36/38/42` and selector-50 fill mode `2`
  were exercised on hardware (`5.1.2`), including compound triangle
  paths; fill pixel validation left boundary/interior mismatches not
  separated from edge anti-aliasing, and large batched paths or pattern
  paint latched error `0x1002`. Still not hardware-verified: selector-50
  stroke/fill+stroke modes (`0x8C281C64`/`0x8C281FD4`), segment/glyph
  selectors `72..78`, non-normal image/paint mode output pixels through
  `0x270FAA`/`0x26F0B2` (`0x1B00..0x1B03` fill-state paint branches,
  including pixel-exact projective pattern-paint output; pixel-exact
  projective selector-66 output is not yet confirmed);
  selector 79 colour-matrix pixel output; coherent GPU/CPU
  access to app RAM or the LCD framebuffer through masked physical
  addresses; a full 480x320 contiguous R-GPVG target; the selector-66
  completion fence; and sustained R-GPVG image-draw frame timing.
  Full-frame presentation via 2D-DMAC and direct LCDC double-buffering is
  covered in `08-graphics.md`.

### 5.6.1 Path-fill work limits, direct display-list submission and textured fills `[STATIC][HW]`

- **Primary fill call chain and `0x1002` `[STATIC]`.** `0x8C281912`
  runs `8C26DAA2` (lock), `0x8C27AA64(ctx, path_obj, 2)` (whole-path
  word estimate), `0x8C26D88E(words, &cpu_ptr, &gpu_ptr)` (pool
  allocation `(words*4 + 0x27) & ~0x1F`), `0x8C27AAC8(cpu_ptr, ctx,
  matrix, path_obj, 2)` (list builder; returns toggled work-slot index
  0/1), `0x8C27A98A(gpu_ptr, slot)`, callback `0x8C28B7A6(ctx, matrix,
  2)`, `0x8C26F0B2(ctx+0xBD8)`, and `0x8C26DC94(slot)`. A masked status
  of `0` (`status & 0xFFFEFFFF == 0`) copies the slot descriptor via
  `0x8C27B6FA`/`0x8C26FA84`, frees the list with `0x8C26D9D0`, and
  unlocks `0x8C26DAE2`; masked status `1` transfers to the chunked
  `0x8C281A56` path; other statuses free the list and return failure,
  which selector `50` (`0x8C282FE4`) latches as context error `0x1002`.
  Failure of `0x8C26D88E` also leads to `0x1002` without a draw.
- **Exact `0x8C26DC94` work-slot limit and register roles
  `[STATIC][HW]`.** `0x8C26DC94(slot)` waits on `S4 & 0x40A`, tests
  `S4` bit `0x200` (reflected in status bit `0x10000` and slot reset),
  reads `FE6020FC`, and if bit 31 is set takes `N = FE6020FC & 0xFFF`,
  computes `sz = (2*N + 0x47) & ~0x3F`, and divides the configured
  product `0x8C6B46C4 * 0x8C6B46C8` (runtime values `0xE0 * 0x40 =
  0x3800`) by `sz` through `0x8C0B0024`. It sets status bit `0x20000`
  when `N > 0x1FC` or the quotient is `< 16`; together these reduce to
  `N <= 444 (0x1BC)` and `sz <= 0x380`. On success it writes
  `+0x207C = sz` and `+0x20F8 = (sz - 8) >> 1`, fills both work-slot
  descriptors with `((quotient & ~7) - 8, sz)`, and toggles slot state.
  RZA1H register macros identify `FE6020FC` as
  `VG_REG_VAD_MAXECNTR` (bit 31 `OVFLW`, low-12 `MAXECNT` field
  `0xFFF`), `FE6020F8` as `MAXECNTSR`, `FE60207C` as `WSTR`,
  `FE602070` as `DLSAR`, `FE602000` as `SCLR`, and `FE602020` as
  `ADREXTR`. The `0x1FC` and quotient checks are firmware guards; the
  configured `0x3800` budget is driver state, while the hardware
  `MAXECNT` field is 12-bit. Hardware fills show overflow failures with
  `FE6020FC` bit 31 set when the generated/clipped work-list count
  exceeds these bounds; the count depends on geometry, target extent
  and prior work-buffer state rather than input triangle count alone.
  A 2-triangle full-target path can succeed at `320x240` in some states
  while 4/8/16-triangle tessellations fail with `0x1002` and
  `MAXECNT=0x351/0x400`, so the 508/444 limits are not architectural
  limits. `[HW]`
- **Direct display-list submission, reuse and coordinate patching
  `[STATIC][HW]`.** The per-draw list is ordinary P3 memory; the builder
  writes the slot header `0x14000000 | (0x4000 << slot)`, register-write
  records (`0x1900xx`), geometry records (`0x5901`/`0x5902` etc.), and
  program-block references. `0x8C27A98A` executes a list by writing
  `gpu_ptr` to `+0x2070`, `gpu_ptr & 0xE0000000` to `+0x4020`, and
  `0x107 | (slot << 3)` to `+0x2000`. `0x8C26D88E`/`0x8C26D9D0`
  allocate and free the list per draw; a retained list can be replayed
  and produces the same pixels as the public draw when built with the
  same helper sequence (a prior selector-50 draw seeds `ctx+0xBC8`).
  S16 path records contain packed `(x<<16)|y` coordinate words; patching
  those words in a retained list and replaying changes the rendered
  geometry. `0x8C26F0B2` still runs per draw and re-emits paint/state and
  program-upload packets, and `0x8C28B7A6` rebuilds paint/fill state, so
  persistent-state reuse must preserve or reproduce those packets.
  `[HW]`
- **Selectors `72..78` do not provide a lighter geometry submission
  path `[STATIC]`.** They create segment-record objects (`72`/`73`),
  write/clear six-word `{object, flags, x0, y0, x1, y1}` records
  (`74`/`75`/`76`), and draw one/array via `0x27933C` (`77`/`78`),
  which dispatches typed path objects to the same `0x282320` path draw
  pipeline (or image objects to `0x270FAA`). They are not a tessellator,
  batched triangle primitive, or bypass of path builders.
- **Textured/perspective triangle options `[STATIC][HW]`.** There is no
  public native triangle or texture API. The only textured path fill is
  pattern paint (`paint+0x18 = 0x1B03` plus selector `57` pattern
  surface at `paint+0xBC`). `0x28B54C` classifies the paint; `0x28B5F4`
  combines the fill/stroke paint matrix (`0x1402`/`0x1403`) with the
  path matrix (`0x1400`, not image matrix `0x1401`) into `ctx+0x1EC`,
  builds pattern transform state (`0x28B328`/`0x28B3B0`), and
  `0x28B0B6` contains reciprocal/perspective coordinate math and
  orientation branches (`0x1D00..0x1D03`). `0x26F0B2` mode `0x1B03`
  emits source-surface and TX1-page (`0x300`) packets and image-source
  shader stages (`0x27C07E`/`0x27C850`/`0x27C650`/`0x27C242`/
  `0x27BFF2`). Raw matrix slots hold nine column-major floats at
  `+4..+36` (`m00,m10,m20, m01,m11,m21, m02,m12,m22`); `0x28D59A`
  converts raw matrices to inverse companion blocks (`0x28D150`/
  `0x28D194` slot mapping), and `0x28D914` multiplies them in
  column-major order while forcing the result row 2 to `[0,0,1]`.
  Selector 22 forces non-image matrices to affine (projective input is
  discarded); image mode `0x1401` preserves the 3x3 form and selector 66
  supports projective image-quad draw (`0x270FAA`/`0x27B400`/`0x27B5BC`
  with corner-denominator check). Hardware-verified textured-fill facts
  `[HW]`: identity pattern fill is pixel-exact for a 2-triangle path;
  selector 26 scale(2,2) through `0x1402` matches
  `source(x>>1,y>>1)`; selector 25 translate(20,10) through `0x1402`
  matches `source(x-20,y-10)` over the covered region; selector 22
  diag(0.5,0.5) through `0x1402` matches source `(2x+1,2y+1)` exactly
  (pixel-centre sampling); independent per-triangle affine pattern
  fills work by changing `0x1402` without rebuilding a retained list;
  the drawn source image is cropped to its transformed rectangle;
  selector 66 affine diag(2,2) matches `source(x>>1,y>>1)` exactly.
  Selector 66 projective mode with a nonzero third-row coefficient
  matches the pixel-centre inverse homography over the frame except
  boundary anti-aliasing pixels (background exact), confirming
  perspective-correct single-quad texturing. `0x8C28B0B6` state
  injection shows the low-level TX coordinate state separates an affine
  2-word vector path (`flags` bit `0x40` clear) from a 3-word
  perspective path (`flags` bit `0x40` set); the affines vector path
  matches bilinear-filtered source coordinates, while the raw 3-word
  `UVPERSENB` state layout did not produce verified perspective output
  through path fill (black/incorrect coordinates), so persistent
  perspective-correct textured **path triangles** remain blocked and
  require direct TX0/TX1 or shader control. There is no depth/z buffer
  or per-pixel rejection, no texture LOD/mipmap or image-filter stage
  in pattern paint (image filtering is the separate convolution path
  `0x277D30`), and no native per-vertex UV attribute for a single
  multi-triangle path. `[HW]`
- **Persistent-state reuse and retained-list geometry `[HW]`.** A
  retained direct pattern-fill list replays pixel-identically without
  invoking the per-draw state callback `0x8C28B7A6` or `0x8C26F0B2`
  after one initial full state upload; the hardware retains the
  shader/TX state across work-slot completion. Replaying eight frames
  this way changes total time by only a few ticks relative to the full
  per-frame state path at small triangle coverage, so state-upload
  overhead is small compared with geometry/raster cost for tiny
  triangles; geometry can still be updated by patching retained S16
  coordinate words.
- **Measured path-fill throughput `[HW]`.** Flat solid path fills reach
  about 5.9-7.1 Mpx/s at `160x120` and `240x160`; a batched
  12-triangle pattern-filled path reaches about 2.4-2.9 Mpx/s; separate
  pattern draws with per-triangle matrices cost about 0.70 ms/draw at
  both sizes. `[HW]`
- **Pipeline busy status, profiling and throughput ceiling
  `[STATIC][HW]`.** `FE604008` (`VG_SSTSR`) has separate SDK-defined
  bits `STF=0x01`, `VAD_BSY=0x02`, `GPM_BSY=0x04`, `W0BSY=0x10` and
  `W1BSY=0x20`. Hardware reads returned `0x04` at idle and after
  completion, `0x06` (`VAD_BSY|GPM_BSY`) while work-slot geometry
  processing was pending, and `0x14` (`W0BSY|GPM_BSY`) immediately after
  a public path submission while slot 0 pixel processing was still
  finishing; slot 1 was not observed busy. Thus bit 1 tracks vector/edge
  processing, bit 4/5 track work-slot occupancy, bit 2 is set in both
  idle and active states, and bit 0 was never set. `FE602200`
  (`VG_VAD_DEB0R`) read `1`, matching `VAD_CNTENB3` enabled; no associated
  counter readback register address is established. Direct warm direct-list
  stage timing at `160x120` was about 13 `32.768 kHz` ticks
  (`~0.40 ms`) for lock/lookup/estimate/allocation/list-build/execute/
  paint-callback/state-build combined (state build and callback dominate),
  with subsequent S3 completion about 30 ticks (`~0.9 ms`); a one-time
  cold-start wait was much larger. Pixel fill throughput is approximately
  5.9 Mpx/s at `160x120` and 6.8-7.1 Mpx/s at `240x160`, so a full
  `160x120` frame costs about 3.2 ms and a full `240x160` frame about
  5.4-6.5 ms regardless of triangle count. A batched 12-triangle pattern
  path reaches about 2.4-2.9 effective covered Mpx/s; separate pattern
  draws with independent matrices cost about 0.69-0.71 ms/draw
  (`~1.4 ktri/s`). In the same workload an uncached-P3 CPU fixed-point
  rasterizer reached about 1.09-1.10 Mpx/s, so the GPU path is roughly
  5.4x faster on full-screen fills while the per-primitive fixed CPU/
  firmware submission and synchronization cost dominates small-triangle
  workloads. `[HW]`
- **Rendering-control and edge-buffer findings `[STATIC][HW][DOC]`.**
  `FE60208C` (`VAD_EDCLR`) read `1` (`AAENB`) and
  `FE602088` (`VAD_ESCLR`) read `6` (`WCLENB|ADDR_TILING`). Directly
  writing `VAD_EDCLR=0` did not measurably reduce warm benchmark time or
  change pixels, and the retained/display-list path reprograms the same
  state; no AA-off throughput gain is established. `FE6020FC`
  (`VAD_MAXECNTR`), `FE6020F8` (`VAD_MAXECNTSR`), `FE60207C`
  (`VAD_WSTR`) and `FE602078` (`VAD_WBAR`) were observed at runtime:
  `MAXECNTSR=0x1C` (28 edges), `WSTR=0x40` (64 bytes per scanline,
  matching `align_up(8+2*28,64)`), `WBAR` at `0x11084000`/`0x11092000`
  across work slots, and `MAXECNTR` low-12 counts such as `4/0xC` on
  successful small paths and `0x3EE/0x351/0x400` (1006/849/1024) with bit
  31 set on failures. This matches US9672643/JP2013015952A's scanline
  edge-buffer model: `align_up(8+2*E,64)` per scanline, work-buffer bands
  sized by the `0x3800` budget, and intermediate storage/multiple bands
  for antialiasing. The firmware's `N<=444`/aligned `sz<=0x380` guard is
  a 16-scanline band budget check, not the 12-bit hardware
  `MAXECNT=0xFFF` limit; overflowing submissions report hardware count
  values well below 4095. Horizontal subdivision reduces buffer pressure
  but not the dominant per-submission CPU/state/synchronization cost; a
  direct CPU-generated span-buffer route to the pixel stage does exist
  (below), but is slower than hardware geometry for independent
  triangles. `VAD_SYNCWC`, `VAD_SYNCVF` and `VAD_JUMP` exist in the
  RZA1H SDK header but no extracted driver path emits them;
  display-list chaining/hardware dependency use remains unverified.
  `[HW]`
- **Recovered work-buffer layout and direct pixel-stage injection
  `[STATIC][HW]`.** Two `0xE000`-byte work slots are backed at P3
  `0xD1092000` and `0xD1084000` (slot descriptor `+0x10`; `WBAR` readback
  reports `0x11092000`/`0x11084000`). Scanlines are stored in 0x200-byte
  pairs indexed by `pair = y >> 1` at `pair * 0x200`: offsets
  `+0x00..+0x3F` hold eight 8-byte subline headers and
  `+0x40..+0x7F` eight 8-byte edge entries for logical rows `2*pair` and
  `2*pair+1`, each with four vertical AA subsamples at
  `y + (2k+1)/8`. The remaining `+0x80..+0x1FF` of each pair was zero
  for the observed simple paths. Each header is 8 bytes with a zero high
  word and low word at `+0x04` giving the edge coordinate count (`2` for
  one span, `4` for two spans, `0` empty). Edge coordinates are 16-bit
  values right-aligned within the 8-byte entry; a span is
  `(right, left|0x4000)` with the right coordinate un-flagged and the
  left coordinate carrying bit 14 (a single span fills the low word as
  `(right<<16)|(left|0x4000)`; two spans fill all four 16-bit fields
  with the rightmost span first). Coordinates are quantized as
  `q = ceil(x*4 - 0.5)` (round-half-down at quarter-pixel units from the
  exact rational edge intersection at the AA sample y), with spans
  clipped to target x in `[0,4*W]` and rows clipped to target y bounds.
  The pixel stage consumes the header counts (clearing them to `0`) while
  leaving span data; a zero-header buffer draws nothing. Restoring the
  header counts and invoking `0x8C26FA84` with the path bounding-box desc
  and slot index renders the stored spans without executing any vector
  geometry display list. CPU-generated buffers matched hardware path
  output in pixel count and hash for solid triangles (including an
  odd-`ymin` triangle), a single textured triangle, all eight tiled
  translated-texture triangles, and the complete 32-draw benchmark frame.
  For changed paint matrices the fill callback `0x8C28B7A6` and state
  builder `0x8C26F0B2` must still run, and the path matrix mode must be
  restored to `0x1400` before calling them; shader/TX state persists
  across draws when no paint state changes. `[STATIC][HW]`
- **CPU-generated edge-buffer benchmark and blockers `[HW]`.** On an
  eight-triangle, four-frame (32-draw) independently textured `160x120`
  workload, the normal path-draw baseline measured 1094 ticks total
  (`33.4 ms`, ~0.96 ktri/s in the same measurement loop; earlier
  separate-draw measurements were ~1.4 ktri/s). The CPU-generated-buffer
  path was pixel-identical but measured 2111 ticks (`64.4 ms`, ~0.50
  ktri/s): 1116 ticks (53%) in CPU span generation and writes to the
  uncached P3 work area, 254 ticks (12%) in per-draw state callback plus
  `0x8C26FA84` submission, 331 ticks (16%) waiting for pixel `S3`
  completion, and the remainder in matrix/guard/wrapper work. Even with
  zero CPU-generation cost the residual path is ~995 ticks (~0.95 ms per
  draw, ~1.05 ktri/s), only ~10% faster than the same-loop baseline and
  below the earlier ~1.4 ktri/s result. Vector geometry is therefore not
  the dominant cost for small independently textured triangles;
  per-draw state/synchronization and, for CPU-generated buffers, writing
  per-subline headers and spans to uncached P3 memory dominate. The
  recovered format covers tested single-span and two-span scans at
  `160x120`; larger edge counts, general multi-contour paths, left/top
  clipping, and coverage/mask interactions are not exhaustively decoded,
  and no batched multi-triangle independent-texture submission was
  established. `[HW]`
- **Raw FIFO draw sequence, two-slot batching and rectangle behavior
  `[STATIC][HW]`.** The per-draw sequence emitted by `0x8C26FA84` is:
  write `FE60400C = 1 << slot`, then FIFO words
  `A0010020 {slot+0x10, slot+0x08}`, `A0000054 {slot}`, `D8000000`,
  packed min `(x0<<16)|y0`, packed max
  `((x1-1)<<16)|(y1-1)`, and `0x080080A6`. RZA1H `render` variants use
  the same `D8000000` plus packed bounds with `08008002/06/22/26/86`
  and `finish`/`finishAsync` append one raw `0` FIFO word. Direct raw
  `D8000000` sequences without a valid edge work buffer drew no pixels
  for all tested variants (`A6/22/26/02/06/86/66/00`); rectangle
  primitives still consume work-buffer span coverage and must be fed
  CPU-generated rectangle spans. The direct 9-word sequence reproduced
  hardware triangle output pixel-exactly. Queuing two raw draws using
  the two work slots before one raw-`0` fence was pixel-exact against
  single-draw fencing. On 64x48 batches: 16 rectangle draws were
  81 ticks (`2.47 ms`, ~6.5 krect/s, 3.57 Mpx/s effective coverage) with
  one draw/fence and 76 ticks (`2.32 ms`, ~6.9 krect/s, 3.81 Mpx/s)
  with two draws/fence (completion wait 60 -> 48 ticks); eight textured
  triangle draws were 265 ticks (`8.09 ms`, ~0.99 ktri/s, 0.68 Mpx/s)
  with one draw/fence and 244 ticks (`7.45 ms`, ~1.07 ktri/s,
  0.74 Mpx/s) with two draws/fence (completion wait 38 -> 21 ticks;
  CPU generation unchanged at 127 ticks and submission ~96 ticks).
  Batching amortizes only the completion fence; CPU span generation and
  per-triangle state refresh still dominate. `[STATIC][HW]`
- **Genuine AA-disable via work-list patch `[HW]`.** Patching the single
  path-list register write `0x1900208C` payload from `1` to `0` made
  `VAD_EDCLR` read back `0` before and after the draw. The enabled AA
  triangle produced 668 non-background pixels: 549 pure fill pixels and
  119 blended edge pixels. With the patched list, `VAD_EDCLR` stayed `0`
  and the draw produced zero non-background pixels (unchanged background
  hash), with no hard-edge coverage alternative. Writing `EDCLR=0`
  before the unmodified list was overwritten back to `1` by the list and
  reproduced the AA result. Thus clearing `VAD_EDCLR.AAENB` in this path
  removes edge coverage entirely rather than producing faster
  non-antialiased coverage; no AA-off performance mode was found. `[HW]`
- **Validated IFC/SFC clock-profile scaling `[HW]`.** Applying only
  stock `0x0F202203`, `IFC=1/SFC=2` `0x0F102203`, and `IFC=1/SFC=1`
  `0x0F101203` while interrupts were masked (with stock restored and
  CPG/BSC/MSTPCR verified after each) gave pixel-identical results on
  the same raw-FIFO workloads. Sixteen rectangle draws: 76 ticks
  (`2.32 ms`, ~6.9 krect/s, 3.81 Mpx/s) stock, 64 ticks (`1.95 ms`,
  ~8.2 krect/s, 4.51 Mpx/s) at IFC=1/SFC=2, and 52 ticks (`1.59 ms`,
  ~10.1 krect/s, 5.57 Mpx/s) at IFC=1/SFC=1; span generation was
  24/13/11 ticks and completion wait 48/48/37 ticks. Eight textured
  triangle draws: 244 ticks (`7.45 ms`, ~1.07 ktri/s, 0.74 Mpx/s)
  stock, 156 ticks (`4.76 ms`, ~1.68 ktri/s, 1.16 Mpx/s) at
  IFC=1/SFC=2, and 146 ticks (`4.46 ms`, ~1.80 ktri/s, 1.24 Mpx/s) at
  IFC=1/SFC=1; CPU generation was 127/65/64 ticks, state+submission
  96/70/65 ticks, and completion wait 21/21/16 ticks. IFC is the main
  gain for CPU generation and submission; SFC gives a smaller further
  gain in memory/submission/completion. Even the best profile remains
  below 2 ktri/s for independently textured triangles, with CPU span
  generation, uncached P3 writes, and per-triangle state upload
  dominant; no order-of-magnitude path was found. `[HW]`
- **Work-buffer-free direct rectangles and raw `D800` reconciliation
  `[STATIC][HW]`.** The earlier failed raw-rectangle experiment omitted
  the per-draw setup performed by `0x8C26EDE0`. That helper takes the
  destination descriptor and packed colour, uploads the colour/alpha
  floats (`0x8C26E6E0`), installs the simple fill pixel program
  (`0x8C26EADE`, `0x8C26EA40` with RMR0 payload `0x80001000` =
  `DSTENDENB|DWENB`, matching SDK `setFill`), and is followed by
  `0x8C26EE5E` emitting raw `D8000000`, packed min, packed max and
  `0x08008022`. Calling `0x8C2747BC`, calling `0x8C26EDE0` +
  `0x8C26EE5E`, and emitting the same four raw FIFO words after
  `0x8C26EDE0` all produced identical 24x22 fills (`528` pixels, same
  hash) with both work buffers zeroed and still zero afterward
  (`NZ0=NZ1=0`): direct rectangles do not read or write work-buffer
  spans. On a 64x48 target, eight non-overlapping 12x16 rectangles
  produced identical pixels with one setup/fence per draw (`25` ticks
  total: `16` submit, `9` wait) and with one setup plus eight floor-level
  `0x8C26EE5E` emissions before one fence (`4` ticks total: `2` submit,
  `2` wait). A larger stock-side 64-batch workload of 512 rectangles
  (98,304 covered pixels) was pixel-identical (hash `0x69B043C5`) and
  took `207` ticks (`6.32 ms`, ~81 krect/s, 15.6 Mpx/s) stock, `193`
  ticks (`5.89 ms`, ~87 krect/s, 16.7 Mpx/s) at `IFC=1/SFC=2`, and
  `177` ticks (`5.40 ms`, ~95 krect/s, 18.2 Mpx/s) at `IFC=1/SFC=1`,
  with masked interrupts, direct `FE604018` completion polling, and
  full clock restore. `[STATIC][HW]`
- **Genuine non-AA path rendering through `VG_RENDERING_QUALITY`
  `[STATIC][HW]`.** The `0x1103` context parameter accepts `0x1200`,
  `0x1201` and `0x1202` and stores the value at `ctx+4`; the initialized
  value is `0x1202`. The fill-state builder `0x8C28B812` stores
  `(ctx+4 == 0x1202)` at fill-state `+8`, and `0x8C26F0B2` sets
  `RMR0_AAENB` (`0x20000`) only when that field is nonzero. Hardware
  confirmed the corresponding split: with `0x1202`, `VAD_EDCLR` read `1`,
  a 64x48 solid path triangle produced `1726` pure + `77` blended edge
  pixels (1803 non-background), and pattern fill also produced blended
  edges; with `0x1200` or `0x1201`, `VAD_EDCLR` read `0`, the same solid
  triangle produced `1771` pure and `0` blended pixels (hard edges, still
  rendered), and pattern fill produced the matching hard-edged coverage.
  Both values were pixel-identical to each other on the tested paths;
  the difference between `0x1200` and `0x1201` was not isolated. On
  repeated 64x48 single-triangle path draws (8 draws): solid fill took
  `93` ticks (`0x1200`) / `90` ticks (`0x1201`) versus `112` ticks
  (`0x1202`), with completion wait `18-19` versus `43` ticks; pattern
  fill took `157`/`155` ticks versus `165` ticks, with wait `60` versus
  `69`. Thus context quality disables AA coherently in the shader and
  RMR0/EDCLR state, unlike the earlier EDCLR-only work-list patch. `[STATIC][HW]`
- **Image modes `0x1F01`/`0x1F02` work on the selector-66 path, which
  uses a work-slot edge buffer `[STATIC][HW]`.** Context parameter `0x1105`
  (`VG_IMAGE_MODE`) accepts `0x1F00` (normal), `0x1F01`
  (`VG_DRAW_IMAGE_MULTIPLY`) and `0x1F02` (`VG_DRAW_IMAGE_STENCIL`) and
  stores the value at `ctx+8`. Static inspection of `0x8C26F0B2` shows
  distinct image-mode branches: `0x1F01` invokes `0x8C27C998` (with
  optional `0x8C27CAD0`/`0x8C27CC76`) while `0x1F02` invokes
  `0x8C27D162` (with optional `0x8C27CAD0`), and `0x8C28B812` loads the
  active paint via `0x8C28B5F4` whenever image mode is not `0x1F00`.
  Pattern paint resolves its texture descriptor through the pattern
  object's `+0x58` owner pointer to `+0x28`; a proper surface object must
  provide both the object fields and that owner link. With both work
  buffers zeroed before a selector-66 `0x1F01` reference draw, hardware
  read back `NZ=0x120` nonzero words in the work slots, `MAXE=2` edges
  in `FE6020FC`, `WSTR=0x40`, and `ED=1`; the draw itself was pixel-exact
  (`MIS=0`, `PX=0x49D` on a 96x72 target, hash `EEA8D3B9`). Selector-66
  image draws therefore depend on work-slot span coverage; the earlier
  `layout` label "work-buffer-free" for this path was incorrect.
  With a 64x64 A8 triangle mask (`format 0x0B`, 8 bpp, negative stride,
  alpha bytes `0xFF` inside / `0x00` outside; `1144` covered pixels in
  64x48) and the RGB565 pattern as image source:
  - `0x1F01` MULTIPLY with image = RGB565 pattern and paint pattern = A8
    mask produced pixel-exact results: all `1144` inside-mask pixels
    matched the source pattern and all `1928` outside pixels remained
    background (no black overdraw; hash `0x5694AE75` with the
    deterministic test pattern). A 64x64 RGB565 white/black mask also
    multiplied correctly (`1144` pattern pixels inside, `1928` black
    pixels outside) but A8 preserves the destination outside the mask.
  - `0x1F02` STENCIL with image = A8 mask and paint pattern = RGB565
    pattern produced the same pixel-exact result (`1144` pattern pixels
    inside, `1928` background outside, identical hash to the MULTIPLY
    case). Roles matter: STENCIL with image = RGB565 pattern and paint =
    A8 mask gave modified interior values (`18` exact pattern matches),
    and MULTIPLY with image = A8 mask and paint = pattern did not
    reproduce the pattern.
  - Independent matrices are available, with compensation: the image
    matrix `0x1401` transforms the image source and also participates in
    the pattern-paint transform; the fill-paint matrix `0x1402` composes
    on top. For MULTIPLY, image matrix diag(2,2) plus fill matrix
    diag(0.5,0.5) kept the mask at its original `1144` pixels while
    matching `pat(x>>1,y>>1)` at all `1144` pixels (`P2=1144`); image
    selector-25 translate `(4,2)` plus fill translate `(-4,-2)` kept the
    mask fixed and matched `pat(x-4,y-2)` at all `1144` pixels. For
    STENCIL, image identity plus fill diag(2,2) kept the mask at `1144`
    pixels while scaling the pattern (`P2=1144`); image diag(2,2) plus
    identity fill gave `1412` covered pixels with `pat(x>>1,y>>1)`
    matching all of them. Both matrices therefore provide independent
    pattern and mask geometry once compensated.
  - `VG_BLEND_DST_IN = 0x2004` and `VG_BLEND_MULTIPLY = 0x2005` are
    generic blend modes, distinct from image-paint multiplication;
    testing `0x2004` does not exercise the `0x1105 = 0x1F01` path.
  - The earlier 32-draw stock measurement (`931` ticks, ~`1.13 ktri/s`)
    was a selector-66 per-draw sequence, so its rasterization used
    work-slot spans (the reported submission/wait split still measures
    that selector-66 path, not a work-buffer-free path).
  - **Direct work-buffer-free textured triangles** `[STATIC][HW]`.
    A raw `D8000000` rectangle renders an A8-masked, RGB565-textured
    image without work-buffer spans when the pixel state is set to
    `RMR0=0x80121111`, `ESR0=0x1818`, `ESR1=0x001C`; the selector-66
    reference state `RMR0=0x80121151` has `WRENB` (`0x40`) set and raw
    `D800` draws nothing under that bit. Coordinate setup uses the
    DY800 `0x8C26E3AA` source/mask packet emitter with rectangle-local
    coordinates, a one-pixel mask rectangle margin, and the mask
    rectangle origin at the bbox origin; the captured `0x1F01` image
    program is re-uploaded before the raw `D800`. The pattern matrix
    (`0x1401`) and independent fill-paint/mask matrix (`0x1402`) drive
    TX0 and TX1 respectively. TX0 receives two raw IEEE-754 fractional
    offsets via `A001080C` (`US0R0=0x2080C`, `VS0R0=0x20810`); the
    offsets are applied after the linear coordinate transform and are
    floor-sampled (`texel = floor(linear_columns * local_xy + offset)`).
    Hardware defaults read back as `US0R0=VS0R0=0.5f` and
    `RWSR0=1.0f`; `US0R0` shifts U, `VS0R0` shifts V, and the offsets
    affect TX0 only (the TX1 mask is unaffected). Adding the linear map
    of the rectangle-local origin to the translation in `A001080C`
    reproduces screen-space affine sampling exactly. With a
    screen-space identity A8 (`0x0B`, 8 bpp) triangle mask and an
    RGB565 source, rotation, shear, scale, translation and combined
    affine TX0 transforms are pixel-exact across a 96x72 target (all
    6912 pixels), and the work buffers remain zero before and after the
    draw. Non-identity affine mask transforms are not pixel-exact
    through this path because TX1 has no fractional offset register;
    the mask remains a linear-only transform while TX0 can carry a
    fractional offset. Direct draws complete through a fresh S3 event
    bit after a FIFO zero fence; `US0R0/VS0R0` and the
    EDCLR/mode/shader state restore to their pre-test values. On the
    same identity-mask affine-texture workload, pixel-identical to
    selector 66, direct raw submission took about `0.63 ms/triangle`
    (2.56 ms for 4, 5.07 ms for 8, 10.10 ms for 16 triangles,
    ~1.6 ktri/s) versus about `2.57-2.60 ms/triangle` (10.41 ms/4,
    20.60 ms/8, 41.14 ms/16, ~0.39 ktri/s) for serialized selector-66
    draws, about `4.1x` faster. A8 triangle-mask generation plus cache
    clean/upload costs about `3.76 ms/mask`; including that work for
    every triangle gives about `4.34 ms/triangle` direct versus
    `6.34 ms/triangle` selector 66 (about `1.46x`). Direct batches are
    submitted in credit-sized chunks (about 101 FIFO words per triangle
    with the 27-word captured program, four triangles per `0x1B7`
    credit grant) with an S3 fence between chunks. `[STATIC][HW]`
  - Hardware support for simultaneous TX0/TX1 sampling in a custom
    persistent pixel shader is not disproven: `RMR0` exposes independent
    TX0/TX1 enables, the shader ISA has texture inputs `T0..T3` and
    multiply/MAC operations, and the firmware's `0x1F01`/`0x1F02` stages
    generate combined image+paint programs. A hand-built persistent
    pixel shader was not verified; that remains an implementation avenue.
    `[STATIC][HW]`

## 6. Capability summary `[STATIC][SDK][DOC]`

The R-GPVG stack is an OpenVG/2D vector engine target; its
programmability is the internal generated pixel/vertex program pair.

| Capability | Observation | Evidence |
|---|---|---|
| Path fill/stroke | Geometry builders, 64-bit vertex/path programs, stroke/fill coordinate records, coverage shaders | present `[STATIC][SDK]`; OpenVG requires it `[DOC]`; fill mode `2` exercised on hardware `[HW]` |
| Polygons / triangle-like primitives | CPU-side whole-path builder `0x8C27AAC8` (estimator `0x8C27AA64`) with chunked fallback `0x8C27AD6C`/`0x8C27B1E6` (`0x8C27ACD0`/`0x8C27B198`), plus path shader stages `0x8C27C07E`/`0x8C27C87C`/`0x8C27C8DC`; selector `50` draws path objects as fill (`0x8C281912`) or stroke (`0x8C281C64`) | polygons are represented as path objects; compound triangle path fill exercised on hardware with error `0x1002` on large batches `[STATIC][HW]` |
| Image draw/blit | `0x8C26E3AA`, surface descriptors, image draw/transform builders, RGAH `bitBlt`/`drawImage` equivalents; image modes `0x1F00/0x1F01/0x1F02` | present `[STATIC][SDK]`; normal draw and A8-mask multiply/stencil textured triangles pixel-exact `[HW]` |
| Affine transform | 3x3 float matrix register packets (`0x30F0/...`), `0x8C26E3AA` scale/rotate mode words | present `[STATIC][SDK]` |
| Projective transform | RGAH `RGAH_projective` and `vshader_rect_projective`; DY800 matrix/vertex-program machinery supports 3x3 matrix writes in image mode `0x1401`, and normal image draw `0x270FAA` contains a projective corner-denominator check before list building | present for single-image quads at input/transform level `[SDK][STATIC]`; selector-66 projective output matches pixel-centre inverse homography except boundary AA pixels `[HW]`; path pattern paint is affine-only through firmware matrices, and raw 3-word UVPERSENB path-fill injection is not yet verified `[STATIC][HW]` |
| Alpha blending / compositing | `A00300F0` color/alpha packet; many blend/composite generators; RGAH blending modes; OpenVG compositing | present; exact blend equations not decoded `[STATIC][SDK]` |
| Alpha mask | `0x8C278CB2` accepts 1/2/4/8-bit mask depth; `E7EA` expands bit masks; surface formats `0x6/0xA/0xB..0xE` accepted on mask path; A8 (`0x0B`, 8 bpp) pattern surface works with `VG_DRAW_IMAGE_MULTIPLY`/`STENCIL` | planar alpha mask `[STATIC]`; work-buffer-free A8-masked textured triangles pixel-exact `[HW]` |
| Gradients/LUT paints | `A0FF2000` uploads 256 words from four byte arrays or 32-bit words; RGAH gradient-mask samples | present at data path level `[STATIC]` |
| Antialiasing | `0x8C27C8DC`/`0x8C27E21C`/`0x8C27E504`/`0x8C27E8CE` coverage/AA stage words; SDK `pshader_antialiase` `0xC0A08820`; `VAD_EDCLR.AAENB=1` at init; RGAH quality enums | present `[STATIC][SDK]`; context rendering quality `0x1200/0x1201` gives hard-edged non-AA output, `0x1202` gives AA (ED=1, blended edges); raw `EDCLR=0` patch alone blanks coverage `[HW]` |
| Image filtering | 2D `0x8C27E21C` and separable `0x8C27E504` convolution programs with kernel-table upload `A0002000` through `0x27037C` | present `[STATIC]` |
| Texture addressing | TX0/TX1 register pages with wrap/compare fields; `RTIP_VG_TXCLR0_*` wrap modes `TMU_*`/`TMV_*` | present `[STATIC][SDK]` |
| Shader and display-list control | Shader programs are generated internally (`pshader`/`vshader` generators) and uploaded with fixed opcodes; internal `VG_GPU_*` strings at `0x8C299BD0..0x8C299E68` cover init/lock/unlock, fill-list and display-list handling (`VG_GPU_COUNT_FILL_LIST`, `VG_GPU_ALLOC_DISPLAY_LIST`, `VG_GPU_SET_FILL_LIST`, `VG_GPU_EXE_DISPLAY_LIST`, `VG_GPU_START_DRAWING`, `VG_GPU_WAIT_DL_READY`, `VG_GPU_GET_RENDERING_RECT`, `VG_GPU_DRAW_RECT`, `VG_GPU_FREE_DISPLAY_LIST`); `VG_EXTENSIONS` at `0x8C299E90` lists `VG_KHR_EGL_image`, `VG_RE_query_resource`, `VG_RE_reset_gpu_resource` | internal generated program pair and display-list control `[STATIC]` |

The Renesas SH7734 R-GPVG chapter is not public; the entries above
summarize the DY800 image and public SDK evidence.

### 6.1 Path and polygon protocol facts `[STATIC]`

- Path command-stream processing and coordinate records are prepared on
  the CPU (`0x8C279B82`/`9C50`, `0x8C27A2A4`/`0x8C27A3C6`,
  `0x8C27AD6C`/`0x8C27B1E6`) and emitted as path records
  (`0x5901`/`0x5902` coordinates, `0x5800` path commands,
  64-bit vertex-program block entries). Selector `50` (target
  `0x8C282F7E`) is the draw entry; `0x8C282320` maps paint modes
  `1/2/3` to table `0x8C29A54C` entries `0/1/2`: stroke `0x8C281C64`,
  fill `0x8C281912`, and fill+stroke `0x8C281FD4`. The primary fill/
  stroke/fill+stroke handlers estimate with `0x8C27AA64` and build with
  `0x8C27AAC8` (modes 2/1/3); on work-slot status `1` fill falls back
  to `0x8C281A56` (estimator `0x8C27ACD0`, builder `0x8C27AD6C`) and
  stroke to `0x8C281DEE` (estimator `0x8C27B198`, builder `0x8C27B1E6`).
  Selectors `72..78` are path/segment object and glyph-array helpers;
  selectors `74`/`75` write six-word `{object, flags, x0, y0, x1, y1}`
  segment records, and `77`/`78` draw those records through
  `0x27933C`. Path command operand helpers `0x8C27A2A4`
  (8-bit stream) and `0x8C27A3C6` (16-bit stream) consume arbitrary
  opcode bytes from the path structure and emit `0x58000000|opcode`
  plus operand words. The composite vertex/path program is built once
  during initialization (`0x8C279A38`/`0x8C2956CC`/`0x8C29893C`).
- `0x8C26F0B2` modes `0x1B01`/`0x1B02` emit vertex data through
  `0x8C26E76E` (`A0xx2000`/`A0xx0638`, `A0010630`, `A000030C`) and
  select the fixed interpolation/format shader stages
  (`0x8C27C87C`/`0x8C27C8DC`; image-sourced paths add
  `0x8C27C07E`/`0x8C27C850`/`0x8C27C650`/`0x8C27C242`/`0x8C27BFF2`).
- `0x8C26F0B2` mode `0x1B03` is the image/pattern-paint branch (for
  example an image-sourced path fill). Paint-object classification
  `0x8C28B54C` returns the stored paint type unchanged when it is not
  solid `0x1B00` (or `0x1B01`/`0x1B02`) and the paint pattern pointer at
  `+0xBC` is nonzero; `0x1B03` then emits the pattern/source surface
  state and the image-source shader stages. Selector `57` attaches the
  pattern source surface at paint `+0xBC` and adjusts its reference
  count; clearing requires a null pattern handle. Paint creation
  (`0x8C274A2E`) initializes the type to `0x1B00` and the pattern
  pointer to zero.
- `0x8C27037C` is a separate filtered-image stage: it uploads kernel
  data through `A0002000` and selects `0x8C27E21C` (2D kernel) or
  `0x8C27E504` (separable kernel); it is called by the filtered image
  path `0x8C277D30`, not by the path fill/stroke builders.
- The observed primitive/model set consists of path records, rectangular
  image operations, solid/gradient/LUT fills and planar masks; a
  three-vertex path is a path record. Texture coordinate state comes
  from the TX0/TX1 register pages and transform/descriptor fields, and
  image filtering is performed by the convolution programs above.

## 7. Direct MMIO protocol contract `[STATIC]`

The following summarizes the hardware/software state that constrains
direct MMIO access to `0xFE600000` and lists the fields still requiring
hardware measurement.

### 7.1 Observed ownership, bring-up and state contract `[STATIC]`

- The OS brings up the graphics library during system init
  (`0x8C023494` → `0x8C26C674` guarded by `0x8C6B42E4`) and tears it
  down through `0x8C02365C` → `0x8C26C6BC` → `0x8C26D7A4`. Library entry is
  through internal firmware callers. The library keeps global state at
  `0x8C6AE4E4` (shader generator), `0x8C6AE580` (work-list arena),
  `0x8C6ADF10` (two work-slot records), `0x8C6ADF48` (driver/sync
  state), `0x8C6AE478` (packet credit), etc.
- The GPVG ISR is attached through the OS service dispatcher
  (`0x8C172E00`) for service IDs `0x780/0x7A0/0x7C0` and detached with
  `0x8C172EA6`; `0x8C6B42D0` holds the handler pointer and `0x8C6B42CC`
  the attached flag. The status/event-state flow is described in
  section 1.5.
- Initialization order: `+0x4004 = 0`; read/store `+0x4010`; program
  `+0x20064=0x1FF`, `+0x20068=0xFB`; read `+0x4018` and clear via
  `+0x401C`; register the ISR and set `+0x4014=0x74F`; run `0x8C26EB14`
  (zero programs, raw zero, synchronization helper, `+0x4024` bit
  4/5/6 sequence); run `0x8C26EC44` (generator init, auxiliary
  `0x9F00`/`0x8F00` upload, 12-word state sequence); allocate the
  `0x3080`-byte template via `0x8C29FB34` and build it with
  `0x8C27A7BE`; upload auxiliary/main programs. `0x8C26EB14` waits on
  `S3` bit 0 and `0x8C26EC44` waits on `S5` mask `0x124`; both depend on
  the running status/event service.
- Work/display-list memory in the firmware is drawn from the P3 pool
  `0xD1000000..0xD10A0000` (base 32-byte aligned, first graphics pools
  64-byte aligned). Work slots are `0x1C`-byte records at
  `0x8C6ADF10`/`0x8C6ADF2C`; display lists are carved from the `0x4000`
  pool (observed arena `0xD107DB80..0xD1081B80`); execution writes the
  base to `+0x2070`, `ptr & 0xE0000000` to `+0x4020`, and
  `0x107 | (index << 3)` to `+0x2000`.
- Surface descriptors require 32-byte-aligned base and stride, stride
  in `(-0x2001,0x2001)`, `desc+0x20 & 0x1F == 0`, and normal surfaces
  reject formats `0xC/0xD/0xE`. Both descriptor address fields
  (`+0x1C`/`+0x20`) hold the same P3 pool address. The P3 pool is TLB
  identity-mapped with `PTE.C=0`; GPU paths rely on that uncached mapping
  for coherence.
- The software FIFO credit count is `0x1B7` in the initial image,
  refilled to `0x104` after an underflow wait; `0x8C26EC44` writes
  `0x1FF` before its own direct sequence. The credit-refill wait uses
  `S5` mask `0x124` and blocks without the ISR/status service.
- Complete GPU context state includes `0x8C6ADF48..+0x104`, work-slot
  records, pool allocator lists/counters, credit `0x8C6AE478`, shader
  generator/streams, `+0x2200`, `+0x2070/+0x4020`, and the GPU registers
  listed in section 7.3, all held in place in P1 globals and GPU
  registers.

### 7.2 Observed compact packet sequences for solid rectangle and RGB565 blit

The sequences below are the packet subsets emitted by the observed
`0x8C270FAA`/`0x8C27021C` paths.

**Solid rectangle (`0x8C270FAA` → `0x8C26F0B2` mode `0x1B00` → `0x8C26FA84`)**

> This paint branch is selected only when image mode `ctx+8` is not
> normal `0x1F00`; normal image mode uses the `0x7FFFFFFF` sentinel
> image-draw path rather than this mode `0x1B00` paint branch.

1. Initialize state (`A0000054`, `A0000024`, `A0010130`,
   `A0000110`, raw `0x09000000`/`0x08008000`/0) and upload a valid
   identity/zero auxiliary and main program pair (`0x9F00`/`0x8F00` and
   `0x9000`/`0x8000` packet streams; two zero terminators per stream).
2. Send `A000020C {0}`; configure the destination surface with
   `A0020010 {desc+0x1C, desc+0x14, normalized format word}`.
3. Optionally send `A0010028` (mask/surface pair) when a mask exists.
4. Send the colour/alpha floats with `A00300F0` (four floats divided by
   255; packet order byte0, byte3, byte2, byte1).
5. Set mode with `A0000110`/`A0000040` and upload the pixel program
   with the paired `0x9000`/`0x8000` streams (observed order in
   `0x8C26F0B2`: `0x8C26EA40` then `0x8C26EADE`); the observed path also
   builds display-list/state registers through `0x8C27B400` and executes
   them with `0x8C27A98A`.
6. For the work-slot fill group: write `FE60400C = 1 << slot`; send
   `A0010020 {slot+0x10, slot+0x08}`, `A0000054 {slot}`, raw
   `D8000000`, packed min/max rectangle words, raw `0x080080A6`.
7. Completion is signalled through status bit `0x001`/state `S3`.

**RGB565 image draw (`0x8C27021C` / `0x8C26E3AA`)**

1. Descriptor format: SDK `PIXEL_FORMAT_RGB565 = 3` with bpp `0x10`;
   `0x8C26E116(3)` returns normal form `0x10`; `0x8C26E2C0` keeps low
   format bits `3`, sends `A0020010`, and returns `0x18`; `0x8C26E3AA`
   returns `0x1800` for bpp 16 selector 0.
2. `0x8C27021C` sends destination `A0020010`, sets the shader normal
   form (`+0x08=0x10`, `+0x04=source normal`), then calls `0x8C26E3AA`.
3. `0x8C26E3AA` emits, in order: optional 4-word transform packets
   `A0030228` + `A0030244` (selector `+0x100`: `A0030328` +
   `A0030344`), the coordinate packet pair `A001021C`/`A0010238`
   (computed 2-word form) or `A002021C`/`A0020238` (3 words when the
   `0x40` flag is set), and the final 7-word draw packet
   `A0060200`/`A0060300` with payload `{desc+0x1C, desc+0x14,
   desc+0x04, mode, ((w-1)<<16)|(h-1), (x<<16)|y, extra}`.
4. `0x8C27DA46` appends destination-format clamp/convert shader words;
   the paired streams are uploaded with `A0xx9000`/`A0xx8000`.
5. Commit with `A0000110 {0x80001001}` and `A0000040 {0x1818}` for a
   plain RGB565 selector-0 draw. Colour-matrix blits use
   `0x8C278174`/`0x8C26FF9C` with auxiliary half-float coefficients;
   geometric/projective image draws use selector `66` and image-matrix
   mode `0x1401` through `0x270FAA`/`0x27B400`; kernel-filtered draws use
   `0x8C277D30` with `0x8C27037C`, the
   `A0002000` kernel upload, and the `0x8C27E21C`/`0x8C27E504` kernel
   program pair.

### 7.3 Status, event and completion state `[STATIC]`

- The driver ISR `0x8C26CE40` reads `FE604018`, masks with
  `state+0x24` (`0x74F` initially), acknowledges through `FE60401C`,
  switches mask/phase on status `0x40` (`0x73F`, `FE620064=0x7F`,
  `FE620068=0x1FF`) and `0x30` (`0x74F`, `FE620064=0x1FF`,
  `FE620068=0xFB`), and accumulates status groups into event states:
  `0x104` → `S5` (`+0x14`, with phase bit `0x20`), `0x001` → `S3`
  (`+0x10`, callback at `+0xC4`), `0x60A` → `S4` (`+0x0C`).
- `0x8C26DFE8` waits for `S3` bit 0 with all-bits mode and then clears
  `S3`; `0x8C26DDA8` waits for `S5` mask `0x124` with any-bit mode and
  returns the accumulated pattern; `0x8C26DC94` waits for `S4` mask
  `0x40A` with any-bit mode and tests bit `0x200`. Every wait uses an
  infinite timeout (`0xFFFFFFFF`).
- Wait termination depends on the ISR updating the event state (or an
  explicit state write/callback). The ISR is the sole reader of
  `FE604018`; writes to `FE60401C` alone leave the event-state patterns
  unchanged.
- `0x8C26D7A4` teardown disables `FE604014`, frees the five pools and
  work template, restores default configuration (`key1=0x110`,
  `key2=0x100`, `0x10=0x4004`, `0x20=0x84`, `0x100=0x1400`) and
  unregisters the ISR. It is not a hardware reset and does not restore
  `+0x4004`, the `+0x4024` bits, or shader program banks.

## 8. Public RZA1H archive macro/register comparison `[STATIC][SDK]`

The public RZA1H archive `libRGAH.a` (RZA1H/SH7268-class, GCC 4.9.3,
DWARF5 macro sections) records 934 unique macro definitions in
`.debug_macro`: 313 driver macros (`RTIP_*`, `RGAHDRV_*`, `RGAH_*`,
`VG_REG_*`) plus compiler-provided macros. They include the
authoritative shader encoders, `VG_REG_*` register constants and
`RTIP_*` packet/flag macros. The shader layout description is in 3.2.

### 8.1 RZA1H register/packet map found in macros and `rgahdrv.o`

`RGAHDRV_VG_WTREG32(addr,n)` is
`0xA0000000 | ((n-1)<<16) | (addr & 0xFFFF)`; FIFO payloads are written
to `RTIP_VG_BASE+0x4000` (`0xE8104000` on RZA1H). The header low 16 bits
are the register-page offset, so `A0050200` writes six words at
`0x20200..0x20214`.

| Offset | RZA1H macro/evidence | Notes |
|---:|---|---|
| `0x20000` | base page | `T0BAR` at `0x20200` |
| `0x20020/24` | `VG_WBAR`/`VG_WSTR` | direct init/fill writes observed |
| `0x20040` | `VG_ESR0` | mode/status packet `A0000040` |
| `0x20044` | `VG_ESR1` | TX1 input bits `0x1..0x10`; header names the TX0 register page |
| `0x20054` | `VG_GCLR` | `A0000054` |
| `0x20110` | `VG_RMR0` | TX0 enables `0x1/2/4/8`; TX1 `0x100/200/400/800`; init writes 0 |
| `0x20200` | `VG_T0BAR` | texture base/stride/format block starts here |
| `0x20204` | `VG_T0STR` | stride = width*bpp |
| `0x20208` | `VG_T0DFR` | format word selected by bpp/format lookup |
| `0x2020C` | inferred `TX0CLR0` | `set_src` writes `0x80000011` here; control comes from the `RTIP_VG_TXCLR0_*` flags |
| `0x20210` | inferred TX0 size | `((w-1)<<16)\|(h-1)` in `A0050200` |
| `0x20214` | inferred TX0 origin | `(x<<16)\|y` in `A0050200` |
| `0x20218` | `VG_TX0FCOLORR` | init presets `0xFFFFFF00`; DY800 7-word final packet writes +0x18 |
| `0x2021C` | `VG_TX0DUXR` | 3-word vector `0x2021C..0x20224` |
| `0x20228` | `VG_TX0UXCMPR` | pair `0x20228/0x2022C` written in repeat tiling |
| `0x20238` | `VG_TX0DUYR` | 3-word vector `0x20238..0x20240` |
| `0x2024C` | `VG_TX0VYCMPR` | pair `0x2024C/0x20250` written in repeat tiling |
| `0x20230`, `0x20244` | `VG_TX0VXCMPR`, `VG_TX0UYCMPR` | header-defined compare registers; repeat-path coordinate pair covers the active axis |
| `0x20300..` | TX1 analog inferred from DY800 `A0060300` packets | RZA1H `set_src` emits TX0 pages; `setFillGradient` uses raw offsets `0x2030C`, `0x20604`, `0x20614`, `0x20620`, `0x20630`, `0x20638` |

`RTIP_VG_TXCLR0_*` defines wrap modes (`TMU_FILL/PAD/REPEAT/REFLECT =
0/0x10/0x20/0x30`, `TMV_FILL/PAD/REPEAT/REFLECT = 0/1/2/3`) and flags
`UVPERSENB=0x80000000`, `IPMENB=0x100`, `UXCMP0ENB=0x800000`,
`UYCMP0ENB=0x80000`, `VXCMP0ENB=0x200000`, `VYCMP0ENB=0x40000`.
The extracted `set_src` dispatch is: if `tiling == RGAH_TILE_REPEAT (1)`,
emit the repeat identity/CMP pair `A001021C {1.0f,0}`, `A0010238
{0,1.0f}` and `A0010228 {w, 1-w}`, `A001024C {h, 1-h}`; otherwise check
`driver.matrix.status` bit 1, emitting 3-word `A002021C`/`A0020238` when
set (matrix components `[0x60,0x6C,0x78]` / `[0x64,0x70,0x7C]`) or
2-word `A001021C`/`A0010238` when clear (`[0x60,0x6C]` / `[0x64,0x70]`).
The repeat path writes the `UXCMPR`/`VYCMPR` pair; `VXCMPR`/`UYCMPR`
values come from hardware defaults and the per-axis compare layout.

### 8.2 DY800 vs RZA1H packet differences

- RZA1H `set_src` final packet `A0050200` writes six words to
  `0x20200..0x20214`. DY800 `0x8C26E3AA` emits `A0060200`/`A0060300`
  with seven words `{desc+0x1C, desc+0x14, desc+0x04, mode,
  ((w-1)<<16)|(h-1), (x<<16)|y, extra}`. The extra word is `0` in most
  callers; in `0x8C26F0B2` pattern-paint call sites it is the fill-state
  raw colour word at `fill_state+0x60`. Under the RZA1H register map the
  seventh word lands at `0x20218` (`VG_TX0FCOLORR`), matching the
  colour/foreground register word.
- DY800 `0x8C26E3AA` receives a channel/selector argument `0` or `1`
  that sets header low bits `0x200` or `0x300`; the `1` path is used by
  the `0x1B03` pattern-paint branch and exercises TX1-page packets
  `A0060300` plus `A0010300`-class state. RZA1H header vocabulary covers
  TX1 on `ESR1` (`0x1..0x10`) and `RMR0` (`0x100/200/400/800`), while
  the RZA1H `set_src` driver emits TX0-page registers; DY800 exercises
  the TX1 page in pattern paint.
- `PALETTE` maps to pixel-shader register `PSR_PALETTE=17` in the
  extracted macros. `setFillGradient` emits raw FIFO offsets `0x20604`,
  `0x20614`, `0x20620`, `0x20630`, `0x20638` and `0x2030C` outside the
  header `VG_REG_*` set and are named by their raw FIFO offset.
