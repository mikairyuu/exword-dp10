# Firmware image layout

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses and table offsets are specific to this
> firmware version.

## Scope `[STATIC]`

The firmware image is a 16 MiB P1 RAM image covering
`0x8C000000..0x8CFFFFFF`. It contains the running OS image and runtime data,
not persistent eMMC contents.

## Executable regions `[STATIC]`

| Virtual range | Approximate size | Contents |
|---|---:|---|
| `0x8C004000..0x8C175FFF` | ~1.22 MiB | main OS/API code, voice/TTS, audio/SPU2/FSI, MMCIF drivers |
| `0x8C26A000..0x8C2BAFFF` | ~0.26 MiB | middleware/runtime code, graphics references, K heap, PMB loader at `0x8C2ADB10` |
| `0x8C2C5000..0x8C322FFF` | ~0.31 MiB | additional middleware code |
| `0x8C400000..0x8C580FFF` | ~1.30 MiB | OS core, syscall wrappers, UI, string/stdlib, driver glue |
| `0x8C5BC000..0x8C5BDFFF` | 8 KiB | tail code region |

The first page (`0x8C000000..0x8C003FFF`) is a header/data area starting with
`0x00000168`, `0x0000003C`, `_FLASH_IS_ALIVE_`, and `RIHO`.

The 17 gateway stubs occupy `0x8C004000..0x8C00410F`; executable code starts
again at `0x8C004134`.

## Data and runtime regions `[STATIC]`

- `0x8C176000..0x8C269FFF`: rodata, DSP microcode blobs, register tables and
  strings.
- `0x8C2BB000..0x8C2C4FFF`: data/tables between middleware code regions.
- `0x8C323000..0x8C3FFFFF`: data/tables and sparse zero areas.
- `0x8C581000..0x8C5BBFFF`: tables/rodata, including the syscall table at
  `0x8C5B6DC0`.
- `0x8C5BE000..0x8CDAEFFF`: runtime data, globals, file table, audio buffers,
  K heap and sparse gaps.
- `0x8CA00000..0x8CA527FF`: framebuffer pixels. The P2 framebuffer window
  `0xACA00000` aliases P1/physical `0x8CA00000`, so the `0x52800`-byte
  framebuffer is embedded inside this 16 MiB dump rather than being a
  separate RAM block (`03-memory-mmu.md`).
- `0x8CDAF000..0x8CFFFFFF`: zero-filled in this image.

Large nonzero `0xFF` regions exist in the data area (for example
`0x5C3000..0x5FEFFF` relative to the image base); these are not proof of free
memory.

## Dispatch tables `[STATIC]`

- Public syscall table: `0x8C5B6DC0..0x8C5B76E8`, 586 entries (`0x00..0x249`),
  each a unique P1 code pointer in `0x8C40717E..0x8C55BFFE`.
- At `0x8C5B76E8` the data changes to `0x0C101830`, outside the syscall
  pointer table.
- Internal gateway stubs: 17 entries at `0x8C004000 + n*0x10` (`n=0..16`),
  each dispatching through a rodata pointer table indexed by `r0`.
- Example: `0x8C004010` uses table `0x8C175D14`; its first seven entries are
  the system-sound interface documented in `05-audio.md`.

## Subsystem entry points `[STATIC]`

| Subsystem | Main addresses |
|---|---|
| Syscall dispatcher | `0x8C5381C4`; table `0x8C5B6DC0` |
| Exception vector | `VBR=0x8C0B2808`; general handler `0x8C0B2908` |
| File API | `0x8C4AA120`, `0x8C4AA1B8`, `0x8C4AA346`, `0x8C4AA4F8`, `0x8C4AA5F0`, `0x8C4AA70A` |
| Static file object table | `0x8C81EEA0..0x8C8218A0` |
| Audio init / playback | `0x8C0690D8`, `0x8C0170C2`, `0x8C01719E` |
| SPU2 microcode loader | `0x8C069580`, `0x8C069630`, `0x8C0696EC` |
| MMCIF init / helpers | `0x8C02AD2A`, `0x8C028DB8..0x8C02AC60` |
| MMU/TLB/`0x60000000`-window helpers | `0x8C09E3D0..0x8C09E730`; TLB miss dispatcher `0x8C09E9CA`; TLB-load helpers `0x8C09E40A`/`0x8C09E440` |
| PMB loader | `0x8C2ADB10` (reads pairs from ILRAM `0xE5200840`) |
| RSRAM service blob | `0x8C322AD8..0x8C32606B` copied to `0xFD800400`; entry pointer slot `0xFD803A04`; see `10-rsram-services.md` |
| Gateway-slot initializer | `0x8C01C154` fills `0xFD800320..0xFD800364` with 17 P1 gateway stubs (one slot unset) |
| D01 loader gateway | stub `0x8C0040A0`, table `0x8C17EB8C`, load path `0x8C03BE16`, reset `0x8C03C110` |
| Factory PCM test menu | `0x8C087338` and related routines (not a public ABI) |
| Factory eMMC/backup test code | e.g. `0x8C08EB5C`, `0x8C07F812`, `0x8C08F82C` (not a public ABI) |

## Runtime module headers `[STATIC]`

- `0x8C60DCC8`: `CASIOPVOS800`
  - `+0x34` field `0x00B3A000`
  - `+0x38` field `0x001C2000`
  - `+0x3C` field `0x00DDE000`
  - `+0x74` field `0x0001E000`
- `0x8C60DEC8`: `CASIODICS06A`
- `0x8C60E0C8`: `CASIODICS06B`
- `0x8C60E2C8`: `CASIODICS06F`
  - `+0x34` field `0x01F6AC00`
  - `+0x38` field `0x0000320B`

The PVOS `+0x74` and DICS06F `+0x34` fields feed the P0 `0x60000000` window
size calculation described in `03-memory-mmu.md`.

## Image-level limits `[STATIC]`

- Only the P1 block `0x8C000000..0x8CFFFFFF` is present.
- Other P1 blocks are outside the image. Observed add-in SP is
  `0x8D1FFF78`; the current stack lies below an inferred `0x8D200000` top,
  but its lower bound and safe capacity are not established (`[HYP]`); OS
  buffers/workspaces are referenced from `0x8D200000` upward and are not
  generally free (see `03-memory-mmu.md`).
- The `0xFD800xxx` RSRAM area itself is outside the image. Its executable
  contents are nevertheless recoverable statically: the startup routine
  `0x8C01C2E2` copies the in-image blob `0x8C322AD8..0x8C32606B` to
  `0xFD800400..0xFD803993` and publishes `0xFD800400` at `0xFD803A04`.
  The service-slot table at `0xFD800320..0xFD800364` is written by
  `0x8C01C154`; the 17 gateway stubs it references dispatch to in-image
  rodata tables and implementations (see `10-rsram-services.md`). Runtime
  state around `0xFD803xxx` is still not part of the 16 MiB image.
- ILRAM (`0xE5200000`) is outside the image; the PMB source table at
  `0xE5200840` is not included. In the SH7734 flash/MMC/eSD boot modes the
  first 16 KiB of the boot device is copied to ILRAM and executed there, so
  boot-stage code and data also occupy this range. At runtime the RSRAM
  blob's MMCIF block-read path uses `0xE5200804..0xE5200A03` as a 512-byte
  buffer, overlapping the documented PMB table address. See
  `03-memory-mmu.md` and `10-rsram-services.md`.
- The image contains RAM resident code and data; it does not contain eMMC
  boot partitions, partition tables, CID/EXT_CSD, or eMMC user-area data.
