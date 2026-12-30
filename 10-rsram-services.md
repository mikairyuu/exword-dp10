# RSRAM relocated services, P1 gateway tables and service wrappers

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses, table lengths and register uses are
> specific to this firmware image.
>
> Evidence labels: `[STATIC]` = recovered from the 16 MiB P1 RAM image or
> from code/data it relocates; `[HW]` = observed on hardware;
> `[DOC]` = public Renesas/SH documentation.

## Summary `[STATIC]`

- The `0x3594`-byte blob at image `0x8C322AD8..0x8C32606B` is copied at
  startup to RSRAM `0xFD800400..0xFD803993`. Its pointer is published at
  `0xFD803A04`, and the blob entry dispatches modes `0`, `1`, `2`, `3`.
- The blob is self-contained code for standby/sleep/wake/stack/context
  management, cache and INTC save/restore, PFC/clock control, software
  arithmetic/copy helpers, and a duplicate MMCIF/eMMC driver. It has no
  direct branch/literal calls into the 16 MiB main image; its only
  non-blob computed jump is the low-power exit at `0xFD8030FE` to
  `0xA4800000` or `0xA0000000`.
- The 18-word service-slot table at `0xFD800320..0xFD800364` is filled by
  `0x8C01C154`. It contains 17 P1 gateway-stub addresses and one unset
  slot (`0xFD80034C`). The mapping is **not** the same as stub order.
- The 17 P1 gateway stubs dispatch through 17 rodata tables. Logical table
  sizes are 546 total entries. In particular, `FD800344`
  (`0x8C1BE1B0`) has 42 entries (`0..41`, with entry 28 a P2 alias target
  `0xAC0011C6`), the table at `0x8C17EB3C` ends before the separate 6-entry
  D01-loader table at `0x8C17EB8C`, and `0x8C1CCBA0` has 6 code entries
  followed by four exception-message string pointers, not table entries.
- Slot `FD800338` is a serial/SCIF-style transport/ring-buffer service, not
  audio; see its slot section below.
- The 264 eight-byte service wrappers in `0x8C57E614..0x8C57F26F` resolve
  slot + index to concrete in-image implementations. Examples:
  - syscall `0x01` → wrapper `0x8C57E860` → `FD800328[20]` →
    `0x8C01F3BC` (rectangle refresh/LCDC path);
  - `FD800328[52]` → `0x8C006E10` (screen dimensions);
  - `FD800340` is a USB host/transfer gateway.
- Coverage: 264 wrappers; 252 have at least one detected caller in the
  image, and 12 have no detected caller (`[STATIC]`). Direct call-site
  analysis links 322 of 586 syscall entries to at least one wrapper and
  160 wrappers to at least one syscall. This is static reachability from
  direct branches and function-pointer loads, not proof that every path
  executes at runtime; computed indirect calls are not followed.
- No public syscall exposes raw eMMC block access or general RAM
  allocation. GPU/R-GPVG library code has no syscall or gateway-table
  target. Priority-interface details are in the sections below.

## 1. Startup relocation and slot initialization `[STATIC]`

### Blob relocation

| Step | Evidence |
|---|---|
| Source range | `0x8C322AD8..0x8C32606B`; length `(0x8C326068 - 0x8C322AD8) + 4 = 0x3594` |
| Destination | `0xFD800400..0xFD803993` (R/SRAM; source range and destination are not the same mapping) |
| Pointer slot | `0xFD803A04` |
| Copy routine | `0x8C0B0E3C(dst=0xFD800400, src=0x8C322AD8, len=0x3594)` |
| Cache operation | After copy, the wrapper executes a cache invalidation/synchronization sequence with `0xA0000000`; the slot is written before the copy |
| Startup caller chain | `0x8C01CA66` → `0x8C01C3D8` → `0x8C01C2E2` |

`0x8C01C2E2` first clears `*0xFD803A04`, computes the length, stores
`0xFD803A04 = 0xFD800400`, then calls the copy wrapper. It refuses to copy
if the computed length is `>= 0xF000` (`mov #60; shll8` = `0xF000`), so the
copy is bounded before it writes the slot.

`0x8C01C154`, called from the end of `0x8C01C3D8`, writes the service-slot
table. Its writes are the authoritative slot assignment:

| Slot | Offset from `0xFD800320` | Assigned gateway stub |
|---:|---:|---|
| `0xFD800320` | `+0x00` | `0x8C004020` |
| `0xFD800324` | `+0x04` | `0x8C004010` |
| `0xFD800328` | `+0x08` | `0x8C004030` |
| `0xFD80032C` | `+0x0C` | `0x8C004040` |
| `0xFD800330` | `+0x10` | `0x8C004050` |
| `0xFD800334` | `+0x14` | `0x8C004060` |
| `0xFD800338` | `+0x18` | `0x8C0040C0` |
| `0xFD80033C` | `+0x1C` | `0x8C0040F0` |
| `0xFD800340` | `+0x20` | `0x8C004100` |
| `0xFD800344` | `+0x24` | `0x8C0040E0` |
| `0xFD800348` | `+0x28` | `0x8C004000` |
| `0xFD80034C` | `+0x2C` | **unset** |
| `0xFD800350` | `+0x30` | `0x8C0040A0` |
| `0xFD800354` | `+0x34` | `0x8C0040D0` |
| `0xFD800358` | `+0x38` | `0x8C0040B0` |
| `0xFD80035C` | `+0x3C` | `0x8C004080` |
| `0xFD800360` | `+0x40` | `0x8C004090` |
| `0xFD800364` | `+0x44` | `0x8C004070` |

The table has 18 words, but only 17 gateway stubs: stub `0x8C0040C0`
occupies slot `0xFD800338`, while slot `0xFD80034C` remains zero. Slot
`0xFD800338` has no service wrapper callers in the image, and slot
`0xFD80034C` cannot resolve to a stub.

### RSRAM state slots and shared data `[STATIC][HW]`

The blob itself ends at `0xFD803993`; state used by the blob and main image
continues outside that range. Runtime contents are not present in the
16 MiB snapshot, so these are address/use facts plus one measured range:
a `[HW]` readback of `0xFD803B00..0xFD803D33` (564 bytes) succeeded via
aligned privileged P4 loads (no MMCIF commands), covering the card flag,
cached EXT_CSD, CSD/CID, `SEC_COUNT` and geometry/state slots.

| Address / range | Observed role |
|---|---|
| `0xFD800000..0xFD80000F` | 16-byte control/signature block; `FD802396` clears it, `FD80237C` copies `FD803980` into it, `FD8023AE` compares it with `FD803980`; `FD802364` ensures upper byte `0xCA00` at `FD800010` |
| `0xFD800010` | Main-image startup checks against `0xCAFE`/`0xCAFD`; blob signature helper writes/uses `0xCA00` high byte |
| `0xFD80001C` | Blob checks `== 0xCA1234CA` (`-0x35EDCB36`) in `FD8033BC` path |
| `0xFD800024` | Function pointer consulted by `8C01C2BE` when `FD8039F0` bit 1 is set |
| `0xFD803994` | Saved SR/status word used by sleep/wake paths (`FD803068`, `FD8036F4`, `FD80384C`) |
| `0xFD803990` | Saved VBR word (`FD803614`, `FD8036F4`, `FD80384C`, wake path restores it) |
| `0xFD803998` | Saved original stack pointer in `FD801EDC` context-save/`FD801F30` restore path |
| `0xFD80399C` | VBR saved by main SDRAM-self-refresh test before setting a temporary VBR |
| `0xFD8039A0..0xFD8039AA` | Main-image/RSRAM state bytes: attributes/flags in `0x8C04C41A` and `0x8C04C344`, `0x8C092842`; blob writes/reads `FD8039A9`/`FD8039AA` in `FD8005AC`/`FD8033BC` |
| `0xFD8039F0` | Main-image feature/board flags; 71 literal sites in the image |
| `0xFD8039FC` | Main-image service/control pointer/state area; 39 literal sites |
| `0xFD803A00`, `0xFD803A08` | Service/state words referenced by `0x8C037708` (PFM/board path) and `0x8C048F5A` |
| `0xFD803A04` | Blob entry pointer (`0xFD800400`) |
| `0xFD803A0C`, `0xFD803A10` | Saved stack pointers used by `FD801E54`/`FD801E98` (ILRAM and RSRAM stack guard) |
| `0xFD803A14` | State word read by `0x8C070C9C` board/system status helper |
| `0xFD803A18` | State word referenced by main startup/check code |
| `0xFD803B00` | MMC card initialized flag |
| `0xFD803B04` | 512-byte cached EXT_CSD (also `0xFD803B93..B95` flags; `FD803B9F`, `FD803BA0`, `FD803BA4`, `FD803BB7`, `FD803BCB`, `FD803BD8..` cached fields); offsets used include `0x8F..0x9A` GP_SIZE_MULT, `0x9B` PARTITION_SETTING_COMPLETED, `0x9C` PARTITIONS_ATTRIBUTE, `0xA0` PARTITIONING_SUPPORT, `0xB3` PARTITION_CONFIG, `0xC7` PARTITION_SWITCH_TIME, `0xD4..0xD7` SEC_COUNT, `0xDD` HC_WP_GRP_SIZE, `0xE0` HC_ERASE_GRP_SIZE, `0xE2` BOOT_SIZE_MULT |
| `0xFD803D14` | 16-byte CID response captured after CMD2 (`FD800F64`) |
| `0xFD803D04` | 16-byte CSD response captured after CMD9 (`FD800F64`) |
| `0xFD803D24` | `SEC_COUNT` read from EXT_CSD; used by both main and blob |
| `0xFD803D28`, `0xFD803D2C` | Geometry fields: blob sets `0x2000` and `ceil(SEC_COUNT / 0x2000)`; main reads them; measured values `[HW]` are `0x2000` and `0x748` with `SEC_COUNT=0x00E90000` (exact unit not documented) |
| `0xFD803D30` | Card-selected/initialized helper state (`FD8012B0`, `FD80143C`) |
| `0xFD803D36..0xFD803D6C` | Main-image/board/MMC state words from `0x8C04C41A` and other handlers (17 literal sites at `FD803D54` etc.) |
| `0xFD803D40..0xFD803D50` | Main sleep/wake path stores/checks geometry/state; blob `FD8005AC` retries `FD801A46` when `FD803D40 != 0` |
| `0xFD803E00` | INTC/register snapshot buffer (`FD802D34`/`FD802E4C`; 0x23 words = `0x8C` bytes) |
| `0xFD803F00..0xFD803F83` | Full CPU/FPU/register context saved by `FD801EDC`, restored by `FD801F30` |
| `0xFD800100` | RSRAM stack top base used by `FD801E98` (`+0x1FC`) |
| `0xE5200000..0xE520001F`, `0xE5200800`, `0xE5200804..0xE5200A03` | ILRAM scratch/MMCIF EXT_CSD buffer used by blob; the 512-byte at `E5200804` overlaps the documented PMB table `E5200840..088F` |

## 2. Blob entry points and callers `[STATIC]`

### Dispatch at `0xFD800400`

| Mode (`r4`) | Behavior | Result |
|---:|---|---|
| `0` | call `FD8005AC(arg, 0)` | return its result |
| `1` | call `FD80369A()` | return `0` |
| `2` | call `FD8005AC(arg, 1)` | return its result |
| `3` | call `FD8005AC(3, 1)` | return its result |
| other | no call | return `-1` |

`FD8005AC` modifies `param_2` to `1` whenever `param_1 != 0`, so the
non-zero modes collapse to the initialized/resume branch except for the
`param_1 == 3` state variables inside the routine. Mode 0 is the only path
that can enter the `param_2 == 0` wait/standby branch.

### Main-image callers

