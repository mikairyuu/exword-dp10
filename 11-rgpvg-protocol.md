# R-GPVG low-level protocol, shaders, display lists and pipeline

> Scope: CASIO EX-word XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00
> (2016-12-09), OS 01.00 (2016-12-16). GPU accesses described here are
> against the `0xFE600000` block and the in-image `Cepheus5 R-GPVG`
> OpenVG/RGL/RGA driver. Addresses are firmware-specific.
>
> Evidence labels: `[STATIC]` = read from the 16 MiB DY800 P1 image;
> `[SDK]` = public Renesas SH7268/SH7269 RGA/RGAH SDK (`RGAH.lib`,
> `RGA.lib`, headers/samples); `[DOC]` = public Renesas/SH or OpenVG
> documentation; `[HW]` = observed on XD-G4800 hardware; `[HYP]` =
> tentative inference not established as fact. See `08-graphics.md` for
> LCDC/OS display details and the high-level summary.

This companion document expands the low-level R-GPVG interface. It
describes packet framing, command classes, shader program words, display
lists, surface descriptors, observed rendering paths and the constraints
that apply to a native driver. It does not reproduce vendor binaries,
firmware routine bodies or generated shader programs.

## 1. Transport, registers and initialization `[STATIC][SDK]`

### 1.1 MMIO helpers and FIFO

- GPU register/FIFO access goes through two tiny helpers: a 32-bit
  aligned write to `base + offset` (`0x8C1724B6`) and an aligned read
  (`0x8C1724AC`). The R-GPVG base used by DY800 is `0xFE600000`.
- Command packets are written word-by-word to `0xFE604000` (base
  `+0x4000`). The FIFO has no separate DMA or ring-buffer pointer in the
  observed command builders; payload words are pushed directly by the
  CPU.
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
| `0xFE604010` | read | capability/status value stored in driver state |
| `0xFE604014` | write `0x74F` / `0x73F` / `0` | interrupt mask/enable; `0` written at teardown |
| `0xFE604018` | read | interrupt status; masked by driver state `+0x24` |
| `0xFE60401C` | write | interrupt status clear (status written back) |
| `0xFE604024` | RMW bits 4..7 | init clears bits 4..7, then sets `0x10`, `0x20`, `0x40` one at a time, preserving other bits |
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
  handle stored at `0x8C6ADF58` (a synchronization/queue helper; exact
  semantics unresolved);
- read-modify-write of `FE604024`: read, mask with `0xFF0F` (clearing
  bits 4..7), then write with bit `0x10`, `0x20`, `0x40` set one at a
  time; after each write the code reads `FE629000`
  (`FE620000+0x9000`), then `FE628000` (`FE620000+0x8000`), and re-reads
  `FE604024` before setting the next bit. The exact meaning of the
  sub-block reads is unresolved.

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

## 2. FIFO packet reference `[STATIC][SDK]`

### 2.1 Packet families and observed roles

Counts are payload words. Header shown as the literal word for that
count; where a variable count is used, the header base is given.

| Header / base | Count | Observed payload / role | Evidence |
|---|---:|---|---|
| `A0000024` | 1 | init work/config value (`key2`) in `0x8C26EC44`; SDK init sends work-buffer stride with this opcode | `[STATIC]`; SDK init uses same packet |
| `A0000040` | 1 | second word of mode pair (`0x8C26EA40`) | `[STATIC][SDK]` |
| `A0000054` | 1 | init fixed value `1`; also per-draw value in `0x8C26FA84` | `[STATIC][SDK]` |
| `A0000110` | 1 | mode/flags; DY800 `0x8C26EA40` ORs `0x80000000`, SDK `__$set_mode` ORs `0x00400000`; also sent with `0` in init/path setup | `[STATIC][SDK]` |
| `A0010130` | 2 | init words `{0, 0x03C0}` (SDK init sends `{0, 0}`) | `[STATIC][SDK]` |
| `A0010020` | 2 | DY800 fill/state packet in `0x8C26FA84`, carrying two words from the per-slot record | `[STATIC]` |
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
| `A0FF2000` | 256 | table upload using base opcode `0x2000` with count 256: `0x8C270752` packs four 8-bit input arrays into 256 words `(a<<24)\|(b<<16)\|(c<<8)\|d`; `0x8C2709E2` sends 256 host 32-bit words. Likely a palette/gradient LUT, exact consumer unresolved | `[STATIC][HYP]` |
| `A001021C`, `A0010238` | 2 each | SDK `set_src`/`set_mask` coordinate/mode packets | `[SDK]` |
| `A002021C`, `A002031C`, `A0020238`, `A0020338` | 3 each | DY800 widened coordinate/mode packets; selector `+0x100` chooses the second source/target variant | `[STATIC]` |
| `A0030228`, `A0030328`, `A0030244`, `A0030344` | 4 each | DY800 transform packets (two matrices/offsets) in `0x8C26E3AA` scale/rotate modes | `[STATIC]` |
| `A0050200` | 6 | SDK final `set_src`/`set_mask` draw packet | `[SDK]` |
| `A0060200`, `A0060300` | 7 | DY800 final draw packet; selector `param_4` adds `0x100`; fields: `{desc+0x1C, desc+0x14, desc+0x04, mode_word, ((w-1)<<16)\|(h-1), (x<<16)\|y, param_9}` | `[STATIC]` |
| `A001080C` | 2 | two-float render scale/translate packet (`0x8C26F012`) | `[STATIC][SDK]` |
| `A002080C` | 3 | SDK render second coordinate packet | `[SDK]` |
| `A0010818`, `A0020800` | 2 / 3 | DY800-only transform/state packets in `0x8C26F0B2` | `[STATIC]` |
| `A0xx9000`, `A0xx8000` | variable | main program upload pair; `0x8C26EADE` emits `0x9000` first and `0x8000` second. SDK `__$set_program` emits `0x8000` then `0x9000` | `[STATIC][SDK]` |
| `A0xx9F00`, `A0xx8F00` | variable | auxiliary program upload pair; `0x8C26EAA8` emits first stream with base `0x9F00`, second with `0x8F00`; not used by RGAH | `[STATIC]` |