| Caller | Observed service call(s) | Context |
|---|---|---|
| `0x8C04C1D4` | `FD800400(1, 0)` after `FD8039F0` check succeeds | board/startup/power path; then calls `0x8C070FA6` |
| `0x8C04C41A` | `FD800400(3, r5)`, `FD800400(0, r5)`, and conditionally `FD800400(2, r5)` where `r5` comes from byte `FD8039A7` | board init/resume/sleep dispatch; stores result in `FD8039A4` and updates state bytes |
| `0x8C090550` | **not a service caller**: saves `*FD803A04`, clears the slot, copies `0x4000` bytes `FD800000 → 0x8C9E0000`, later copies back and restores `*FD803A04` | INRAM/SHRAM check snapshot guard; leaves RSRAM content preserved |
| `0x8C092842` | `FD800400(1, 0)` after setting VBR/self-refresh test state | SDRAM self-refresh check 2 |

Mode 0/2/3 are therefore associated with low-power/resume and board-state
flows, while mode 1 has two independent callers: a board/power caller and
the SDRAM self-refresh check. The hardware sleep depth for each call is not
documented in the image.

## 2A. Memory-controller relation `[STATIC][DOC]`

The blob does not access the SH7724 DBSC (`0xFD000xxx`). Its
self-refresh/standby paths toggle `0xFEC10044` bit 10 via `FD80392A`/
`FD803938` and use the legacy BSC-style `SDCR`/`RTCSR` pair
`0xFEC10044`/`0xFEC10048` (see `03-memory-mmu.md`). No syscall or
gateway-table entry references these paths.

## 3. Relocated function inventory `[STATIC]`

Static code recovery identifies 87 normal functions inside
`0xFD800400..0xFD803993`, plus additional leaf/vector helpers. Categories:

- **Entry / low-power / context** (`FD800400`, `FD8005AC`, `FD803068`,
  `FD8033BC`, `FD8035C6`, `FD803614`, `FD80369A`, `FD8036F4`, `FD80384C`,
  `FD801E54`, `FD801E98`, `FD801EDC`, `FD801EF2`, vector/restore helpers).
- **PFC / clock / asynchronous reset** (`FD80087C`, `FD80089A`, `FD801B80`,
  `FD801C7A`, `FD801D94`, `FD801DCE`, `FD801DFA`, `FD801E0C`, `FD803134`,
  `FD80317A`, `FD8031F0`, `FD80392A`, `FD803938`, and cache setup
  `FD802F94`..`FD80304A`).
- **INTC/cache/context snapshots** (`FD802D34`, `FD802E4C`, `FD802EFC`,
  `FD802F94`, `FD802FD4`, `FD80304A`, `FD803068`, `FD801EDC`).
- **RTC/calendar/time and key scan** (`FD8008A4`..`FD800AD2` timer/RTC; `FD800B7E`..`FD800CFA` KEYSC key matrix).
- **MMCIF/eMMC** (`FD800D90`..`FD801B5A`; see section 7).
- **Arithmetic and memory** (`FD8023DC`..`FD802CA2`).
- **State/signature helpers** (`FD802364`, `FD80237C`, `FD802396`,
  `FD8023AE`).

### All 87 normal blob functions

| Address | Category | Observed role / evidence |
|---|---|---|
| `0xFD800400` | entry | Service entry: dispatch mode 0/1/2/3 (0->FD8005AC(arg,0), 1->FD80369A(), 2->FD8005AC(arg,1), 3->FD8005AC(3,1)); other=-1. |
| `0xFD800444` | power/sleep | Wait/clear helper for A44D00D0 bit 1 (sleep/status handshake). |
| `0xFD80046C` | power/sleep | FPSCR/PFC state save plus 10x FD8009B2 settle loop; polls A405010C/A405012C/A4140044/A4140064. |
| `0xFD8005AC` | entry/power | Main standby/resume driver: selects FD8036F4 or FD80384C path, polls A44D00DC/A4140024/A44B0014/A4050002, invalidates state, and on init path does clock/PFC + MMC card setup/resume. |
| `0xFD80087C` | clock | Return (A4150000 & 0xF) != 3. |
| `0xFD80089A` | clock/PFC | Return (A4050124 & 8) == 0. |
| `0xFD8008A4` | time/delay | Variable-count wait/status routine around A44A0000/A44A0060..68 using FD80266C/FD8023DC arithmetic helpers; also checks/clears MSTPCR0 (`0xA4150030`) bit14 before the `A44A` sequence. |
| `0xFD8009B2` | time/delay | Delay/status wait using A44A registers and FD80266C/FD8023DC; count is scaled x100. |
| `0xFD8009C2` | power/reset | Clear A44D00D0 bit1 then halt loop. |
| `0xFD8009E8` | power/reset | Clear A44D00D0 bit1 and reset A44D00DC/A44D00D4/A44D00D8 state. |
| `0xFD800A06` | RTC/calendar | Read BCD date/time fields at A413FEC0/C2/C4/C6 and convert to integer time value. |
| `0xFD800AA8` | RTC/calendar | Read A413FEC0-derived time twice until stable. |
| `0xFD800AD2` | RTC/calendar | Time range/order comparison with wrap at 0xA8C000. |
| `0xFD800B7E` | keyscan | Test a bit in a key-matrix descriptor against scanned KEYSC matrix data (`1 << key & 0x1f`, row bit). |
| `0xFD800BA6` | keyscan | Configure KEYSC registers A44B000C..1C, wait for key scan, read 6-word key matrix A44B0000..0A, and match selectors. |
| `0xFD800C98` | keyscan | Key-scan/PFC configuration variant (A405009E/A405011C) calling FD800BA6(3,...). |
| `0xFD800CFA` | keyscan | Second key-matrix scan pattern variant using FD800BA6(3,...). |
| `0xFD800D22` | stub | Empty return stub. |
| `0xFD800D4C` | stub | Empty return stub (used as timeout source by FD800D5A/FD800D7C). |
| `0xFD800D5A` | MMCIF timeout | Timeout comparison helper built on FD800D4C/FD800D7C. |
| `0xFD800D7C` | MMCIF timeout | Return 0x7FFFFFFF (with stub FD800D4C). |
| `0xFD800D90` | PFC/clock | MMCIF-adjacent PFC/clock pin setup using A4050134/A4050156/A4050116/A4050114. |
| `0xFD800DCC` | clock | Read A4150038 (`MSTPCR2`) bit29, return the old value, and clear bit29 (module-stop/status test). |
| `0xFD800DF6` | MMCIF IRQ | Install MMCIF interrupt priority/mask A40800B0/A408000C and return prior bits. |
| `0xFD800E80` | MMCIF IRQ | Set MMCIF interrupt priority/mask A40800B0/A408000C. |
| `0xFD800EBA` | PFC/MMCIF | Delay/PFC A4050134 toggle sequence. |
| `0xFD800F0A` | MMCIF wait | Poll MMCIF interrupt/status with timeout via FD800D5A/FD800D7C. |
| `0xFD800F64` | MMCIF response | Capture 16-byte MMCIF response from A4CA0020..2C. |
| `0xFD800FC2` | MMCIF clock | Write MMCIF clock control A4CA0018=0x01061220. |
| `0xFD800FD2` | MMCIF clock | Write MMCIF clock control A4CA0018=0x010012A0. |
| `0xFD800FE2` | MMCIF DMA/status | Clear A4CA007C/FE00802C DMA bits and handle A4CA0048 status. |
| `0xFD801064` | MMCIF command | Generic MMCIF command wait/issue using A4CA0000/08/40/44; returns failure flag. |
| `0xFD8010CA` | MMCIF command | MMCIF command variant with optional 0x200000 flag/response path. |
| `0xFD801164` | MMCIF init | Card init/identification command sequence (CMD0/CMD1/CMD2/CMD3/CMD9/CMD7/CMD6 paths). |
| `0xFD8012B0` | MMCIF init | Ensure card selected/initialized; sets FD803D30. |
| `0xFD80130C` | MMCIF init | Full eMMC init: PFC/INTC/clock, FD801164, EXT_CSD retries, FD803B00 flag, SEC_COUNT FD803D24, geometry FD803D28/D2C, partition/EXT_CSD checks. |
| `0xFD80143C` | MMCIF init | Deselect/release card and clear FD803D30. |
| `0xFD801464` | MMCIF init | Abort/reset command helper (CMD12-like FD8010CA(0xC,...)). |
| `0xFD801484` | MMCIF geometry | Return cached partition sector count/attribute (EXT_CSD based) for partition 0..3. |
| `0xFD801576` | MMCIF address | Convert address <0xD0000000 to P2 uncached alias via 0xA0000000. |
| `0xFD8015B8` | MMCIF read | Multi-block MMCIF read with DMA (A4CA geometry, FE008020/FE00802C/FE009000, CMD18 0x124A0002). |
| `0xFD80173A` | MMCIF read | Read 512-byte EXT_CSD via MMCIF block path into caller buffer (CMD8 0x08480002). |
| `0xFD8017FE` | MMCIF read | Read CID (CMD10 path) into caller buffer using FD800F64. |
| `0xFD801898` | MMCIF partition | CMD6 partition/EXT_CSD switch, rereads EXT_CSD through E5200804 and verifies access bits. |
| `0xFD801A10` | MMCIF init | Lazy initialize card via FD8009C2/FD80130C; returns error if FD803B00 remains clear. |
| `0xFD801A46` | MMCIF read | Multi-block read retry wrapper around FD8015B8/FD801464/FD801A9E. |
| `0xFD801A9E` | MMCIF partition | Ensure selected partition matches request; retries FD801898 up to 3 times. |
| `0xFD801B28` | MMCIF command | CMD6/switch helper (0x01200100 config path) after FD8012B0. |
| `0xFD801B5A` | MMCIF init | Clear FD803B00, E5200800 and FD803D24 state. |
| `0xFD801B80` | PFC | PFC pin-mux configuration table A (A405xxxx; uses FD80089A). |
| `0xFD801C7A` | PFC | PFC pin-mux configuration table B (variant polarity on A405010C). |
| `0xFD801D94` | PFC | Small PFC pin configuration write set. |
| `0xFD801DCE` | PFC | Small PFC pin configuration write set (alternate). |
| `0xFD801DFA` | PFC | Call FD801D94 then jump FD801B80 (PFC profile A). |
| `0xFD801E0C` | PFC | Call FD801DCE then jump FD801C7A (PFC profile B). |
| `0xFD801E54` | stack | If enabled and caller SP is not in E5200000 page, save SP to FD803A0C. |
| `0xFD801E98` | stack | If enabled and caller SP is not in FD800000 region, save SP to FD803A10 and switch SP to FD800100+0x1FC. |
| `0xFD801EDC` | context | Save CPU/FPU/register context into FD803F00.., arm resume path at FD801F30, set A4150040 to FD801F30; ends in SLEEP instruction at FD801F2E. |
| `0xFD801EF2` | power/reset | Clear A4150020 bit5, write A4150040=0xA4800000 and A4520004=0xA507. |
| `0xFD802396` | state | Clear 16-byte block FD800000..0F and SynchronizeDataOperation. |
| `0xFD8023DC` | math | Software 64/32-bit divide/multiply helper (large arithmetic routine). |
| `0xFD80240A` | math | Software divide/multiply helper variant. |
| `0xFD8024E6` | math | Arithmetic helper sub-stub/normalization. |
| `0xFD802546` | math | Arithmetic helper sub-stub. |
| `0xFD80265C` | math | Arithmetic helper sub-stub. |
| `0xFD80266C` | math | 64x32-bit multiply/accumulate helper writing 64-bit result. |
| `0xFD8026A8` | memory | Optimized memcpy (forward/backward/alignment paths). |
| `0xFD802812` | memory | Optimized memcpy with unaligned destination fix-up. |
| `0xFD802CA2` | memory | Optimized 32-bit block memcpy variant. |
| `0xFD802D34` | INTC | Snapshot A4080000..B0 and FEC10010..40 registers into buffer (0x23 words). |
| `0xFD802E4C` | INTC | Restore INTC/FEC100 registers from buffer. |
| `0xFD802EFC` | INTC | Reset INTC/interrupt controller registers to fixed idle values. |
| `0xFD802F94` | cache | Write CCR=0x103 and InvalidateCacheBlock(0xA0000000). |
| `0xFD802FD4` | cache | Synchronize/scan-purge-invalidate cache arrays via F4000000; InvalidateCacheBlock. |
| `0xFD80304A` | cache | Call cache scan helper then set CCR bits 0x808 and invalidate. |
| `0xFD803068` | power/sleep | Save SR, switch/prepare stack, snapshot INTC, cache/clock state for sleep path. |
| `0xFD803134` | clock/power | Program CPG/PFC state: write `A4150044=0x80000000`, clear/set `PLLCR.PLLE` (`A4150024`), write `A4150028=0x07000000` then `0x87000000` and poll bit 31 clear, write `FCLKACR=0x157` (`A4150008`), `SPUCLKCR=0x183` (`A415003C`). `A4150028/44` are not public SH7724 CPG registers (SH7305 `PLL2CR`/`SSCGCR` offsets). |
| `0xFD80317A` | board/power | Write `FEC10048=0xA55A0000`, `FEC10044=0`, set `PLLCR.CKOFF` (`A4150024` bit 1), set PFC `A4050158` bit 15, clear `A405010C` bits 8-9. On legacy BSC parts `FEC10044` is `SDCR` and `FEC10048` is `RTCSR`. |
| `0xFD8031F0` | power/reset | Configure PFC/clock/peripheral registers including `FEC1002C`/`FEC10044=0` (`SDCR` clear on legacy BSC mapping), then enter halt loop (sleep/reset path). |
| `0xFD8033BC` | sleep/wake | Standby/sleep state machine: cache/INTC/FD8039A9/FD8031F0, VBR handling, jump to 0xA4800000 or 0xA0000000 via computed target (0xFD8030FE). |
| `0xFD8035C6` | sleep/wake | Loop calling `FD8033BC`; writes `STBCR` bits, sets `A4150040=FD801FC4` and `FD8039AC=FD8033BC`. |
| `0xFD803614` | wake/standby | Save VBR to `FD803990`, install temporary VBR; if `FEC10044` bit 10 is set, set `PLLCR.CKOFF`; clear `A4150028` bit 31, set `STBCR.STBY=1` and clear `RSTBY`, execute `SLEEP`, then restore `A4150028` bit 31, clear `CKOFF`, clear `STBCR` and restore VBR. |
| `0xFD80369A` | wake/self-refresh | Mode-1 entry path: mask interrupts/FPSCR, switch to RSRAM stack via `FD801E98(1)`, set `FEC10044` bit 10 (`FD80392A`), enter standby/sleep via `FD803614`, clear `FEC10044` bit 10 (`FD803938`), restore stack. It does not change PLL/S-clock dividers and does not access SH7724 DBSC `FD000xxx`. |
| `0xFD8036F4` | power/sleep | Standby/sleep entry setup: save SR/VBR, cache/CCR setup, INTC snapshot `FD803E00` (`FD802D34`), context save/sleep `FD801EDC`/`FD801F30`, and clock/PFC/refresh setup through `FD80317A`/`FD803134`/`FD8031F0`. No DBSC access. |
| `0xFD80384C` | power/sleep | Alternate low-power entry: save SR/VBR, cache/INTC snapshot, context save/sleep `FD801EDC`, clock/PFC setup `FD803134`, bracketed by `FD80392A` (set `FEC10044` bit 10) and `FD803938` (clear it). No DBSC access. |
| `0xFD80392A` | power | Set `FEC10044` bit 10 (`0x400`), matching legacy BSC `SDCR.RMODE` self-refresh-mode control. |
| `0xFD803938` | power | Clear `FEC10044` bit 10 (`0x400`), matching legacy BSC `SDCR.RMODE`. |