The program-upload helpers `0x8C26EAA8` and `0x8C26EADE` append two zero
32-bit words to each stream and include those two zeros in the packet
count. The vertex-data uploads in `0x8C26E76E` send exactly `n` words and
do not add terminators. `0x8C26E0A4` itself is also used for fixed
packets; only the program-upload helpers add termination zeros.

### 2.2 Raw (non-`A0`) FIFO words

The following single 32-bit FIFO words are emitted directly rather than
through a packet header. They are not public register names, but their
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
words; the exact bit meanings are unresolved `[HYP]`. They are distinct
from packet headers because their top byte is `0x08`/`0x09`/`0xD8`, not
`0xA0`.

### 2.3 DY800 vs SDK protocol deltas `[STATIC][SDK]`

- DY800 keeps the SDK packet framing and the surface/colour/state
  opcodes, but adds wider payloads (`A002021C`/`A0020238` count 3 instead
  of 2, draw count 7 instead of 6) and selector bits (`+0x100`) in the
  coordinate/draw headers.
- DY800 introduces a vertex-data upload mechanism (`A0xx2000` +
  `A0xx0638` + `A0000630` + `A000030C`) that has no RGAH counterpart.
  RGAH's path/vertex input is placed in a host work buffer/display list
  instead.
- DY800 has an auxiliary program bank (`0x9F00`/`0x8F00`) used for the
  programs produced before the main blend program; RGAH uses only the
  `0x8000`/`0x9000` pair.
- DY800 mode-set packet ORs `0x80000000` into the mode word; RGAH ORs
  `0x00400000`. It also sends raw `0x09000000`, `0x08008000` and
  `0x080080xx` variants not present as literals in RGAH.
- DY800's initial control sequence explicitly writes
  `FE620068 = 0xFB` and reads `0xFE628000`/`0xFE629000` around the
  `0xFE604024` bit sequence; RGAH init also toggles the `0x4024` bits
  but does not contain those two sub-block reads.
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
  in the packet count. The SDK's `__$set_program` alpha/colour ordering
  versus these two base opcodes is not unambiguously recoverable from the
  public header `[HYP]`.
- A zero word `0x00000000` is the program terminator/trap value.
  `0x01000000` is an inactive-stream filler/NOP emitted where the other
  stream contains a real instruction.
- The generator state block stores per-program instruction counters and
  register-allocation cursors (fields at `+0x0C`, `+0x10`, `+0x14`,
  `+0x18`, `+0x1C`, etc.). The instruction counter is reset per builder
  sequence; aux and main programs are therefore separate uploaded
  programs.

### 3.2 32-bit instruction word layout `[STATIC]`

For the fixed template families, generator arithmetic is consistent with
a 7-bit opcode followed by five 5-bit fields:

| Bits | Width | Field | Evidence |
|---:|---:|---|---|
| 31:25 | 7 | opcode field | fixed-template words use stable top 7 bits; paired templates differ in bits 24:20 |
| 24:20 | 5 | F0 | register/selector field; paired streams use complementary fixed values (`0x01` vs `0x0E`, `0x11` vs `0x1E`) |
| 19:15 | 5 | F1 | register/immediate field |
| 14:10 | 5 | F2 | register/immediate field |
| 9:5 | 5 | F3 | register/immediate field |
| 4:0 | 5 | F4 | register/immediate field |

This grouping is a useful starting point, not a universal decode: the
half-float immediate family below spills a 16-bit halfword across the
nominal bit-25 boundary. Field roles are instruction-dependent `[HYP]`:

- The immediate/constant family is built as
  `0x80000000 | (half_word << 10) | reg5`, where `half_word` comes from
  the float-to-half converter at `0x8C27F466` and `reg5` is in bits 4:0.
  The 16-bit halfword occupies bits 25:10, so bit 25 is part of the
  constant (top seven bits become `0x40` or `0x41` depending on the
  halfword MSB) rather than a fixed template opcode.
- For register/ALU families, fields F3/F4 and F1/F2 are used as 5-bit
  register indices. Several generators emit four consecutive copies with
  F3 and F4 both incrementing, consistent with register-to-register
  moves.
- `0x61100000` and `0x61E00000` differ only in F0 (`0x11` vs `0x1E`);
  `0x401AA1A0` and `0x40EAA1A0` differ only in F0 (`0x01` vs `0x0E`).
  The complementary F0 values are the strongest evidence that the two
  arrays are parallel alpha/colour (or selector) variants of the same
  instruction.

Representative word decompositions (not complete programs):

| Word | Opcode | F0 | F1 | F2 | F3 | F4 | Observed use |
|---:|---:|---:|---:|---:|---:|---:|---|
| `0x61100000` | `0x30` | `0x11` | 0 | 0 | 0 | 0 | paired stream template; interpolation/format copy |
| `0x61E00000` | `0x30` | `0x1E` | 0 | 0 | 0 | 0 | paired counterpart |
| `0x61100100` | `0x30` | `0x11` | 0 | 0 | `0x08` | 0 | conditional register/format import |
| `0x65100000` / `0x65E00000` | `0x32` | `0x11` / `0x1E` | 0 | 0 | 0 | 0 | second format variant |
| `0x401AA1A0` / `0x40EAA1A0` | `0x20` | `0x01` / `0x0E` | `0x15` | `0x08` | `0x0D` | 0 | paired ALU/mux template |
| `0x401FF1A0` / `0x40EFF1A0` | `0x20` | `0x01` / `0x0E` | `0x1F` | `0x1C` | `0x0D` | 0 | alternate pair mode |
| `0x8000001E` | `0x40` | 0 | 0 | 0 | 0 | `0x1E` | halfword-immediate template with zero halfword and destination register `0x1E` |
| `0xC4108020` | `0x62` | `0x01` | `0x01` | 0 | `0x01` | 0 | paired arithmetic/compositing base |
| `0xC0008000` | `0x60` | 0 | `0x01` | 0 | 0 | 0 | base arithmetic/processing template |
| `0xC0100000` | `0x60` | `0x01` | 0 | 0 | 0 | 0 | base arithmetic/processing template |
| `0x92000C00` | `0x49` | 0 | 0 | `0x03` | 0 | 0 | immediate/state template |
| `0x93000FA0` | `0x49` | `0x10` | 0 | `0x03` | `0x1D` | 0 | half-float immediate path (`0x0FA0` sample) |
| `0x01000000` | `0x00` | `0x10` | 0 | 0 | 0 | 0 | inactive-stream filler/NOP |
| `0x00000000` | `0x00` | 0 | 0 | 0 | 0 | 0 | terminator/trap |

### 3.3 Observed instruction families `[STATIC][HYP]`

| Opcode family | Common words | Generator evidence |
|---|---|---|
| `0x20` | `0x401AA1A0`, `0x40EAA1A0`, `0x401FF1A0`, `0x40EFF1A0`, `0x401B11A0`, `0x40EB11A0`, `0x401003DD`, `0x40E003DD`, `0x407003DD` | paired ALU/mux/format selection; conditional on format flags and source/destination modes |
| `0x25` | `0x4A1AA1A0`, `0x4AEAA1A0`, `0x4A1551B1`, `0x4AE551B1`, `0x4A1001B1`, `0x4AE001B1` | auxiliary/format conversion computations (`0x8C27B...`/`0x8C27E...`) |
| `0x30` | `0x61100000`, `0x61E00000`, `0x61100100`, `0x61E00100`, `0x611001C0`, `0x61E001C0` | register import / format copy / interpolate; paired F0 |
| `0x32` | `0x65100000`, `0x65E00000`, `0x65100100`, `0x65E00100` | second format/alpha variant |
| `0x34` | `0x69100000`, `0x69E00000`, `0x69100080`, `0x69E00080` | copy/format variant |
| `0x36` | `0x6D100000`, `0x6DE00000`, `0x6D100080`, `0x6DE00080` | copy/format variant |
| `0x40` | `0x8000001E`, `0x8000001D`, `0x80...` with `half_word << 10` | load half-float constant into the low 5-bit destination register |
| `0x49` | `0x92000C00`, `0x92000400`, `0x92000800`, `0x93000FA0`, `0x930003A0`, `0x930007A0`, `0x93000BA0` | immediate/state/constant operations |
| `0x60` | `0xC0008000`, `0xC0100000`, `0xC0000000`, `0xC0108000`, `0xC0008820`, `0xC0A08820`, `0xC010C400` | blend/composite arithmetic; antialias variants use `0xC0008820`/`0xC0A08820` |
| `0x62` | `0xC4108020`, `0xC4008000` | paired arithmetic/compositing |
| `0x64` | `0xC8209820`, `0xC82090A0`, `0xC8600000`, `0xC8028918` | premultiply/blend sequence |
| `0x65` | `0xCAAB0000`, `0xCAA80000`, `0xCAA84000` | matrix/coverage/compositing constants (`0x8C27E...`/`0x8C27D...`) |
| higher (`0x70`, `0x7B`, etc.) | `0xE11...`/`0xF...` constants | auxiliary conversion blocks generated through `0x8C27BB80`; operands not decoded |