### Additional leaf/vector helpers not in the normal-function table

These addresses are valid code in the relocated blob but were not marked as
normal functions by the initial function recovery; they are either leaf
helpers, exception-return stubs, or continuation/trampoline code.

| Address | Category | Observed role |
|---|---|---|
| `0xFD80088A` | leaf | `((A4150000 & 0x00F00000) != 0)`; code following `FD80087C`'s `rts`/delay slot |
| `0xFD800D8C` | stub | `rts`/`nop` leaf stub |
| `0xFD800DF2` | stub | `rts`/`nop` leaf stub |
| `0xFD800E38` | MMCIF IRQ | MMCIF interrupt setup variant touching `A40800B0`/`A40800F0` |
| `0xFD801E50` | vector | `rte`/`nop` stub (`VBR` is set to `0xFD801E50 - 0x100 = 0xFD801D50` in sleep paths) |
| `0xFD801F30` | wake/context | Continuation after `sleep` at `0xFD801F2E`: clears `STBCR` bit 5, writes `BAR` (`A4150040`)=`0xA4800000`, writes RWDT `RWTCSR` (`A4520004`)=`0xA507`, restores FPU/GPR/banked registers from `FD803F00` and returns |
| `0xFD801FC4` | wake/trampoline | `SLEEP` wake trampoline: writes RWDT `RWTCSR` (`0xA4520004`) = `0xA507` (key `A5`, `TME=0`, `CKS=111`, stopping the RWDT), sets `SP = 0xE52007FC` in ILRAM, and jumps through `*0xFD8039AC` (normally `FD8033BC`) |
| `0xFD802150`, `0xFD802350` | vector | Additional `rte`/`nop` stubs in the vector/code pocket |
| `0xFD802364` | state | Ensure upper byte of `FD800010` is `0xCA00`; returns current value |
| `0xFD80237C` | state | Copy 16 bytes `FD803980 -> FD800000` |
| `0xFD8023AE` | state | Compare 16 bytes at `FD800000` vs `FD803980`; returns equal flag |
| `0xFD8032FA` | clock/PFC | Set MSTPCR2 (`0xA4150038`) bit12 and clear bit14; pulse `0xA4600004`, set `A4050158` bits, and update `0xA4CC009C`/`0xA4050182`. |
| `0xFD80333C` | clock | Set MSTPCR2 bit29 (`0x20000000`). |
| `0xFD80334C` | clock/PFC | Set MSTPCR2 bit12 and clear bit14; same `A4600004`/PFC/A4CC register side effects as `FD8032FA`. |
| `0xFD803390` | clock | Clear MSTPCR2 bit29 (`0xDFFFFFFF`). |

The range `0xFD801D50..0xFD802224` also contains exception/standby vector
code and literal pools around the `sleep`/wake sequence; not every byte is a
callable C-style function. The `FD8030FE` exit is an indirect transfer to
`0xA4800000` or `0xA0000000` depending on `A415004C & 0x18`, not a normal
call graph target.

## 4. P1 gateway stubs, tables and wrappers `[STATIC]`

### Dispatch structure

Each gateway stub is `mov.l <table>,r2; shll2 r0; mov.l @(r0,r2),r0; jmp @r0; nop`.
Each service wrapper is the inverse fixed-index thunk:
`mov.l <slot>,r1; mov.l @r1,r1; jmp @r1; mov #<index>,r0`.
Consequently:

```text
public syscall or internal caller
  -> service wrapper 0x8C57Exxx (sets r0 = service index)
    -> slot 0xFD8003xx (holds P1 gateway-stub address)
      -> gateway stub 0x8C004xxx (loads table, indexes by r0)
        -> concrete implementation in the 16 MiB main image
```

The blob at `0xFD800400` is not reached through these gateway tables. It is
loaded from the pointer at `0xFD803A04`. Conversely, the concrete gateway
targets are in-image functions; no gateway target lies in `0xFD800xxx`.

### Gateway table sizes and roles

Some tables are packed next to other data or share adjacent tables. The
following lengths stop at the first next table/data word, not at the end
of the contiguous pointer-looking run.