The exact arithmetic equation and operand ordering for most opcodes is
not established; generator call sites and mode selectors show which
stages use each family.

### 3.4 DY800 shader generators `[STATIC][SDK]`

The generator family in `0x8C27B888..0x8C27E8CE` is the DY800
counterpart of the RGAH `rgahdrv_pshader` generator family. Sizes below
are words emitted into each stream (when both streams are updated), not
bytes.

| Entry | Words (per stream) | Dependencies / observable behavior | Evidence / likely role |
|---:|---:|---|---|
| `0x8C27B888` | variable | helper; updates `+0x1C` counters and emits paired register/setup words | Shared helper used by `0x8C27CC76` and `0x8C27D162` |
| `0x8C27BFF2` | 3 | converts a coordinate/size difference via `0x8C27F466`; uses `0x1000000`, `0x8000001E`, `0x401003DD/40E003DD`, `0x93000FA0` | coordinate/scale setup |
| `0x8C27C036` | 0-1 | tests state flags bits 0 and 1; emits `0x61100100/0x61E00100` or `0x65100100/0x65E00100` | conditional format/source select |
| `0x8C27C07E` | 11 | 4 register copies + 7 fixed mux/ALU words; uses `0x401AA1A0/40EAA1A0/401FF1A0/40EFF1A0`, `0xC4108020` | exact constant match to SDK `pshader_interpolate` |
| `0x8C27C242` | 24 | large format-dependent sequence with many branches; uses `0x92000C00`, `0x48F00000`, `0x48E00000`, `0x401B11A0/40EB11A0`, `0x40DB100D`, `0x40EB100D` | SDK `pshader_copy` counterpart / image-format copy |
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
| `0x8C27E21C` | 32 | unrolled pattern with looped `0x9200...`, `0x33.../0x34...` constants and paired register updates | path/coverage program used by `0x8C27037C` |
| `0x8C27E504` | 39 | long fixed paired program; uses `0x82000000` and many `0x33/0x34` constants | second path/coverage program used by `0x8C27037C` |
| `0x8C27E7EA` | 1 | `param_4` 8/4/2/other maps to `0xFF/0xAA/0x55/0` shifted left 12, ORed into both streams | 1/2/4/8-bit alpha-mask bit expansion |
| `0x8C27E8CE` | 1-4 | conditional final pair; uses `0x65100000/65E00000`, `0x48000000`, `0xC0100000` | final blend/coverage stage; shared by draw builders |
| `0x8C27BB80` | 9 | builds a 9-instruction converter block from four 16-bit half-float words; loads immediate into register `0x1E` and uses fixed template registers `0x1D`/`0x1E` | auxiliary colour/coordinate conversion |
| `0x8C27BC48` | 9 | converts four float constants (`0.2126`, `0.7152`, `0.0722`, `1.0`, Rec.709 luma coefficients) via `0x8C27F466` and calls `0x8C27BB80` | luminance/alpha conversion block used by init |
| `0x8C27BC94` | 18 | appends two 9-instruction blocks using caller half-word values | auxiliary conversion block; used by init/F0B2 |
| `0x8C27BCD8` | 18 | appends two 9-instruction blocks using `desc+4`/`desc+0xC` data | special vertex/format conversion path in `0x8C26E76E` |
| `0x8C27BD1E` | 45 | appends five 9-instruction blocks using `desc+8..+0x20` fields | conversion block used by `0x8C26FF9C` |
| `0x8C27BDD8` | variable | uses `0x8C27F466` half-float conversion for coordinates/scales, then `0x8C27BB80` blocks | transform/coordinate conversion used by `0x8C27037C` |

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
| `0x5901xxxx` / `0x5902xxxx` | `0x59010000` + one packed `(x<<16)\|y` word, or `0x59020000` + two packed words per record | Path/vertex coordinate command; `0x59020000` is repeated before each two-word coordinate pair. SDK uses `0x59010001` and `0x59020002/03`; the low 16-bit field varies and its exact meaning is unresolved `[HYP]` |
| `0x5800xxxx` | `0x58000000 \| op` followed by opcode-dependent coordinate/immediate words | Path/stroke geometry stream; the low byte is a path command (e.g. `0x02` end marker), with several builders reading 8-, 16- or 32-bit coordinate arrays (`0x8C27A2A4`, `0x8C27A3C6`, and neighboring builders) |
| Block marker | `0x1B000000 \| (count-1)` or `0x1B000000` with payload | Vertex-program block header in `0x8C279A38` or link/parameter entry in list builders such as `0x8C27A0A0`, `0x8C27A1C2`, `0x8C27B7C6` |
| Work-slot preamble word | `0x14000000 \| (0x4000 << slot)` (`0x14004000` for slot 0, `0x14008000` for slot 1), followed by two words | Emitted in the per-draw/path list preamble by `0x8C27AD6C`, `0x8C27B1E6`, `0x8C27B400`, `0x8C27B5BC`; exact semantics unresolved `[HYP]` |
| Terminator | `0x01000000` | End-of-list marker; generated lists end with this word |

### 4.4 Registers written through display-list `0x19` commands

The `0x19` header selects a contiguous register block; the table groups
the observed payloads by base offset. Individual semantic bit fields are
mostly unresolved `[STATIC][HYP]`.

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
  groups to three callbacks in driver state), but the mapping of each
  display-list completion to a specific status bit was not isolated
  `[HYP]`.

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
| `+0x44`, `+0x48` | two parallel pixel-data addresses; both are advanced by the same byte offset when a sub-rectangle view is created (`0x8C271724`) |
| `+0x4C`, `+0x50` | additional copied fields; role unresolved |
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

Both address fields exist because the upper layer allocates and tracks
the buffer through the OS memory manager; `[HYP]` one is the CPU virtual
or cacheable alias and the other is the GPU-visible bus/uncached
address. The static code does not label them, but it consistently
updates them together and validates `+0x20` alignment/stride before use.
A driver must therefore expect dual-address/alias handling and must not
assume the two fields are interchangeable.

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
  stride, width, height, pixel format, two addresses), not a tiled
  texture-cache object. There is no observed mipmap/filter/depth/stencil
  format descriptor.

### 5.3 Observed rendering paths `[STATIC][HYP]`

| Entry / range | Observed call path and behavior | Likely function |
|---|---|---|
| `0x8C26EF3C` | surface pair setup (`E352`/`E2C0`), `E3AA` draw, `EADE` programs, `EA40` mode; called by `0x8C26C12A` and `0x8C273CF6` | simple direct draw/blit/fill helper |
| `0x8C26FED8` | surface setup, `E3AA`, `DE38` shader stage, `EADE`/`EA40`; called by `EA3A`/`EC8C` | simple transformed/masked draw helper |
| `0x8C26FA84` | rectangle/colour/transform setup and per-draw rectangle/state packets (`A0010020`, `A001060C`, `A0000600`, `A000061C`, `A0000054`, `D8000000`, packed min/max, `0x080080A6`); called by `270CC4` and related paths | fill/rectangle execution callback |
| `0x8C27021C` | `E2C0`/`E3AA` surface+draw packets, color/alpha byte transform, `EADE`/`EA40`; called by `0x8C277D30` | simple image/rect draw with colour key/alpha transform |
| `0x8C27037C` | `E352`/`E2C0`, `BDD8` auxiliary transform program, inline `A0xx2000` coordinate/data upload, `E21C`+`E504` path/coverage programs, `E8CE` blend; called by `0x8C277D30` | path/image raster builder with per-vertex/data upload |
| `0x8C270752` | `E352`/`E2C0`, `A0FF2000` 256-word packed 4-channel table upload, shader tail `E8CE/DA46`; called by `0x8C2788BE` | gradient/ramp/LUT fill variant |
| `0x8C2709E2` | `E352`/`E2C0`, `A0FF2000` 256-word 32-bit table upload, `E7EA` bit-depth mask expansion, `E8CE/DA46`; called by `0x8C278CB2` | precomputed LUT/mask fill variant |
| `0x8C270CC4` | lock/buffer allocation (`B578`), alternate list builder `B5BC`, execute `A98A`, `FA84`, ping-pong; recursively splits rectangles; called by `270FAA` and itself | secondary/fallback rectangle fill path |
| `0x8C270FAA` | lock, size estimate `B37C`, list builder `B400`, execute `A98A`, wait/sync, shader builder `F0B2`, `DC94` buffer step; called by `271A5C`/`27933C` | primary draw/fill submission path |
| `0x8C271340` | validates bitmap and colour descriptor, clips rectangle, invokes software/accelerated rectangle helper at `0x8C271708` | CPU-side rectangle/colour API wrapper |
| `0x8C271724` | validates view coordinates, creates sub-view, computes byte offset, invokes `0x8C270C48` | sub-bitmap/view creation |
| `0x8C273CF6` | large high-level primitive dispatcher; uses software fast paths `C5E/C82`, `2747BC`, GPU helpers and transform/clip; called from `0x8C26BD6C`/`C3C0` and R-GPVG paths | high-level 2D render dispatcher |
| `0x8C2747BC` | iterates clip/list, calls helper at `0x8C27476E`; called by `273CF6`/`271296`/`27EA3A`/`27EC8C` | scan/clip row processor |
| `0x8C277D30` | orientation modes `0x1D00..0x1D03` (plus `0x1F00`/default), clipping, rotation/translate coordinate transforms, then calls `27021C`/`27037C` | image/bitmap draw with rotation/flip and clip |
| `0x8C278174` | validates source/dest bitmaps (`ED74`), sets matrix/quality/scale, invokes `0x8C2752CA` and `0x8C26FF9C`; called from higher RGA/OpenVG dispatch | high-quality image/blit render |
| `0x8C2788BE` | validates two surfaces, builds `270752` LUT fill; called from R-GPVG paths | gradient/LUT draw between surfaces `[HYP]` |
| `0x8C278CB2` | validates destination formats (`6`, `10`, `0xB..0xE`), mask depth `1/2/4/8`, calls `2709E2`; builds `E7EA` mask pattern | masked/alpha-table fill `[HYP]` |
| `0x8C281A56` / `0x8C281DEE` | parallel low-level submission paths using bitmap allocation `0x8C27248A`, list builders `0x8C27AD6C` / `0x8C27B1E6`, execution kick `0x8C27A98A`, and `0x8C26FA84` synchronization | path/fill list submission with allocated buffers |
| `0x8C2793B4`/`2797D0`/`2796B2` etc. | path point/coordinate transformation, clipping and tessellation in software before list emission | CPU-side path processing |