| Slot | Gateway stub | Table | Entries | Wrappers / used indices | Role and evidence |
|---:|---:|---:|---:|---:|---|
| `0xFD800320` | `0x8C004020` | `0x8C175D30` | 91 | 5 (`0,1,2,3,15`) | TTS/text-processing service; target functions in `0x8C011xxx..0x8C016xxx` share TTS/ttslib code and data |
| `0xFD800324` | `0x8C004010` | `0x8C175D14` | 7 | 2 (`5,6`) | System sound/beep/volume control; entries 0-6 confirmed in `05-audio.md` |
| `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 117 | 56 | Display/UI/LCDC service; index 20 is rectangle refresh, index 52 returns screen dimensions, index 23 is the display update/full path |
| `0xFD80032C` | `0x8C004040` | `0x8C1783C8` | 13 | 4 (`3,4,7,10`) | Drive/media access, mount and transaction state; target `0x8C067D36` is the per-file-access begin/end callback; `\\crd0` strings in target `0x8C068024` |
| `0xFD800330` | `0x8C004050` | `0x8C178418` | 76 | 52 | Mixed system/UI resource, timing and utility service; target clusters include `0x8C02Cxxx` timers/state, `0x8C048xxx` UI callbacks, `0x8C09Fxxx`/`0x8C0Axxxx` input/power-related helpers |
| `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 45 | 30 | File/volume API; entries map to `0x8C02Fxxx..0x8C031xxx` open/read/write/seek/stat/delete/rename backend and `0x8C06FCxx` helpers |
| `0xFD800338` | `0x8C0040C0` | `0x8C1BDEA8` | 22 | 0 | Serial/SCIF-style transport and ring-buffer service. Targets `0x8C06BC5C..0x8C06CB44` use register window `0xA4410000` offsets `+0x00..+0x1C`, PFC registers `0xA405010A`/`0xA4050180`, and byte-ring indices/counters at `0x8C60DA60..0x8C60DA70`; no SPU/FSI/audio-DMA references. No wrapper in the image references this slot |
| `0xFD80033C` | `0x8C0040F0` | `0x8C1CCBA0` | **6** | 2 (`4,5`) | Board/sub-controller mailbox and status/message service; first six targets at `0x8C09DFxx..0x8C09E38E` handle an 8-byte mailbox at `A413FEC2`/`A413FEDC..FEDE`; next four words are pointers to TLB/address/protection error strings, not functions |
| `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 32 | 19 | USB host/transfer gateway; targets `0x8C0A85FE`/`0x8C0A80AE` etc. contain HostOpen/RXBLK/waiting_connect/CLOSEF strings and access `A4D80000` USB registers; other entries cover USB host/device state helpers. Entry 24 is `0x8C04E774` (wrapper `0x8C57F0E8`) |
| `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 42 | 27 | Board status, battery/charging, encoding conversion and misc system utilities (indices `0..41`). Targets 0–27 include `0x8C0705DC`/`0x8C0705E0` battery/status tables, `0x8C01C0AC`/`0x8C01C0EA` SJIS/GB/KSC↔Unicode tables, `0x8C01BC18` BCD conversion, `0x8C0A9228`/`0x8C0A9126` info fields; entry 28 is P2 alias `0xAC0011C6` (P1 `0x8C0011C6`), entries 29–41 are additional board/time/utility helpers (`0x8C082A5A`, `0x8C0A91BA`, `0x8C0A9378`, `0x8C070E76`, `0x8C071474`, `0x8C01F0C0`, `0x8C024A5C`, `0x8C0715BA`, `0x8C0A9408`, `0x8C02B0FE`, `0x8C02B104`, `0x8C02B130`, `0x8C01BFEA`) |
| `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 39 | 30 | Audio/media playback and TTS/voice engine gateway; entry 0 `0x8C0048C6`, entry 1 `0x8C004A5C`, entry 2 `0x8C004B20`, entry 37 `0x8C005C84` reach media/TTS functions (`0x8C016BC2`, `0x8C0698D4`, etc.) |
| `0xFD80034C` | — | — | 0 | 0 | Unset slot (initialized to zero by omission) |
| `0xFD800350` | `0x8C0040A0` | `0x8C17EB8C` | 6 | 2 (`0,1`) | D01 add-in loader/launcher; entries 0-5 documented in `02-addin-abi.md`; wrappers `0x8C57EC68`/`0x8C57EC74` have no detected callers |
| `0xFD800354` | `0x8C0040D0` | `0x8C1BDFBC` | 1 | 1 (`0`) | Single target `0x8C0C1F4C`; called from `0x8C5401E8`, which performs character case/filter mapping before the call |
| `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 23 | 19 | Framebuffer 2D rectangle/blit/fill primitives; targets `0x8C009E76`/`0x8C00A416` write `0xACA00000` framebuffer, `0x8C008CC4` handles rectangle-list clipping |
| `0xFD80035C` | `0x8C004080` | `0x8C17E390` | 3 | 3 (`0,1,2`) | File-backed image/object display helper (`0x8C0449D0`, `0x8C044892`, `0x8C046A1A`); uses file API and checks `0x58×0x30` bounds |
| `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | **20** | 10 (`3,5,6,8,9,11,13,15,16,18`) | Font/text rendering gateway; targets `0x8C034256..0x8C034614` operate through font-engine object `0x8C603BB0`, draw/measure UTF-16 strings, and perform fixed-point 16.16 text positioning |
| `0xFD800364` | `0x8C004070` | `0x8C178AE4` | 3 | 2 (`1,2`) | JPEG/image decode and conversion gateway; targets `0x8C038xxx` provide row copy/scale and component/geometry conversion near `test01.jpg..test19.jpg` strings |

The 20- vs 26-entry confusion for `0x8C17EB3C`: `0x8C17EB3C + 20*4 = 0x8C17EB8C`,
which is the start of the separate D01-loader table for stub `0x8C0040A0`.
The words following entry 19 of `0x8C17EB3C` belong to that separate table.

The same caution applies to `0x8C1CCBA0`: `0x8C1CCBD4`, `0x8C1CCBE8`,
`0x8C1CCBFC`, `0x8C1CCC14` are ASCII strings (`ADDRESS(R) ERROR!`,
`ADDRESS(W) ERROR!`, `PROTECT(R) EXCEPTION!`, `PROTECT(W) EXCEPTION!`),
not code targets.

### Full wrapper mapping

The complete slot/index/target resolution for all 264 wrappers is listed
below. The caller and syscall columns are counts from static call-site
analysis.

<details>
<summary>All 264 service wrappers</summary>

| Wrapper | Slot | Stub | Table | Index | Target | Callers | Syscalls |
|---|---:|---:|---:|---:|---|---:|---|
| `0x8C57E614` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 35 | `0x8C024A5C` | 1 | 0 |
| `0x8C57E620` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 13 | `0x8C0068C0` | 10 | 20 |
| `0x8C57E62C` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 1 | `0x8C004A5C` | 20 | 39 |
| `0x8C57E638` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 15 | `0x8C006914` | 2 | 10 |
| `0x8C57E644` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 18 | `0x8C0069DA` | 8 | 2 |
| `0x8C57E650` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 19 | `0x8C0069E0` | 6 | 0 |
| `0x8C57E65C` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 26 | `0x8C005A0C` | 4 | 5 |
| `0x8C57E668` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 24 | `0x8C00585C` | 1 | 1 |
| `0x8C57E674` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 25 | `0x8C005980` | 1 | 3 |
| `0x8C57E680` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 16 | `0x8C004FAC` | 1 | 0 |
| `0x8C57E68C` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 22 | `0x8C0054EA` | 1 | 3 |
| `0x8C57E698` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 23 | `0x8C0056C4` | 1 | 3 |
| `0x8C57E6A4` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 20 | `0x8C00538C` | 1 | 2 |
| `0x8C57E6B0` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 21 | `0x8C004E4A` | 1 | 5 |
| `0x8C57E6BC` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 12 | `0x8C004DC4` | 1 | 1 |
| `0x8C57E6C8` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 27 | `0x8C005248` | 2 | 2 |
| `0x8C57E6D4` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 6 | `0x8C004D18` | 2 | 11 |
| `0x8C57E6E0` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 10 | `0x8C0067FE` | 1 | 2 |
| `0x8C57E6EC` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 0 | `0x8C0048C6` | 14 | 35 |
| `0x8C57E6F8` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 37 | `0x8C005C84` | 0 | 0 |
| `0x8C57E704` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 34 | `0x8C006374` | 1 | 3 |
| `0x8C57E710` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 33 | `0x8C0061E0` | 1 | 1 |
| `0x8C57E71C` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 28 | `0x8C005DFE` | 2 | 13 |
| `0x8C57E728` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 32 | `0x8C0060D8` | 1 | 13 |
| `0x8C57E734` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 30 | `0x8C006606` | 3 | 14 |
| `0x8C57E740` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 31 | `0x8C006772` | 2 | 13 |
| `0x8C57E74C` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 17 | `0x8C0069C8` | 5 | 0 |
| `0x8C57E758` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 4 | `0x8C004ACA` | 1 | 2 |
| `0x8C57E764` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 3 | `0x8C004AC6` | 1 | 2 |
| `0x8C57E770` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 5 | `0x8C004C2C` | 1 | 2 |
| `0x8C57E77C` | `0xFD800348` | `0x8C004000` | `0x8C175BA0` | 14 | `0x8C004DBC` | 1 | 10 |
| `0x8C57E788` | `0xFD800324` | `0x8C004010` | `0x8C175D14` | 5 | `0x8C00B10A` | 1 | 1 |
| `0x8C57E794` | `0xFD800324` | `0x8C004010` | `0x8C175D14` | 6 | `0x8C00AD28` | 1 | 3 |
| `0x8C57E7A0` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 26 | `0x8C006EDC` | 7 | 3 |
| `0x8C57E7AC` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 34 | `0x8C007B76` | 9 | 2 |
| `0x8C57E7B8` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 37 | `0x8C007C4E` | 8 | 0 |
| `0x8C57E7C4` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 24 | `0x8C006D28` | 13 | 82 |
| `0x8C57E7D0` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 52 | `0x8C006E10` | 23 | 145 |
| `0x8C57E7DC` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 104 | `0x8C006E2C` | 13 | 32 |
| `0x8C57E7E8` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 25 | `0x8C006E1C` | 38 | 53 |
| `0x8C57E7F4` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 89 | `0x8C0212A4` | 4 | 0 |
| `0x8C57E800` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 90 | `0x8C0212AC` | 3 | 0 |
| `0x8C57E80C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 36 | `0x8C007C12` | 1 | 0 |
| `0x8C57E818` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 30 | `0x8C007A7C` | 1 | 1 |
| `0x8C57E824` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 47 | `0x8C008770` | 1 | 100 |
| `0x8C57E830` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 112 | `0x8C00879C` | 1 | 106 |
| `0x8C57E83C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 48 | `0x8C008786` | 3 | 106 |
| `0x8C57E848` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 15 | `0x8C007706` | 1 | 47 |
| `0x8C57E854` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 23 | `0x8C01F296` | 20 | 31 |
| `0x8C57E860` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 20 | `0x8C01F3BC` | 3 | 123 |
| `0x8C57E86C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 12 | `0x8C007312` | 1 | 2 |
| `0x8C57E878` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 11 | `0x8C00730C` | 2 | 39 |
| `0x8C57E884` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 13 | `0x8C00764A` | 1 | 80 |
| `0x8C57E890` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 2 | `0x8C006F62` | 11 | 37 |
| `0x8C57E89C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 3 | `0x8C006F6C` | 9 | 32 |
| `0x8C57E8A8` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 4 | `0x8C006F76` | 9 | 32 |
| `0x8C57E8B4` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 1 | `0x8C006F58` | 12 | 37 |
| `0x8C57E8C0` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 84 | `0x8C021596` | 3 | 148 |
| `0x8C57E8CC` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 88 | `0x8C0211C4` | 4 | 0 |
| `0x8C57E8D8` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 86 | `0x8C0215AC` | 4 | 148 |
| `0x8C57E8E4` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 82 | `0x8C021546` | 1 | 60 |
| `0x8C57E8F0` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 35 | `0x8C007C06` | 9 | 0 |
| `0x8C57E8FC` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 32 | `0x8C007B14` | 2 | 1 |
| `0x8C57E908` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 28 | `0x8C007A1C` | 2 | 1 |
| `0x8C57E914` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 116 | `0x8C021844` | 1 | 0 |
| `0x8C57E920` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 115 | `0x8C007304` | 1 | 81 |
| `0x8C57E92C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 8 | `0x8C0072EA` | 3 | 83 |
| `0x8C57E938` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 107 | `0x8C00727E` | 1 | 33 |
| `0x8C57E944` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 106 | `0x8C007276` | 1 | 33 |
| `0x8C57E950` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 6 | `0x8C007264` | 2 | 100 |
| `0x8C57E95C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 111 | `0x8C0072E2` | 1 | 146 |
| `0x8C57E968` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 5 | `0x8C00725E` | 3 | 146 |
| `0x8C57E974` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 109 | `0x8C0072B0` | 1 | 31 |
| `0x8C57E980` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 110 | `0x8C0072DC` | 2 | 31 |
| `0x8C57E98C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 108 | `0x8C0072AA` | 1 | 31 |
| `0x8C57E998` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 1 | `0x8C004198` | 24 | 37 |
| `0x8C57E9A4` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 26 | `0x8C02D832` | 2 | 4 |
| `0x8C57E9B0` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 73 | `0x8C02DBC2` | 19 | 11 |
| `0x8C57E9BC` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 58 | `0x8C02DBB6` | 2 | 8 |
| `0x8C57E9C8` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 11 | `0x8C00975C` | 12 | 10 |
| `0x8C57E9D4` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 8 | `0x8C02BFC2` | 3 | 0 |
| `0x8C57E9E0` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 12 | `0x8C0097DE` | 12 | 11 |
| `0x8C57E9EC` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 10 | `0x8C02C04C` | 9 | 6 |
| `0x8C57E9F8` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 5 | `0x8C02D7CE` | 3 | 0 |
| `0x8C57EA04` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 72 | `0x8C0A2028` | 2 | 0 |
| `0x8C57EA10` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 8 | `0x8C00AC54` | 1 | 0 |
| `0x8C57EA1C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 18 | `0x8C02C59E` | 6 | 99 |
| `0x8C57EA28` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 6 | `0x8C009ACC` | 2 | 4 |
| `0x8C57EA34` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 5 | `0x8C00993C` | 5 | 51 |
| `0x8C57EA40` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 4 | `0x8C009938` | 3 | 4 |
| `0x8C57EA4C` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 15 | `0x8C009C3C` | 1 | 0 |
| `0x8C57EA58` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 0 | `0x8C0098FE` | 1 | 0 |
| `0x8C57EA64` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 17 | `0x8C009C6C` | 1 | 0 |
| `0x8C57EA70` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 14 | `0x8C009C1C` | 7 | 9 |
| `0x8C57EA7C` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 21 | `0x8C008B00` | 1 | 0 |
| `0x8C57EA88` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 16 | `0x8C009C42` | 1 | 0 |
| `0x8C57EA94` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 22 | `0x8C00AC66` | 15 | 10 |
| `0x8C57EAA0` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 13 | `0x8C009B84` | 2 | 2 |
| `0x8C57EAAC` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 3 | `0x8C009930` | 5 | 0 |
| `0x8C57EAB8` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 2 | `0x8C009928` | 4 | 0 |
| `0x8C57EAC4` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 19 | `0x8C009CB0` | 1 | 0 |
| `0x8C57EAD0` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 18 | `0x8C009C98` | 2 | 0 |
| `0x8C57EADC` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 16 | `0x8C04823C` | 1 | 65 |
| `0x8C57EAE8` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 75 | `0x8C02BEAE` | 1 | 0 |
| `0x8C57EAF4` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 71 | `0x8C04822C` | 2 | 82 |
| `0x8C57EB00` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 6 | `0x8C02BF5C` | 5 | 0 |
| `0x8C57EB0C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 2 | `0x8C02BFE2` | 1 | 0 |
| `0x8C57EB18` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 3 | `0x8C02C040` | 1 | 0 |
| `0x8C57EB24` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 38 | `0x8C02D8D4` | 3 | 0 |
| `0x8C57EB30` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 61 | `0x8C02DC42` | 4 | 0 |
| `0x8C57EB3C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 37 | `0x8C02D892` | 6 | 2 |
| `0x8C57EB48` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 36 | `0x8C02D8B2` | 3 | 2 |
| `0x8C57EB54` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 27 | `0x8C02D852` | 0 | 0 |
| `0x8C57EB60` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 28 | `0x8C02D872` | 1 | 0 |
| `0x8C57EB6C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 30 | `0x8C02D812` | 0 | 0 |
| `0x8C57EB78` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 29 | `0x8C02D7F2` | 0 | 0 |
| `0x8C57EB84` | `0xFD800358` | `0x8C0040B0` | `0x8C17EC8C` | 20 | `0x8C009E52` | 5 | 9 |
| `0x8C57EB90` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 0 | `0x8C02C38C` | 22 | 59 |
| `0x8C57EB9C` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 8 | `0x8C0344C6` | 1 | 100 |
| `0x8C57EBA8` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 9 | `0x8C0344EC` | 1 | 100 |
| `0x8C57EBB4` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 16 | `0x8C0345EA` | 1 | 100 |
| `0x8C57EBC0` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 13 | `0x8C034584` | 1 | 2 |
| `0x8C57EBCC` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 15 | `0x8C0345BE` | 1 | 1 |
| `0x8C57EBD8` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 18 | `0x8C034614` | 1 | 0 |
| `0x8C57EBE4` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 3 | `0x8C0342D4` | 0 | 0 |
| `0x8C57EBF0` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 11 | `0x8C034520` | 1 | 100 |
| `0x8C57EBFC` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 5 | `0x8C03437C` | 1 | 100 |
| `0x8C57EC08` | `0xFD800360` | `0x8C004090` | `0x8C17EB3C` | 6 | `0x8C03441C` | 1 | 100 |
| `0x8C57EC14` | `0xFD800364` | `0x8C004070` | `0x8C178AE4` | 1 | `0x8C038D02` | 1 | 22 |
| `0x8C57EC20` | `0xFD800364` | `0x8C004070` | `0x8C178AE4` | 2 | `0x8C038D32` | 2 | 0 |
| `0x8C57EC2C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 19 | `0x8C039C20` | 5 | 100 |
| `0x8C57EC38` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 59 | `0x8C03A42E` | 1 | 1 |
| `0x8C57EC44` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 14 | `0x8C039946` | 1 | 3 |
| `0x8C57EC50` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 4 | `0x8C048C72` | 23 | 35 |
| `0x8C57EC5C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 65 | `0x8C048CB0` | 1 | 2 |
| `0x8C57EC68` | `0xFD800350` | `0x8C0040A0` | `0x8C17EB8C` | 0 | `0x8C03BE16` | 0 | 0 |
| `0x8C57EC74` | `0xFD800350` | `0x8C0040A0` | `0x8C17EB8C` | 1 | `0x8C03BE12` | 0 | 0 |
| `0x8C57EC80` | `0xFD80035C` | `0x8C004080` | `0x8C17E390` | 0 | `0x8C0449D0` | 1 | 2 |
| `0x8C57EC8C` | `0xFD80035C` | `0x8C004080` | `0x8C17E390` | 2 | `0x8C046A1A` | 1 | 0 |
| `0x8C57EC98` | `0xFD80035C` | `0x8C004080` | `0x8C17E390` | 1 | `0x8C044892` | 2 | 3 |
| `0x8C57ECA4` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 24 | `0x8C0A2FAA` | 1 | 1 |
| `0x8C57ECB0` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 68 | `0x8C0A47A0` | 1 | 0 |
| `0x8C57ECBC` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 25 | `0x8C0A3316` | 1 | 1 |
| `0x8C57ECC8` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 24 | `0x8C03101C` | 1 | 2 |
| `0x8C57ECD4` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 41 | `0x8C02B9B4` | 2 | 0 |
| `0x8C57ECE0` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 13 | `0x8C030402` | 6 | 234 |
| `0x8C57ECEC` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 14 | `0x8C030554` | 1 | 23 |
| `0x8C57ECF8` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 36 | `0x8C030682` | 1 | 0 |
| `0x8C57ED04` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 15 | `0x8C03077A` | 1 | 20 |
| `0x8C57ED10` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 6 | `0x8C02F9C2` | 1 | 3 |
| `0x8C57ED1C` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 4 | `0x8C02F6F6` | 1 | 3 |
| `0x8C57ED28` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 5 | `0x8C02F890` | 1 | 1 |
| `0x8C57ED34` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 27 | `0x8C030C58` | 1 | 1 |
| `0x8C57ED40` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 35 | `0x8C0316A0` | 2 | 0 |
| `0x8C57ED4C` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 1 | `0x8C02F08C` | 2 | 1 |
| `0x8C57ED58` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 40 | `0x8C02F1EC` | 1 | 0 |
| `0x8C57ED64` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 3 | `0x8C02F598` | 5 | 46 |
| `0x8C57ED70` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 12 | `0x8C0302F4` | 2 | 180 |
| `0x8C57ED7C` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 37 | `0x8C031732` | 7 | 2 |
| `0x8C57ED88` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 2 | `0x8C02F37C` | 1 | 1 |
| `0x8C57ED94` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 39 | `0x8C02F468` | 1 | 0 |
| `0x8C57EDA0` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 38 | `0x8C031854` | 1 | 0 |
| `0x8C57EDAC` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 29 | `0x8C030E48` | 8 | 2 |
| `0x8C57EDB8` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 7 | `0x8C02FB04` | 2 | 226 |
| `0x8C57EDC4` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 33 | `0x8C02FF14` | 1 | 19 |
| `0x8C57EDD0` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 8 | `0x8C02FC62` | 3 | 209 |
| `0x8C57EDDC` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 16 | `0x8C0308CC` | 1 | 1 |
| `0x8C57EDE8` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 42 | `0x8C06FD22` | 3 | 13 |
| `0x8C57EDF4` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 44 | `0x8C06FD16` | 2 | 5 |
| `0x8C57EE00` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 43 | `0x8C06FCAC` | 2 | 13 |
| `0x8C57EE0C` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 19 | `0x8C030C18` | 0 | 0 |
| `0x8C57EE18` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 10 | `0x8C030084` | 4 | 225 |
| `0x8C57EE24` | `0xFD800334` | `0x8C004060` | `0x8C1787B8` | 9 | `0x8C02FDE2` | 1 | 47 |
| `0x8C57EE30` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 33 | `0x8C071474` | 2 | 31 |
| `0x8C57EE3C` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 13 | `0x8C0A9482` | 0 | 0 |
| `0x8C57EE48` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 14 | `0x8C0A949C` | 0 | 0 |
| `0x8C57EE54` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 1 | `0x8C0A9308` | 4 | 0 |
| `0x8C57EE60` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 31 | `0x8C0A9378` | 3 | 0 |
| `0x8C57EE6C` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 39 | `0x8C02B104` | 3 | 0 |
| `0x8C57EE78` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 21 | `0x8C07034E` | 2 | 0 |
| `0x8C57EE84` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 2 | `0x8C0A9126` | 2 | 0 |
| `0x8C57EE90` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 34 | `0x8C01F0C0` | 4 | 0 |
| `0x8C57EE9C` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 18 | `0x8C070230` | 2 | 0 |
| `0x8C57EEA8` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 30 | `0x8C0A91BA` | 1 | 0 |
| `0x8C57EEB4` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 7 | `0x8C070D74` | 1 | 12 |
| `0x8C57EEC0` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 0 | `0x8C0A9228` | 2 | 0 |
| `0x8C57EECC` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 32 | `0x8C070E76` | 12 | 1 |
| `0x8C57EED8` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 37 | `0x8C0A9408` | 2 | 0 |
| `0x8C57EEE4` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 19 | `0x8C01C0AC` | 1 | 100 |
| `0x8C57EEF0` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 8 | `0x8C07031A` | 0 | 0 |
| `0x8C57EEFC` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 41 | `0x8C01BFEA` | 3 | 0 |
| `0x8C57EF08` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 12 | `0x8C01BC18` | 1 | 1 |
| `0x8C57EF14` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 11 | `0x8C0A944A` | 1 | 0 |
| `0x8C57EF20` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 40 | `0x8C02B130` | 3 | 0 |
| `0x8C57EF2C` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 22 | `0x8C070354` | 1 | 0 |
| `0x8C57EF38` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 17 | `0x8C0A964E` | 0 | 0 |
| `0x8C57EF44` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 36 | `0x8C0715BA` | 1 | 0 |
| `0x8C57EF50` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 20 | `0x8C01C0EA` | 1 | 103 |
| `0x8C57EF5C` | `0xFD800344` | `0x8C0040E0` | `0x8C1BE1B0` | 38 | `0x8C02B0FE` | 3 | 0 |
| `0x8C57EF68` | `0xFD80033C` | `0x8C0040F0` | `0x8C1CCBA0` | 5 | `0x8C09DFBA` | 1 | 7 |
| `0x8C57EF74` | `0xFD80033C` | `0x8C0040F0` | `0x8C1CCBA0` | 4 | `0x8C09DFB6` | 1 | 6 |
| `0x8C57EF80` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 43 | `0x8C09F310` | 2 | 0 |
| `0x8C57EF8C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 62 | `0x8C0A0162` | 9 | 5 |
| `0x8C57EF98` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 60 | `0x8C09FA74` | 2 | 67 |
| `0x8C57EFA4` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 46 | `0x8C09F9F0` | 6 | 104 |
| `0x8C57EFB0` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 42 | `0x8C09F300` | 1 | 7 |
| `0x8C57EFBC` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 49 | `0x8C09FD16` | 2 | 1 |
| `0x8C57EFC8` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 41 | `0x8C09F254` | 1 | 7 |
| `0x8C57EFD4` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 48 | `0x8C09FCF2` | 1 | 0 |
| `0x8C57EFE0` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 64 | `0x8C09F852` | 18 | 11 |
| `0x8C57EFEC` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 66 | `0x8C04A0EA` | 9 | 3 |
| `0x8C57EFF8` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 53 | `0x8C09FD4C` | 1 | 0 |
| `0x8C57F004` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 52 | `0x8C09FD36` | 1 | 0 |
| `0x8C57F010` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 63 | `0x8C0A01E8` | 3 | 82 |
| `0x8C57F01C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 67 | `0x8C0A01AC` | 5 | 16 |
| `0x8C57F028` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 54 | `0x8C0A0730` | 1 | 0 |
| `0x8C57F034` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 56 | `0x8C0A06C6` | 1 | 0 |
| `0x8C57F040` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 29 | `0x8C04DACA` | 1 | 0 |
| `0x8C57F04C` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 10 | `0x8C0A8E7A` | 3 | 0 |
| `0x8C57F058` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 11 | `0x8C0A8E9E` | 3 | 0 |
| `0x8C57F064` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 1 | `0x8C0A8BFC` | 4 | 0 |
| `0x8C57F070` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 31 | `0x8C04DAFC` | 1 | 0 |
| `0x8C57F07C` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 16 | `0x8C0A8F62` | 6 | 0 |
| `0x8C57F088` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 8 | `0x8C0A8DC0` | 1 | 0 |
| `0x8C57F094` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 30 | `0x8C0A8BC2` | 1 | 0 |
| `0x8C57F0A0` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 18 | `0x8C0A8FD2` | 3 | 0 |
| `0x8C57F0AC` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 0 | `0x8C0A8B58` | 2 | 0 |
| `0x8C57F0B8` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 25 | `0x8C04E8D4` | 1 | 0 |
| `0x8C57F0C4` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 23 | `0x8C04E95E` | 2 | 0 |
| `0x8C57F0D0` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 21 | `0x8C04DAF2` | 1 | 0 |
| `0x8C57F0DC` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 27 | `0x8C04DAE8` | 1 | 0 |
| `0x8C57F0E8` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 24 | `0x8C04E774` | 14 | 9 |
| `0x8C57F0F4` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 4 | `0x8C0A8CD2` | 2 | 0 |
| `0x8C57F100` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 2 | `0x8C0A8C78` | 2 | 0 |
| `0x8C57F10C` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 5 | `0x8C0A8D16` | 2 | 0 |
| `0x8C57F118` | `0xFD800340` | `0x8C004100` | `0x8C1CDF3C` | 3 | `0x8C0A8CA6` | 1 | 0 |
| `0x8C57F124` | `0xFD800320` | `0x8C004020` | `0x8C175D30` | 0 | `0x8C011BB0` | 1 | 0 |
| `0x8C57F130` | `0xFD800320` | `0x8C004020` | `0x8C175D30` | 3 | `0x8C011F58` | 1 | 0 |
| `0x8C57F13C` | `0xFD800320` | `0x8C004020` | `0x8C175D30` | 2 | `0x8C011DD0` | 1 | 0 |
| `0x8C57F148` | `0xFD800320` | `0x8C004020` | `0x8C175D30` | 15 | `0x8C012E3E` | 1 | 0 |
| `0x8C57F154` | `0xFD800320` | `0x8C004020` | `0x8C175D30` | 1 | `0x8C011CC0` | 1 | 0 |
| `0x8C57F160` | `0xFD80032C` | `0x8C004040` | `0x8C1783C8` | 3 | `0x8C067E3A` | 16 | 3 |
| `0x8C57F16C` | `0xFD80032C` | `0x8C004040` | `0x8C1783C8` | 7 | `0x8C067D36` | 26 | 1 |
| `0x8C57F178` | `0xFD80032C` | `0x8C004040` | `0x8C1783C8` | 4 | `0x8C067F18` | 12 | 3 |
| `0x8C57F184` | `0xFD80032C` | `0x8C004040` | `0x8C1783C8` | 10 | `0x8C068154` | 25 | 3 |
| `0x8C57F190` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 22 | `0x8C04A062` | 6 | 7 |
| `0x8C57F19C` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 23 | `0x8C04A0A6` | 9 | 55 |
| `0x8C57F1A8` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 21 | `0x8C048302` | 9 | 33 |
| `0x8C57F1B4` | `0xFD800330` | `0x8C004050` | `0x8C178418` | 70 | `0x8C048362` | 1 | 99 |
| `0x8C57F1C0` | `0xFD800354` | `0x8C0040D0` | `0x8C1BDFBC` | 0 | `0x8C0C1F4C` | 1 | 7 |
| `0x8C57F1CC` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 66 | `0x8C06DC2A` | 1 | 39 |
| `0x8C57F1D8` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 59 | `0x8C06D78E` | 2 | 0 |
| `0x8C57F1E4` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 58 | `0x8C06D78A` | 2 | 0 |
| `0x8C57F1F0` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 65 | `0x8C06D672` | 6 | 39 |
| `0x8C57F1FC` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 64 | `0x8C06D62E` | 8 | 39 |
| `0x8C57F208` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 95 | `0x8C06DCE2` | 4 | 131 |
| `0x8C57F214` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 60 | `0x8C06D7EA` | 2 | 0 |
| `0x8C57F220` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 80 | `0x8C06E946` | 1 | 0 |
| `0x8C57F22C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 77 | `0x8C06E5D8` | 1 | 0 |
| `0x8C57F238` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 97 | `0x8C006F8E` | 1 | 14 |
| `0x8C57F244` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 98 | `0x8C006F98` | 1 | 14 |
| `0x8C57F250` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 99 | `0x8C006FA2` | 1 | 14 |
| `0x8C57F25C` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 96 | `0x8C006F80` | 1 | 14 |
| `0x8C57F268` | `0xFD800328` | `0x8C004030` | `0x8C177FD8` | 93 | `0x8C06D9D2` | 3 | 0 |

</details>

### Full gateway-table entry index

The 546 logical entries are listed below as `index:target` under each
slot. Entries used by service wrappers are the implementations reachable
through the fixed-index wrapper thunks; all targets are in-image code
addresses.

<details>
<summary>All 17 gateway tables (546 entries)</summary>


**Slot `0xFD800320`** (table `0x8C175D30`, stub `0x8C004020`)

`index:target`

0:`0x8C011BB0` 1:`0x8C011CC0` 2:`0x8C011DD0` 3:`0x8C011F58` 4:`0x8C0120C8` 5:`0x8C01245A` 6:`0x8C01257C` 7:`0x8C0125DA` 8:`0x8C0126CA` 9:`0x8C012728` 10:`0x8C01285E` 11:`0x8C012974` 12:`0x8C012AAE` 13:`0x8C012BE8` 14:`0x8C012D02` 15:`0x8C012E3E` 16:`0x8C012EE4` 17:`0x8C012F78` 18:`0x8C01300C` 19:`0x8C0130FC` 20:`0x8C0131B0` 21:`0x8C013270` 22:`0x8C013386` 23:`0x8C0135C0` 24:`0x8C01371E` 25:`0x8C0138BA` 26:`0x8C013A54` 27:`0x8C013B9E` 28:`0x8C013CE8` 29:`0x8C013EB6` 30:`0x8C0142A6` 31:`0x8C0143CC` 32:`0x8C014454` 33:`0x8C014558` 34:`0x8C0146F4` 35:`0x8C0147E6` 36:`0x8C013458` 37:`0x8C0134AE` 38:`0x8C013516` 39:`0x8C014978` 40:`0x8C0149E0` 41:`0x8C014A2C` 42:`0x8C014CE4` 43:`0x8C014D9C` 44:`0x8C014E10` 45:`0x8C01508E` 46:`0x8C015352` 47:`0x8C015448` 48:`0x8C01554E` 49:`0x8C01568A` 50:`0x8C015772` 51:`0x8C015888` 52:`0x8C015996` 53:`0x8C0159FA` 54:`0x8C015A7E` 55:`0x8C014A96` 56:`0x8C014B76` 57:`0x8C015D80` 58:`0x8C015DC8` 59:`0x8C015E30` 60:`0x8C014CDE` 61:`0x8C015ED0` 62:`0x8C015EDE` 63:`0x8C01607A` 64:`0x8C016096` 65:`0x8C0160FC` 66:`0x8C016108` 67:`0x8C0160EA` 68:`0x8C0160F0` 69:`0x8C0160F6` 70:`0x8C016114` 71:`0x8C016132` 72:`0x8C016154` 73:`0x8C0161CA` 74:`0x8C0161FE` 75:`0x8C01622C` 76:`0x8C01626C` 77:`0x8C01629E` 78:`0x8C0162E8` 79:`0x8C01631A` 80:`0x8C00B214` 81:`0x8C00B258` 82:`0x8C00B29C` 83:`0x8C00B41A` 84:`0x8C00C476` 85:`0x8C00CCCE` 86:`0x8C00D24E` 87:`0x8C016362` 88:`0x8C015F8E` 89:`0x8C015FD0` 90:`0x8C014C2A` 
**Slot `0xFD800324`** (table `0x8C175D14`, stub `0x8C004010`)

`index:target`

0:`0x8C00B13C` 1:`0x8C00B19C` 2:`0x8C00B026` 3:`0x8C00B0E8` 4:`0x8C00ACCC` 5:`0x8C00B10A` 6:`0x8C00AD28` 
**Slot `0xFD800328`** (table `0x8C177FD8`, stub `0x8C004030`)

`index:target`

0:`0x8C006F04` 1:`0x8C006F58` 2:`0x8C006F62` 3:`0x8C006F6C` 4:`0x8C006F76` 5:`0x8C00725E` 6:`0x8C007264` 7:`0x8C00726A` 8:`0x8C0072EA` 9:`0x8C0072F0` 10:`0x8C0072F6` 11:`0x8C00730C` 12:`0x8C007312` 13:`0x8C00764A` 14:`0x8C0076DC` 15:`0x8C007706` 16:`0x8C00770A` 17:`0x8C00770E` 18:`0x8C007712` 19:`0x8C007716` 20:`0x8C01F3BC` 21:`0x8C01F3B4` 22:`0x8C01F3B8` 23:`0x8C01F296` 24:`0x8C006D28` 25:`0x8C006E1C` 26:`0x8C006EDC` 27:`0x8C0079E2` 28:`0x8C007A1C` 29:`0x8C007A60` 30:`0x8C007A7C` 31:`0x8C007ABC` 32:`0x8C007B14` 33:`0x8C007B6A` 34:`0x8C007B76` 35:`0x8C007C06` 36:`0x8C007C12` 37:`0x8C007C4E` 38:`0x8C007330` 39:`0x8C00734C` 40:`0x8C007336` 41:`0x8C007EA4` 42:`0x8C007EEE` 43:`0x8C007F08` 44:`0x8C020F78` 45:`0x8C020F7C` 46:`0x8C020F80` 47:`0x8C008770` 48:`0x8C008786` 49:`0x8C0087B6` 50:`0x8C00771A` 51:`0x8C00774A` 52:`0x8C006E10` 53:`0x8C01F30C` 54:`0x8C01F310` 55:`0x8C007F18` 56:`0x8C020AB6` 57:`0x8C020ABA` 58:`0x8C06D78A` 59:`0x8C06D78E` 60:`0x8C06D7EA` 61:`0x8C06D40A` 62:`0x8C06D438` 63:`0x8C06D53C` 64:`0x8C06D62E` 65:`0x8C06D672` 66:`0x8C06DC2A` 67:`0x8C06DC58` 68:`0x8C06DC5C` 69:`0x8C06DCFE` 70:`0x8C06DD76` 71:`0x8C06DE68` 72:`0x8C06DE6E` 73:`0x8C06DE74` 74:`0x8C06E224` 75:`0x8C06E228` 76:`0x8C06E22C` 77:`0x8C06E5D8` 78:`0x8C06E5DC` 79:`0x8C06E930` 80:`0x8C06E946` 81:`0x8C06E95C` 82:`0x8C021546` 83:`0x8C021590` 84:`0x8C021596` 85:`0x8C02159C` 86:`0x8C0215AC` 87:`0x8C0215B2` 88:`0x8C0211C4` 89:`0x8C0212A4` 90:`0x8C0212AC` 91:`0x8C06D896` 92:`0x8C06D99A` 93:`0x8C06D9D2` 94:`0x8C06DA54` 95:`0x8C06DCE2` 96:`0x8C006F80` 97:`0x8C006F8E` 98:`0x8C006F98` 99:`0x8C006FA2` 100:`0x8C06D9BA` 101:`0x8C06D9C0` 102:`0x8C06D9C6` 103:`0x8C06D9CC` 104:`0x8C006E2C` 105:`0x8C007270` 106:`0x8C007276` 107:`0x8C00727E` 108:`0x8C0072AA` 109:`0x8C0072B0` 110:`0x8C0072DC` 111:`0x8C0072E2` 112:`0x8C00879C` 113:`0x8C008742` 114:`0x8C008752` 115:`0x8C007304` 116:`0x8C021844` 
**Slot `0xFD80032C`** (table `0x8C1783C8`, stub `0x8C004040`)

`index:target`

0:`0x8C067CBC` 1:`0x8C067D1A` 2:`0x8C067D30` 3:`0x8C067E3A` 4:`0x8C067F18` 5:`0x8C067F8C` 6:`0x8C067CD4` 7:`0x8C067D36` 8:`0x8C068024` 9:`0x8C0680E6` 10:`0x8C068154` 11:`0x8C0681EC` 12:`0x8C068204` 
**Slot `0xFD800330`** (table `0x8C178418`, stub `0x8C004050`)

`index:target`

0:`0x8C02C38C` 1:`0x8C004198` 2:`0x8C02BFE2` 3:`0x8C02C040` 4:`0x8C048C72` 5:`0x8C02D7CE` 6:`0x8C02BF5C` 7:`0x8C02BF8A` 8:`0x8C02BFC2` 9:`0x8C02BF98` 10:`0x8C02C04C` 11:`0x8C02C10A` 12:`0x8C02C158` 13:`0x8C02C184` 14:`0x8C039946` 15:`0x8C039950` 16:`0x8C04823C` 17:`0x8C02C592` 18:`0x8C02C59E` 19:`0x8C039C20` 20:`0x8C02C5E0` 21:`0x8C048302` 22:`0x8C04A062` 23:`0x8C04A0A6` 24:`0x8C0A2FAA` 25:`0x8C0A3316` 26:`0x8C02D832` 27:`0x8C02D852` 28:`0x8C02D872` 29:`0x8C02D7F2` 30:`0x8C02D812` 31:`0x8C00416C` 32:`0x8C004170` 33:`0x8C004174` 34:`0x8C004178` 35:`0x8C00417C` 36:`0x8C02D8B2` 37:`0x8C02D892` 38:`0x8C02D8D4` 39:`0x8C02D8FC` 40:`0x8C09F014` 41:`0x8C09F254` 42:`0x8C09F300` 43:`0x8C09F310` 44:`0x8C09FCEC` 45:`0x8C09F710` 46:`0x8C09F9F0` 47:`0x8C09FCB2` 48:`0x8C09FCF2` 49:`0x8C09FD16` 50:`0x8C09FD30` 51:`0x8C09F0CA` 52:`0x8C09FD36` 53:`0x8C09FD4C` 54:`0x8C0A0730` 55:`0x8C0A07CA` 56:`0x8C0A06C6` 57:`0x8C0A06DA` 58:`0x8C02DBB6` 59:`0x8C03A42E` 60:`0x8C09FA74` 61:`0x8C02DC42` 62:`0x8C0A0162` 63:`0x8C0A01E8` 64:`0x8C09F852` 65:`0x8C048CB0` 66:`0x8C04A0EA` 67:`0x8C0A01AC` 68:`0x8C0A47A0` 69:`0x8C048332` 70:`0x8C048362` 71:`0x8C04822C` 72:`0x8C0A2028` 73:`0x8C02DBC2` 74:`0x8C02DDC4` 75:`0x8C02BEAE` 
**Slot `0xFD800334`** (table `0x8C1787B8`, stub `0x8C004060`)

`index:target`

0:`0x8C02F064` 1:`0x8C02F08C` 2:`0x8C02F37C` 3:`0x8C02F598` 4:`0x8C02F6F6` 5:`0x8C02F890` 6:`0x8C02F9C2` 7:`0x8C02FB04` 8:`0x8C02FC62` 9:`0x8C02FDE2` 10:`0x8C030084` 11:`0x8C0301A8` 12:`0x8C0302F4` 13:`0x8C030402` 14:`0x8C030554` 15:`0x8C03077A` 16:`0x8C0308CC` 17:`0x8C030AB0` 18:`0x8C030BD4` 19:`0x8C030C18` 20:`0x8C03149C` 21:`0x8C031588` 22:`0x8C0312BC` 23:`0x8C0313AC` 24:`0x8C03101C` 25:`0x8C0310E8` 26:`0x8C0311B4` 27:`0x8C030C58` 28:`0x8C030D7C` 29:`0x8C030E48` 30:`0x8C030F14` 31:`0x8C031638` 32:`0x8C03169C` 33:`0x8C02FF14` 34:`0x8C031944` 35:`0x8C0316A0` 36:`0x8C030682` 37:`0x8C031732` 38:`0x8C031854` 39:`0x8C02F468` 40:`0x8C02F1EC` 41:`0x8C02B9B4` 42:`0x8C06FD22` 43:`0x8C06FCAC` 44:`0x8C06FD16` 
**Slot `0xFD800338`** (table `0x8C1BDEA8`, stub `0x8C0040C0`)

Serial/SCIF-style transport/ring-buffer target list (not audio): functions
use `0xA4410000` register offsets `+0x00..+0x1C`, PFC `0xA405010A`/
`0xA4050180`, and 128-byte ring indices/counters at `0x8C60DA60..0x8C60DA70`.
No SPU, FSI or audio-DMA references were found in this target set.

`index:target`

0:`0x8C06BC5C` 1:`0x8C06BE2A` 2:`0x8C06BFCC` 3:`0x8C06C030` 4:`0x8C06C092` 5:`0x8C06C128` 6:`0x8C06C1D4` 7:`0x8C06C216` 8:`0x8C06C4F0` 9:`0x8C06C504` 10:`0x8C06C518` 11:`0x8C06C55A` 12:`0x8C06C638` 13:`0x8C06C694` 14:`0x8C06C77A` 15:`0x8C06C8C4` 16:`0x8C06C8D4` 17:`0x8C06C9A0` 18:`0x8C06CAA4` 19:`0x8C06CABC` 20:`0x8C06C35E` 21:`0x8C06CB44` 
**Slot `0xFD80033C`** (table `0x8C1CCBA0`, stub `0x8C0040F0`)

`index:target`

0:`0x8C09DF5E` 1:`0x8C09DF9E` 2:`0x8C09DFAA` 3:`0x8C09E38E` 4:`0x8C09DFB6` 5:`0x8C09DFBA` 
**Slot `0xFD800340`** (table `0x8C1CDF3C`, stub `0x8C004100`)

`index:target`

0:`0x8C0A8B58` 1:`0x8C0A8BFC` 2:`0x8C0A8C78` 3:`0x8C0A8CA6` 4:`0x8C0A8CD2` 5:`0x8C0A8D16` 6:`0x8C0A8D4E` 7:`0x8C0A8D86` 8:`0x8C0A8DC0` 9:`0x8C0A8DE4` 10:`0x8C0A8E7A` 11:`0x8C0A8E9E` 12:`0x8C0A8EC2` 13:`0x8C0A8EEE` 14:`0x8C0A8F12` 15:`0x8C0A8F3E` 16:`0x8C0A8F62` 17:`0x8C0A8F90` 18:`0x8C0A8FD2` 19:`0x8C0A8FF6` 20:`0x8C0A8DB2` 21:`0x8C04DAF2` 22:`0x8C04E632` 23:`0x8C04E95E` 24:`0x8C04E774` 25:`0x8C04E8D4` 26:`0x8C0A901A` 27:`0x8C04DAE8` 28:`0x8C04E92E` 29:`0x8C04DACA` 30:`0x8C0A8BC2` 31:`0x8C04DAFC` 
**Slot `0xFD800344`** (table `0x8C1BE1B0`, stub `0x8C0040E0`)

`index:target`

0:`0x8C0A9228` 1:`0x8C0A9308` 2:`0x8C0A9126` 3:`0x8C028402` 4:`0x8C02842A` 5:`0x8C028434` 6:`0x8C024C5E` 7:`0x8C070D74` 8:`0x8C07031A` 9:`0x8C0A9284` 10:`0x8C0A92A8` 11:`0x8C0A944A` 12:`0x8C01BC18` 13:`0x8C0A9482` 14:`0x8C0A949C` 15:`0x8C0A9608` 16:`0x8C0A9630` 17:`0x8C0A964E` 18:`0x8C070230` 19:`0x8C01C0AC` 20:`0x8C01C0EA` 21:`0x8C07034E` 22:`0x8C070354` 23:`0x8C0705DC` 24:`0x8C0705E0` 25:`0x8C01BB42` 26:`0x8C01BB6C` 27:`0x8C01BCAE` 28:`0xAC0011C6` 29:`0x8C082A5A` 30:`0x8C0A91BA` 31:`0x8C0A9378` 32:`0x8C070E76` 33:`0x8C071474` 34:`0x8C01F0C0` 35:`0x8C024A5C` 36:`0x8C0715BA` 37:`0x8C0A9408` 38:`0x8C02B0FE` 39:`0x8C02B104` 40:`0x8C02B130` 41:`0x8C01BFEA`

**Slot `0xFD800348`** (table `0x8C175BA0`, stub `0x8C004000`)

`index:target`

0:`0x8C0048C6` 1:`0x8C004A5C` 2:`0x8C004B20` 3:`0x8C004AC6` 4:`0x8C004ACA` 5:`0x8C004C2C` 6:`0x8C004D18` 7:`0x8C0067F2` 8:`0x8C0067F6` 9:`0x8C0067FA` 10:`0x8C0067FE` 11:`0x8C0068BC` 12:`0x8C004DC4` 13:`0x8C0068C0` 14:`0x8C004DBC` 15:`0x8C006914` 16:`0x8C004FAC` 17:`0x8C0069C8` 18:`0x8C0069DA` 19:`0x8C0069E0` 20:`0x8C00538C` 21:`0x8C004E4A` 22:`0x8C0054EA` 23:`0x8C0056C4` 24:`0x8C00585C` 25:`0x8C005980` 26:`0x8C005A0C` 27:`0x8C005248` 28:`0x8C005DFE` 29:`0x8C0064CA` 30:`0x8C006606` 31:`0x8C006772` 32:`0x8C0060D8` 33:`0x8C0061E0` 34:`0x8C006374` 35:`0x8C005FE2` 36:`0x8C005F76` 37:`0x8C005C84` 38:`0x8C0069EE` 
**Slot `0xFD800350`** (table `0x8C17EB8C`, stub `0x8C0040A0`)

`index:target`

0:`0x8C03BE16` 1:`0x8C03BE12` 2:`0x8C03C110` 3:`0x8C03C160` 4:`0x8C03C362` 5:`0x8C06D0B8` 
**Slot `0xFD800354`** (table `0x8C1BDFBC`, stub `0x8C0040D0`)

`index:target`

0:`0x8C0C1F4C` 
**Slot `0xFD800358`** (table `0x8C17EC8C`, stub `0x8C0040B0`)

`index:target`

0:`0x8C0098FE` 1:`0x8C009910` 2:`0x8C009928` 3:`0x8C009930` 4:`0x8C009938` 5:`0x8C00993C` 6:`0x8C009ACC` 7:`0x8C009954` 8:`0x8C00AC54` 9:`0x8C00AC58` 10:`0x8C00AC5E` 11:`0x8C00975C` 12:`0x8C0097DE` 13:`0x8C009B84` 14:`0x8C009C1C` 15:`0x8C009C3C` 16:`0x8C009C42` 17:`0x8C009C6C` 18:`0x8C009C98` 19:`0x8C009CB0` 20:`0x8C009E52` 21:`0x8C008B00` 22:`0x8C00AC66` 
**Slot `0xFD80035C`** (table `0x8C17E390`, stub `0x8C004080`)

`index:target`

0:`0x8C0449D0` 1:`0x8C044892` 2:`0x8C046A1A` 
**Slot `0xFD800360`** (table `0x8C17EB3C`, stub `0x8C004090`)

`index:target`

0:`0x8C034256` 1:`0x8C03427E` 2:`0x8C03429A` 3:`0x8C0342D4` 4:`0x8C034316` 5:`0x8C03437C` 6:`0x8C03441C` 7:`0x8C034466` 8:`0x8C0344C6` 9:`0x8C0344EC` 10:`0x8C0344F4` 11:`0x8C034520` 12:`0x8C03456C` 13:`0x8C034584` 14:`0x8C03458A` 15:`0x8C0345BE` 16:`0x8C0345EA` 17:`0x8C03460E` 18:`0x8C034614` 19:`0x8C03434A` 
**Slot `0xFD800364`** (table `0x8C178AE4`, stub `0x8C004070`)

`index:target`

0:`0x8C038CCE` 1:`0x8C038D02` 2:`0x8C038D32` 

</details>

### Unreferenced wrappers `[STATIC]`

Twelve wrappers have no literal/call reference from the main image:

| Wrapper | Slot/index | Target |
|---|---|---|
| `0x8C57E6F8` | `FD800348[37]` | `0x8C005C84` |
| `0x8C57EB54` | `FD800330[27]` | `0x8C02D852` |
| `0x8C57EB6C` | `FD800330[30]` | `0x8C02D812` |
| `0x8C57EB78` | `FD800330[29]` | `0x8C02D7F2` |
| `0x8C57EBE4` | `FD800360[3]` | `0x8C0342D4` |
| `0x8C57EC68` | `FD800350[0]` | `0x8C03BE16` |
| `0x8C57EC74` | `FD800350[1]` | `0x8C03BE12` |
| `0x8C57EE0C` | `FD800334[19]` | `0x8C030C18` |
| `0x8C57EE3C` | `FD800344[13]` | `0x8C0A9482` |
| `0x8C57EE48` | `FD800344[14]` | `0x8C0A949C` |
| `0x8C57EEF0` | `FD800344[8]` | `0x8C07031A` |
| `0x8C57EF38` | `FD800344[17]` | `0x8C0A964E` |

These wrappers have no direct caller in static call-site analysis; indirect
or computed callers are not covered.

## 5. Priority interface cross-reference `[STATIC]`

### LCDC / screen refresh

- Public syscall `0x01` table entry is `0x8C530EB4`.
- It validates state, constructs the rectangle in stack data, and calls
  wrapper `0x8C57E860` with `r0 = 0x14`.
- Wrapper resolution:
  `0x8C57E860 -> slot 0xFD800328[20] -> stub 0x8C004030 -> table 0x8C177FD8[20] -> 0x8C01F3BC`.
- `0x8C01F3BC` clips the rectangle to the panel (`0x140` = 320 rows,
  `0x210` = 528-pixel stride/width), calls LCDC helper `0x8C01F746`,
  programs the rectangle window, and pushes RGB565 words from the
  framebuffer base. The LCDC driver itself is at `0x8C178FC8`, and the
  framebuffer is `0xACA00000`.
- Related resolved display wrappers: `0x8C57E7D0` =
  `FD800328[52] -> 0x8C006E10` (returns 320 and width), `0x8C57E854` =
  `[23] -> 0x8C01F296`, `0x8C57E7C4` = `[24] -> 0x8C006D28`,
  `0x8C57E7E8` = `[25] -> 0x8C006E1C`, `0x8C57E7A0` = `[26] -> 0x8C006EDC`.
- The syscall `0x01` refresh implementation is therefore in-image; dynamic
  LCDC state and exact timing/error behavior are not established by the
  image alone.

### GPU / R-GPVG / OpenVG

- No entry in any of the 17 gateway tables resolves into the GPU/OpenVG
  middleware ranges (for example `0x8C26A000..0x8C2BAFFF`), and no public
  syscall table target lies there `[STATIC]`.
- The R-GPVG/OpenVG library entry-name table (`0x8C29A56C` and mirror
  `0x8C6B42E8`) and GPVG FIFO/register code remain internal graphics
  library APIs; no `FD800xxx` wrapper or syscall gateway to them was found.
  This confirms the add-in-visible GPU path remains framebuffer + OS
  refresh/UI syscalls only, not a public GPU command API.
- Hardware-observed `[HW]`: with `MSTPCR2` bit31 cleared, the internal
  R-GPVG library path created two 32x32 RGB565 surfaces and performed a
  pixel-exact opaque unscaled blit (destination matched source CRC-32
  `0x8AD44D6F`, source unchanged, fresh S3 completion), then restored
  allocator/object state and the original clock state. See
  `11-rgpvg-protocol.md`.

### PCM / audio / TTS

- Two main gateway tables expose audio/TTS-related entry points:
  - `FD800324` (stub `0x8C004010`, table `0x8C175D14`, 7 entries):
    system sound/beep/volume control; wrappers at indices 5 and 6 are
    `0x8C57E788`/`0x8C57E794`, and the static call-site analysis links 4 syscall
    entries to them (`0x10A`, `0x10B`, `0x4D`, `0x21D`).
  - `FD800348` (stub `0x8C004000`, table `0x8C175BA0`, 39 entries):
    audio/media playback and TTS/voice engine; entries 0,1,2,24,25,26,28,
    35,36,37 are engine related. Entry 24 (`0x8C00585C`) is the mode-2
    non-blocking start; entries 25/26 (`0x8C005980`, `0x8C005A0C`) are
    status/poll/cancel helpers; the UI loop
    `0x8C04A694 -> 0x8C005C62 -> 0x8C01A8E4` performs periodic refill.
    26 of its 30 wrappers appear on syscall paths in the static call-site
    analysis.
  - `FD800320` (TTS/text-processing table, 91 entries) has 5 wrappers but
    none reached from the 586 syscall entries by the literal direct-call
    graph; it remains an internal/indirect service surface.
- Conditional indirect audio path: drive-access transaction helpers
  `0x8C067D3A`/`0x8C067D36` update nested access counters at
  `0x8C61E084`/`0x8C61E085` and flags at `0x8C61E07C`. Ordinary file calls
  do not stop PCM playback. When transition flags are armed and both counters
  drain to zero, `0x8C048FBE` can invoke system-sound cleanup `0x8C00B0E8`,
  gateway target `0x8C004A5C` (`FD800348[1]`, reaching `0x8C0698D4`), and
  the `0x8C04C1D4` power/standby path. Long file operations can also starve
  streaming refills. This is not a public PCM streaming API; the factory PCM
  Play test uses the internal `0x8C004000` gateway directly (see
  `05-audio.md`).
- No public syscall or documented add-in ABI for raw PCM double-buffering
  was established by this cross-reference; the existing audio-path and
  state-machine documentation remains applicable.

### General RAM allocation

- No gateway table entry or syscall target is a general-purpose heap
  allocator. The image's only identified fixed pool is the 8-entry kernel
  heap described in `03-memory-mmu.md` (initializer `0x8C2A2D9E`,
  descriptor `0x8C6B2684`, pool `0x8C6AE7C0..0x8C6AF7BB`); it is internal
  startup state, not exposed by the 17 gateway tables.
- The RSRAM blob uses fixed buffers/stacks (`FD803E00`, `FD803F00`,
  `FD800100`, `FD803A0C/A10`, `E5200000`/`E5200800`) and does not allocate
  from a heap. `FD801576` is only a P2-address conversion helper.

### USB

- Slot `0xFD800340` (stub `0x8C004100`, table `0x8C1CDF3C`, 32 entries) is
  the USB host/transfer service gateway.
- Direct evidence: targets around `0x8C0A85FE`, `0x8C0A80AE`, `0x8C0A888E`
  and related table entries reference strings `HostOpen`, `waiting_connect`,
  `RXBLK`, `CLOSEF`, USB host/device test messages, and the `A4D80000` USB
  register block. `0x8C070FA6` / `0x8C070F72` / USB state helpers are also
  called from this service family.
- Nineteen wrappers use this slot. The static call-site analysis reaches one wrapper
  (`0x8C57F0E8`, index 24 -> `0x8C04E774`) from 9 syscall entries
  (`0x4D,0x178,0x185,0x1A9,0x1DC,0x1F7,0x21D,0x230,0x231`); the remaining
  USB wrappers have no syscall path in the direct-call graph but are used
  by internal/factory/communication paths. (`0x8C0705E0` is instead
  `FD800344[24]`, not a `FD800340` target.)
- Slot `0xFD800344` also contains board/USB power/status-style info
  functions, but the dedicated host/transfer gateway is `FD800340`.

### Read-only eMMC

- There is no public raw-block syscall or gateway entry; raw storage remains
  internal. The RSRAM blob contains a complete **parallel MMCIF/eMMC
  implementation** (separate from main-image `0x8C02xxxx`), sharing the
  cached state slots listed in section 1:
  - initialization/card selection: `FD801164`, `FD8012B0`, `FD80130C`,
    `FD80143C`, `FD801A10`, `FD801B5A`;
  - read-only helpers: `FD8015B8`/`FD801A46` (multi-block DMA reads with
    retries), `FD80173A` (512-byte EXT_CSD via CMD8), `FD8017FE` (CID read),
    `FD801484` (cached partition sector count/attribute);
  - mutating/configuration helpers: `FD801898` / `FD801A9E` (CMD6 partition
    switch and verification; writes card configuration), `FD801B28`
    (CMD6/switch helper). These are not strictly read-only operations.
- The service wrappers do not redirect any of the 17 gateway tables into
  `0xFD801xxx`; the RSRAM MMCIF code is reached only through the RSRAM
  entry pointer `0xFD803A04` and blob-internal calls. Public file/disk
  syscalls continue through `FD800334` and the main-image file API, not
  through this duplicate driver. Read-only access still requires the
  main-image internal routines discussed in `04-storage.md` and is not
  exposed to an unprivileged add-in without firmware execution.

## 6. Other relocated executable blobs `[STATIC]`

- A full-image reference search for runtime areas outside the 16 MiB image
  found only the known RSRAM area (`0xFD800xxx`), ILRAM
  (`0xE5200000` scratch / `0xE5200840` PMB table), and ordinary P1/P2
  state/data buffers. No second `memcpy` destination containing executable
  code was identified.
- Inline copy destinations outside the image include `0x8D300000`,
  `0x8D31C800`, `0x8D324E80`, `0x8D326E80`, `0x8D250Cxx`,
  `0x8D292xxx`, `0x8DE20000`, and framebuffer `0xACA00000`. These copy
  sites write data buffers/caches/UI or USB transfer buffers and are not
  called as code. Examples:
  - `0x8C01DEEE` copies data to `0x8D300000` and calls MMC/file helpers;
  - `0x8C022E80`/`0x8C0332AC` use `0x8D31C800` for page/cache data;
  - `0x8C0A80AE` copies USB receive data to `0x8D324E80`;
  - `0x8C112E4A`/`0x8C15FD86` move data inside `0x8D25xxxx`/`0x8D292xxx`.
- The only executed code relocation path established is
  `0x8C322AD8 -> 0xFD800400`; add-in TEXT/DATA paging at
  `0x70000000`/`0x74000000` is TLB-mapped from external backing and is not
  a copied code blob in this 16 MiB RAM image.
- The blob's out-of-image low-power jump to `0xA4800000`/`0xA0000000` is
  recorded as an unresolved hardware exit target, not evidence of another
  relocated code blob.

## 7. PMB initialization and access notes `[STATIC][DOC]`

- No other PMB array access is present in the image: `0x8C2ADB10` is the
  only routine that writes PMB arrays, and its `F6100000` address is
  computed as `F7100000 + 0xFF000000`. No alternative PMB initializer or
  caller is present.
- `0x8C2ADB10` reads ten `(address,data)` pairs from ILRAM
  `0xE5200840..0xE520088F` and writes entries 0..9. It does not touch
  entries 10..15. The ILRAM source is overwritten by the RSRAM MMCIF
  EXT_CSD read at `0xE5200804..0xE5200A03`, and observed post-boot ILRAM
  contents decode as high-entropy scratch/invalid entries, so this is not a
  recovered PMB table.
- Public SH7734 manual section 2.7.9 (`[DOC]`) documents 32-bit boot
  initial PMB entries after power-on/manual reset:
  - entry 0: VPN `0x80` (P1 `0x80000000`), PPN `0x00`, V=1, SZ=`11`
    (512 MiB), C=1, UB=0, WT=1;
  - entry 1: VPN `0xA0` (P2 `0xA0000000`), PPN `0x00`, V=1, SZ=`11`,
    C=0, UB=0, WT=0;
  - entries 2..15: V=0.
  This is documentation of reset defaults, not a measurement of the
  running DY800 device. It is consistent with P1 `0x8C000000` and P2
  framebuffer `0xACA00000` both resolving to the corresponding physical
  anchors only if no later boot code changed the entries.
- The SH-4A manual requires PMB memory-mapped accesses to execute from
  privileged P1/P2 code on a page whose PMB `C` bit is 0. The image does
  not establish any page with `PMB.C=0`; the P2 alias (`0xACxxxxxx` for
  the image at `0x8Cxxxxxx`) is not measured. The live PMB address/data-array
  contents and `PMB.C` state are therefore not recorded here.

## 8. Documentation limits

- Values are `[STATIC]` unless marked `[HW]`.
- Gateway tables `0xFD800320`, `0xFD800330`, `0xFD800338`, `0xFD800354`
  and `0xFD80035C` have resolved target addresses but no public named ABI
  in the image.
- Several wrapper functions have no direct caller identified; indirect or
  computed callers are not covered by static call-site analysis.
- The blob's mode-to-power-state mapping and the board-state bits passed
  in `FD8039A7` are not documented in the image.
- PMB array contents, `PMB.C` state, and the boot-stage PMB initialization
  are not measured; the PMB source table cannot be recovered from current
  ILRAM contents.