The exact public API mapping of the high-level dispatcher (`0x8C273CF6`,
`0x8C270FAA`, `0x8C281A56`, `0x8C281DEE`) is not documented in the image;
the paths above are distinguished by their observable packet sequences and
descriptor fields, and the names in the table are functional
interpretations `[HYP]`.

### 5.4 Fill/blit/scale/rotate/alpha/path flow summary

- **Solid fill / rectangle:** `0x8C270FAA` → list execution (`0x8C27A98A`)
  and `0x8C26F0B2` mode `0x1B00` → colour packet `A00300F0`
  (`0x8C26E6E0`), coordinate/rectangle raw words (`D8000000`, packed
  min/max, `0x080080xx`), generated pixel programs (`0x8C27C...`)
  uploaded by `0x8C26EADE`, and mode pair `0x8C26EA40`. The companion
  `0x8C26FA84` path emits raw rectangle/state packets including
  `A0010020`, `A001060C`, `A0000600`, `A000061C`, `A0000054`,
  `D8000000` and `0x080080A6`.
- **Blit / image:** `0x8C277D30` or `0x8C278174` → surface descriptor
  setup with `E352`/`E2C0` → `0x8C26E3AA` for scale/rotate matrices and
  final 7-word draw packet → optional `0x8C27021C`/`0x8C27037C`
  specialized stages → shader upload/blend tail.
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
  around them `[HYP]`.

### 5.5 Off-screen targets and coherence

- The surface descriptor is not tied to the LCDC framebuffer. Every
  draw path takes an arbitrary surface descriptor with address, stride,
  width/height and format; `0x8C271724` creates offset sub-views of an
  existing bitmap; `0x8C27248A` allocates packed bitmap/mask backing
  storage with a computed 32-byte-aligned allocation size and stores two
  address forms. The GPU can therefore render to off-screen memory
  targets described by the same packets.
- The two-address model (`+0x44`/`+0x48` in views, GPU descriptor
  `+0x1C`/`+0x20`) is the main cache-coherence issue. The packet builders
  send `+0x1C`, while high-level/software paths use `+0x20` (via
  `object+0x48`) for CPU row pointers. No explicit SH-4A cache-invalidate
  or writeback call appears in the FIFO kick sequence itself. A native
  driver must either allocate GPU surfaces from a region with known
  uncached/physical mapping or perform cache maintenance at the
  CPU/GPU boundary; the exact PMB/memory-type policy used by the
  firmware is not proven from these routines `[HYP]`.

## 6. Capability audit and negative findings `[STATIC][SDK][DOC]`

Searches over the 16 MiB image, its string data, the DY800 R-GPVG code
range and the public RGA/RGAH headers/samples found no support for a
triangle rasteriser, depth/stencil buffers or user-programmable shaders.
The R-GPVG stack is an OpenVG/2D vector engine target; the observed
programmability is the internal generated pixel/vertex program pair.

| Capability | Observation | Evidence status |
|---|---|---|
| Path fill/stroke | Geometry builders, 64-bit vertex/path programs, stroke/fill coordinate records, coverage shaders | present `[STATIC][SDK]`; OpenVG requires it `[DOC]` |
| Image draw/blit | `0x8C26E3AA`, surface descriptors, image draw/transform builders, RGAH `bitBlt`/`drawImage` equivalents | present `[STATIC][SDK]` |
| Affine transform | 3x3 float matrix register packets (`0x30F0/...`), `0x8C26E3AA` scale/rotate mode words | present `[STATIC][SDK]` |
| Projective transform | RGAH `RGAH_projective` and `vshader_rect_projective`; DY800 matrix/vertex-program machinery supports 3x3 matrix writes | present at input/transform level `[SDK][STATIC]`; perspective-correct texture/depth behaviour not observed `[HYP]` |
| Alpha blending / compositing | `A00300F0` color/alpha packet; many blend/composite generators; RGAH blending modes; OpenVG compositing | present; exact blend equations not decoded `[STATIC][SDK]` |
| Alpha mask / stencil-like mask | `0x8C278CB2` accepts 1/2/4/8-bit mask depth; `E7EA` expands bit masks; surface formats `0x6/0xA/0xB..0xE` accepted on mask path | mask exists; it is a planar alpha mask, not a depth/stencil buffer `[STATIC][HYP]` |
| Gradients/LUT paints | `A0FF2000` uploads 256 words from four byte arrays or 32-bit words; RGAH has gradient-mask samples but no gradient opcode in headers | present at data path level `[STATIC]`; exact OpenVG paint mapping `[HYP]` |
| Antialiasing | `0x8C27C8DC`/`0x8C27E21C`/`0x8C27E504`/`0x8C27E8CE` coverage/AA stage words; SDK `pshader_antialiase` `0xC0A08820`; RGAH quality enums | present `[STATIC][SDK]` |
| Texture filtering / mipmaps | No filter/mipmap/lod enum, register name, command word or string found; image coordinates are supplied by descriptors/transform commands | not observed; absence in this firmware/API is negative evidence only `[STATIC]` |
| Triangles | No triangle primitive command, triangle-setup code path, triangle entry word or API enum found; RGAH/RGA OpenVG APIs expose path/rect/image operations only | not observed `[STATIC][SDK]`; NDA hardware details unavailable `[DOC]` |
| Depth buffer / depth test / Z | No depth format in descriptors, no depth/z command/register found | not observed `[STATIC]` |
| Stencil buffer (bit-plane) | No stencil buffer format/test/opcode; only alpha/mask coverage path | not observed `[STATIC]` |
| User-programmable shaders | Shader programs are generated internally (`pshader`/`vshader` generators), uploaded with fixed opcodes; internal `VG_GPU_LOCK_*_SHADER` names exist but no public add-in API/gateway | internal shader control present, public/user programmability not exposed `[STATIC]` |
| 3D / perspective texture pipeline | No perspective-correct interpolation, depth, texture-filter or triangle state in observed descriptors/packets; OpenVG/2D API model | not established; NDA R-GPVG docs unavailable `[DOC]` |

Caveat: the Renesas SH7734 R-GPVG chapter is not public. The negative
findings mean "not exposed or referenced in the DY800 firmware and public
RGA SDK"; they do not prove that the silicon has no hidden 3D hardware
features.

## 7. Native-driver feasibility `[STATIC][HYP]`

A minimal native R-GPVG driver for solid fills/rectangles would need the
following hardware contract. This is a feasibility sketch based on the
observed in-image driver, not an implemented or verified driver.

### 7.1 Minimum bring-up and ownership

1. **Take exclusive ownership** of `0xFE600000` and the GPVG interrupt
   sources. The firmware initializes its own stack at boot and keeps
   global state at `0x8C6AE4E4`, `0x8C6AE580`, `0x8C6ADF10`,
   `0x8C6AE478`, etc. Direct FIFO use while that stack is active can
   corrupt its packet credit, work-buffer ping-pong and interrupt state.
2. Disable the firmware handlers/masks or run after OS handoff; install
   one ISR for events `0x780/0x7A0/0x7C0`, mask status, and clear via
   `+0x401C`.
3. Reset/initialize in the observed order: write `+0x4004 = 0`; read and
   store `+0x4010`; program `+0x20064=0x1FF`, `+0x20068=0xFB`; read
   `+0x4018` and clear it through `+0x401C`; register the ISR and set
   mask `+0x4014=0x74F`; run `0x8C26EB14` (zero programs, raw zero and
   synchronization helper, then the `+0x4024` bit 4/5/6 sequence); run
   `0x8C26EC44` (generator init, auxiliary `0x9F00`/`0x8F00` upload and
   the 12-word state sequence); build the initial template/`+0x2200=1`
   via `0x8C27A7BE`; upload required auxiliary/main programs.
4. Allocate work-buffer/display-list memory at least comparable to the
   firmware's `0x3080`-byte template plus per-draw list space, with
   32-byte alignment. Write its base to `+0x2070`, high 3 bits to
   `+0x4020`, and execute with `+0x2000 = 0x107 | (index << 3)`.
5. All surface/bitmap buffers need at least 32-byte alignment and a
   stride that is 32-byte aligned and within the validated range. Provide
   the GPU-visible address in the packet surface descriptor (`+0x1C`)
   and a CPU-accessible alias/address (`+0x20`), with coherency handled
   explicitly.
6. Keep a software FIFO credit count (`0x1B7` in the initial image,
   reset to `0x104` after an underflow wait; `0x8C26EC44` writes `0x1FF`
   before its own direct sequence), pushing packets in `A0` header form or
   the documented raw `0x08/0x09/0xD8` words.

### 7.2 Minimum command subset for a solid rectangle

The observed path suggests this minimal sequence:

1. Initialize state (`A0000054`, `A0000024`, `A0010130`,
   `A0000110`, raw `0x09000000`/`0x08008000`/0) and upload a valid
   identity/zero auxiliary and main program pair (`0x9F00/0x8F00` and
   `0x9000/0x8000` packet streams; two zero terminators per stream).
2. Configure the destination surface with `A0020010` (address, stride,
   normalized format word) or `A0010028` for the 8-bpp path.
3. Send the colour/alpha floats with `A00300F0`.
4. Send rectangle/coordinate state using `D8000000`, packed min/max,
   `0x080080xx`, and the `A00108xx`/`A00006xx` packets as used by the
   observed fill builder.
5. Upload the required pixel program (or reuse a pre-uploaded program if
   the hardware permits it) with `0x9000/0x8000`.
6. Set mode/commit with `A0000110` (bit 31 set by `0x8C26EA40`;
   caller mode flags pass through) and `A0000040`.
7. For work-list operations, write `+0x2070`, `+0x4020`, `+0x2000`;
   wait for the GPU completion/status callback.

The exact minimal shader program (which generator stages are mandatory
for a flat-colour fill) is not proven; the easiest safe path is to use
the same sequence as `0x8C26FA84`/`0x8C270FAA` with one of the observed
generator outputs rather than inventing a new program.

### 7.3 Interrupts, synchronization and state save/restore

- The firmware ISR `0x8C26CE40` reads `+0x4018`, masks with `0x74F`,
  clears `+0x401C`, and dispatches three status groups: `&0x104` to
  callback state `+0x14`, `&0x001` to state `+0xC4`, and `&0x60A` to
  state `+0x0C` (only when the masked value changes). Bit `0x40` in the
  status switches the mask to `0x73F` and writes `+0x20064=0x7F`,
  `+0x20068=0x1FF`; a `0x30` status change restores mask `0x74F` and
  writes `+0x20064=0x1FF`, `+0x20068=0xFB`.
- Individual status-bit names and the exact display-list-complete bit
  are not decoded; a native driver should either mirror the firmware
  callback state machine or defensively poll/clear all observed groups.
- `0x8C26D7A4` teardown is not a hardware reset: it disables `+0x4014`,
  unregisters the ISR and restores software configuration. A
  suspend/resume or hot-swap driver must save/reapply the complete
  programmable state: `+0x4004`, mask/status/clear, `+0x4024` bits,
  `+0x20064/+0x20068`, `+0x207C/+0x20F8`, `+0x2070/+0x4020`, `+0x2200`,
  `+0x2000` queue state, all shader program banks, and all
  work/display-list/surface base pointers. The in-image driver contains
  no separate GPU register context save/restore blob; it rebuilds the
  state through init on restart.
- If the firmware stack must remain available, do not use the GPU
  concurrently: there is no locking/public queue between an add-in and
  the OS's internal R-GPVG stack, and the firmware keeps its own packet
  credit and ping-pong state in P1 globals.

### 7.4 Main unresolved fields before a robust driver

1. Exact semantics of `+0x2000..+0x3140` register writes, especially
   `+0x2018/+0x2024/+0x2078/+0x2088/+0x208C/+0x2090/+0x20F0/+0x2110/
   +0x211C/+0x2130`, and the `0x30F0/0x3100/0x3110/0x3120/0x3130/0x3140`
   matrix banks.
2. Exact meaning of the high address bits written to `+0x4020` and how
   the GPU maps the `+0x2070` pointer to physical/bus addresses.
3. Meaning of `+0x3E80` (read at init, written back through the list
   with `0x60000000`), `+0x2200=1`, and the `+0x8000/+0x9000` sub-block
   reads during `+0x4024` sequencing.
4. True CPU/GPU address alias semantics (`+0x44/+0x48` in views,
   `+0x1C/+0x20` in GPU descriptors) and whether cache maintenance or
   uncached PMB attributes are required.
5. Full pixel-shader opcode/operand equations and which generator stages
   are mandatory for each draw operation; exact vertex-program branch
   and arithmetic semantics.
6. Completion/status bit identities and the wait/refill protocol behind
   `0x8C26DDA8` and the ISR callback groups.
7. Display-list `0x14`/`0x59`/`0x58` low-bit variants and the meaning of
   the `0x14004000`/`0x14008000` work-slot words.
8. Hardware NDA features not exercised by the DY800 image (triangle,
   texture filtering, depth/stencil, additional shader capabilities)
   cannot be determined from the public SDK or this static image.
