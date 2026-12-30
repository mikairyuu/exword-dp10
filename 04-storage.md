# Storage architecture: file API, MMCIF/eMMC and SDHI

> Scope: XD-G4800 / DATAPLUS 10 / DY800, BIOS 01.00 (2016-12-09),
> OS 01.00 (2016-12-16). Addresses and offsets are specific to this firmware
> version.

## File API layer `[HW][STATIC]`

Public file syscalls:

| Syscall | Address | Purpose |
|---:|---|---|
| `0x34` | `0x8C4AA120` | create |
| `0x37` | `0x8C4AA1B8` | open |
| `0x38` | `0x8C4AA346` | close |
| `0x3A` | `0x8C4AA4F8` | get file size |
| `0x3C` | `0x8C4AA5F0` | read |
| `0x3D` | `0x8C4AA70A` | write |

- Path syntax uses native form: `\\drv0\name`. In USB Library mode `drv0`
  maps to `\_INTERNAL_00\`.
- `sys_create` fails if the target exists; `mode=1` creates a file, `mode=5`
  a directory.
- `sys_open` takes `accmode=1` for read and `accmode=2` for write.
- The OS recognises `.bin` files in the `drv0` root as update packages.
- **File syscall timing `[HW]`**: on XD-G4800 a temporary 256 KiB file on
  `drv0` was written with 4 KiB appends (`0x1563` timer ticks, ~0.17 s) and
  then read with `sys_seek`/`sys_read`:
  - sequential 4 KiB reads (64): total `0x1B01` ticks, average `0x6C`
    (~3.3 ms per 4 KiB);
  - random 4 KiB reads (32 seek+read pairs): total `0x8A3`, average `0x45`
    (~2.1 ms), min `0x3E`, max `0x47`;
  - random 512-byte reads (32 pairs): total `0x213`, average `0x10`
    (~0.49 ms), min `0x10`, max `0x16`.
  All payload byte checks passed and the temporary file was deleted. The
  timer input is 32768 Hz nominal (~30.5 us/tick).

### Object table and backend indirection `[STATIC]`

- File objects are stored in a static table
  `0x8C81EEA0..0x8C8218A0`: 128 entries of 84 bytes (`0x2A00`).
- File descriptors are 1-based indices; `0x8C4AA88A` resolves fd to object
  entry.
- `0x8C4AA8CE` locates/reuses a free object entry; `0x8C4AA95A` continues the
  open path.
- `0x8C4AA53C` literal block resolves `0x8C58031C`; `0x8C4AA54C` calls it as
  `(object, 0, 84)` to clear an object.
- `0x8C58031C` is an optimized `memset`.
- Backend wrappers in `0x8C57E5xx..0x8C57Fxxx` (for example `0x8C57EDB8`,
  `0x8C57ECE0`, `0x8C57EDD0`) load the `0xFD800334` service slot, which points
  to the in-image P1 gateway stub `0x8C004060`; that stub indexes the
  in-image table `0x8C1787B8` and resolves to backend functions such as
  `0x8C02FB04`, `0x8C02FC62`, `0x8C02FDE2`, `0x8C030084`, `0x8C0302F4`,
  `0x8C030402`, `0x8C030554`, `0x8C03077A` and `0x8C030C58`. The concrete
  filesystem/volume backend is therefore visible behind the VFS layer
  (`10-rsram-services.md` has the complete slot/table/wrapper mapping).
- Other observed slots used by platform/MMCIF code: `0xFD803B00`,
  `0xFD803B04` (512-byte EXT_CSD cache), `0xFD803B93..0xFD803B95`,
  `0xFD803D04` (16-byte CSD), `0xFD803D14` (16-byte CID),
  `0xFD803D24` (SEC_COUNT), `0xFD803D28`, `0xFD803D2C`, `0xFD803D30`.
  These slots are outside the 16 MiB image (runtime contents are not
  present), but their writers and readers in both the main image and the
  recovered RSRAM duplicate MMCIF driver are identified below and in
  `10-rsram-services.md`.

## MMCIF / internal eMMC `[STATIC][DOC]`

### Controller registers `[STATIC][DOC]`

Base `0xA4CA0000` (SH7724 MMCIF layout), 512-byte block size.

| Offset | Register |
|---:|---|
| `+0x00` | `CE_CMD_SET` |
| `+0x08` | `CE_ARG` |
| `+0x0C` | `CE_ARG_CMD12` |
| `+0x10` | `CE_CMD_CTRL` |
| `+0x14` | `CE_BLOCK_SET` |
| `+0x18` | `CE_CLK_CTRL` |
| `+0x1C` | `CE_BUF_ACC` |
| `+0x20..0x30` | response registers |
| `+0x34` | `CE_DATA` |
| `+0x40` | `CE_INT` |
| `+0x44` | `CE_INT_MASK` |
| `+0x48` / `+0x4C` | `HOST_STS1` / `HOST_STS2` |
| `+0x7C` | `CE_VERSION` |

Command constants in firmware:

- `0x08480002`: CMD8
- `0x01AF0100`, `0x019B0100`: CMD1 variants
- `0x03B30000`: CMD3
- `0x11480002`: CMD17 `READ_SINGLE_BLOCK`
- `0x124A0002`: CMD18 `READ_MULTIPLE_BLOCK`
- `0x194E0002`: CMD25 `WRITE_MULTIPLE_BLOCK`

### DMA `[STATIC][DOC]`

- SH-DMAC0 channel 0: registers at `0xFE008020..0xFE00802C`;
  `DMAOR = 0xFE008060`; `DMARS0 = 0xFE009000`.
- `DMARS` source IDs:
  - `0xCE`: MMCIF receiver (card → memory, receive/read)
  - `0xCD`: MMCIF transmitter (memory → card, transmit/write)
- Helper functions program `0xCE` in `0x8C02967A`, `0x8C029D98`, `0x8C029F3A`
  and `0xCD` in `0x8C028F3E`.
- Additional DMA glue resides in `0x8C06EDxx..0x8C06FCxx`.

### Interrupts `[STATIC][DOC]`

- MMCIF interrupt sources: `MMCI2` INTEVT `0x5A0`, `MMCI3` INTEVT `0x5C0`.
- Priority is set in IPRD (`0xA408000C`) bits 11:8 to value 13 (`0x0D00`).
- Helpers `0x8C02852A` and `0x8C0285B4` write `0x38` to `0xA40800B0` and set
  IPRD. On the public SH7724 register map `0xA40800B0` is IMR12, whose
  documented bits do not list MMCIF; `0xA40800F0` (IMCR12) is not referenced by
  these helpers. The DY800 register assignment for this bit pattern is not
  documented in the public SH7724 table.
- Transfer loops also poll controller status.

### Driver structure `[STATIC]`

- Initialization: `0x8C02AD2A` (called from board init `0x8C04C41A`) →
  `0x8C0284E0`, `0x8C0287DA`, `0x8C02863E`, `0x8C028AAE`, `0x8C028896`.
- Low-level command/response helpers: `0x8C0286BC`, `0x8C0287CA`,
  `0x8C0287EA`, `0x8C028896`, `0x8C028AAE`.
- Block helpers: `0x8C028DB8`, `0x8C028F3E`, `0x8C029134`, `0x8C029274`,
  `0x8C02967A`, `0x8C029D98`, `0x8C029F3A`, `0x8C02A118`, `0x8C02A242`.
- High-level retry/API helpers: `0x8C02A3D8`, `0x8C02A55A`, `0x8C02A848`,
  `0x8C02A934`, `0x8C02AAAA`, `0x8C02AB46`, `0x8C02AC60`.
- Block wrappers: `0x8C06F7EA` (via `0x8C02A848`), `0x8C06F95C` (via
  `0x8C02967A`); setup/init `0x8C06FB90`, `0x8C06FBD2` (`0x8C06FBD2` calls
  `0x8C06FA82`).
- Internal MMCIF init and runtime state use the slots listed above. The
  main-image driver is in this image; the startup-relocated RSRAM blob also
  contains a parallel MMCIF/eMMC implementation (`0xFD801064..0xFD801B5A`)
  that shares the same cached EXT_CSD/geometry slots. Raw-block access and
  partition selection remain internal, with no public syscall.

### Cached card identity and geometry `[STATIC][HW]`

The RSRAM duplicate driver populates these cached fields during card
initialization:

| Address | Size | Contents |
|---|---:|---|
| `0xFD803B00` | 4 | card initialized flag |
| `0xFD803B04` | 512 | cached EXT_CSD (from `SEND_EXT_CSD`, CMD8) |
| `0xFD803D14` | 16 | CID response captured after CMD2 |
| `0xFD803D04` | 16 | CSD response captured after CMD9 |
| `0xFD803D24` | 4 | `SEC_COUNT` extracted from EXT_CSD `+0xD4..+0xD7` |
| `0xFD803D28` | 4 | geometry constant `0x2000` |
| `0xFD803D2C` | 4 | `ceil(SEC_COUNT / 0x2000)` |
| `0xFD803D30` | 4 | selected/initialized state flag (`FD8012B0`/`FD80143C`) |

Hardware readback `[HW]` of `0xFD803B00..0xFD803D33` (564 bytes,
aligned 32-bit P4 reads, no MMCIF commands) returned:

- card flag `1`, `FD803D30=1`; cached `SEC_COUNT` and EXT_CSD `SEC_COUNT`
  both `0x00E90000` (15,269,888 sectors, 7,456 MiB), with
  `FD803D28=0x2000` and `FD803D2C=0x748`; the `drv0` filesystem ends at LBA
  `0x00E79FFF`, leaving the final `0x00E7A000..0x00E8FFFF` range (0x16000
  sectors, 44 MiB) beyond the factory raw read/write ranges.
- CID: Samsung MID `0x15`, product name `8GME4R`, revision `0x01`;
  CSD structure `3`, CSD spec `4`; EXT_CSD rev `0x08`, structure `0x02`.
- `PARTITION_CONFIG=0x00` (current access `USER`, boot-enable `NONE`,
  boot-ACK `0`); `PARTITIONING_SUPPORT=0x07`,
  `PARTITION_SETTING_COMPLETED=0`, `PARTITIONS_ATTRIBUTE=0x00`; GP0–GP3
  multipliers and sizes all zero; `BOOT_SIZE_MULT=0x20` (4096 KiB per boot
  partition).
- `USER_WP=0x00`, `BOOT_WP=0x00`, `BOOT_WP_STATUS=0x00`; CSD temporary and
  permanent write-protect bits `0`, `WP_GRP_ENABLE=1`.

This readback is cached metadata only: no MMCIF commands were issued and no
raw sectors were read. `PARTITION_CONFIG` records current access/boot-enable
settings and does not by itself establish which boot source the device used.

The exact units of the `0xFD803D28`/`0xFD803D2C` geometry pair are not
documented; the values above are what the driver stores.

EXT_CSD offsets referenced by the firmware:

| EXT_CSD offset | Field | Use |
|---:|---|---|
| `+0x8F..+0x9A` | `GP_SIZE_MULT[0..3]` | four 3-byte fields, one per GP partition |
| `+0x9B` | `PARTITION_SETTING_COMPLETED` | bit 0 gates GP partition sizing and selection |
| `+0x9C` | `PARTITIONS_ATTRIBUTE` | enhanced-attribute gate/bitmask |
| `+0xA0` | `PARTITIONING_SUPPORT` | checked before repartitioning |
| `+0xAF` | `ERASE_GROUP_DEF` | set by partition-selection/preparation paths |
| `+0xB3` | `PARTITION_CONFIG` | access bits `& 7` select boot/RPMB/GP/user |
| `+0xC7` | `PARTITION_SWITCH_TIME` | used after CMD6 switch |
| `+0xD4..+0xD7` | `SEC_COUNT` | 32-bit little-endian user-area sector count |
| `+0xDD` | `HC_WP_GRP_SIZE` | GP size multiplier term |
| `+0xE0` | `HC_ERASE_GRP_SIZE` | GP size multiplier term |
| `+0xE2` | `BOOT_SIZE_MULT` | boot0/boot1 size in 128 KiB units |

### Partition geometry and factory display `[STATIC]`

`0x8C028C9C(index, *size_sectors, *enhanced_attr)` reads cached geometry for
partitions `0..3` and requires the initialized flag, non-null output pointers
and a cached EXT_CSD:

- If `EXT_CSD[0x9B]` bit 0 (`PARTITION_SETTING_COMPLETED`) is clear:
  partition 0 returns the 32-bit `SEC_COUNT` at `EXT_CSD[0xD4..0xD7]`;
  partitions 1..3 return `0`; enhanced attribute is `0`.
- If bit 0 is set: each partition size is
  `GP_SIZE_MULT[i] * EXT_CSD[0xE0] * EXT_CSD[0xDD] * 0x400` sectors
  (three-byte 24-bit GP_SIZE_MULT, `0x400` sectors = 512 KiB units).
  The enhanced attribute is reported when `EXT_CSD[0x9C]` bit 0 is set and
  the bit at `1 << (index + 1)` is also set in `EXT_CSD[0x9C]`.
- The factory partition display `0x8C08F82C` prints `PARTITION 0..3 SIZE`
  and `NORMAL`/`ENHANCED` using this helper (`eMMC Information` screen
  `0x8C08FA7A` calls it). `eMMC Dump CID` (`0x8C08FE74`) reads the CID
  through `0x8C02A1EE` and prints 16 bytes in two groups of eight.
- Partition selection writes EXT_CSD fields through CMD6: `0x8C02A55A`
  writes the 3-byte `GP_SIZE_MULT` fields at `0x8F+3*i`, sets/clears
  `ERASE_GROUP_DEF`, and sets `PARTITION_SETTING_COMPLETED`;
  `0x8C02AC58` calls `0x8C02A55A(0, -1, 1)`. These are persistent
  repartitioning operations, not read-only operations.

### Raw-block helper behavior `[STATIC]`

| Function | Access | Observed behavior |
|---|---|---|
| `0x8C02AAAA(lba, count, buf)` | Read | Retries up to three attempts. `count == 1` uses `0x8C02A242` (CMD17 single-block PIO). `count > 1` calls `0x8C02A80E(buf)` to choose PIO `0x8C029BD8` for P1/cacheable buffers or DMA `0x8C029D98` for P2/uncached-address buffers. |
| `0x8C029BD8(lba, count, buf)` | Read (PIO multi-block) | Programs CMD16 block length `0x200`, CMD23 block count, and CMD18 read; PIO data is read through MMCIF `CE_DATA`. |
| `0x8C029D98(lba, count, buf)` | Read (DMA multi-block) | Converts buffer via `0x8C028F24` (`0xA0000000 \| (addr & 0x1FFFFFFF)` when below `0xD0000000`), programs DMAC channel 0 (`0xFE008020..0xFE00802C`, `DMAOR=0xFE008060`, `DMARS0=0xFE009000` source ID `0xCE`), MMCIF `CE_DATA=0xA4CA0034`, CMD16/CMD23/CMD18. |
| `0x8C02AB46(...)` | Read | DMA read variant used for boot-image chunks (`0x80` sectors); used by `0x8C0807A0` into `0xD1000000`. |
| `0x8C02A55A(...)` | Config write | CMD6 EXT_CSD/partition configuration writes; persistent repartitioning, not read-only. |
| `0x8C02A848(lba, count, buf)` | Write | Normal write helper, up to two attempts; selects PIO `0x8C028F3E` or DMA `0x8C029F3A` via `0x8C02A80E`. |
| `0x8C02A934(lba, count, buf)` | Write (reliable) | Reliable-write helper, up to three attempts; selects PIO/DMA write with reliable flag. |
| `0x8C029F3A(...)` | Write (DMA multi-block) | DMAC write path (DMARS programming observed with `0xCE` in this routine); not read-only. |
| `0x8C02AC60(part)` / `0x8C02A3D8(part)` | Partition selection | CMD6 `PARTITION_CONFIG` access-bit write plus status/EXT_CSD verification; selects boot/RPMB/GP/user. This is a card configuration write even though it does not write user data. |

The read paths above do not issue CMD6 or write commands; they only select
the card/blocks and read from the currently selected partition. They assume
the card and selected partition are already initialized. `0x8C02A3D8` maps
`-3`/`-2`/`-1` to boot0/boot1/RPMB access values `1/2/3`; `0..3` select
GP0..GP3 (`4..7`) when `PARTITION_SETTING_COMPLETED` is set, or `0` selects
the user area (`0`) when it is clear. `0x8C02ACFA` reads
`EXT_CSD[0xB3] & 7` and returns `0` for user, `access << 16` for boot/RPMB
values `1..3`, and `access - 4` for GP values `4..7`.

### Raw-block access limitation `[STATIC]`

- No raw-block MMCIF entry is present among the 586 syscall-table targets,
  and no public raw-block API is defined in the image.
- This does **not** prove that no raw-block service exists elsewhere: it
  could be reachable through other wrappers or privileged code executing in
  the firmware. The recovered RSRAM blob contains its own MMCIF/eMMC
  implementation, but none of the 17 resolved P1 gateway tables targets
  `0xFD801xxx`, so that duplicate driver is not exposed through the
  gateway/wrapper layer either (`10-rsram-services.md`).
- The 16 MiB image is a RAM image. It does not contain eMMC boot partitions,
  the partition table, CID/EXT_CSD, or user-area data, and no full-flash
  restore implementation is present in the image.

### Factory test-menu eMMC and backup paths `[STATIC]`

The firmware test-menu code contains eMMC card and backup/restore screens:

- eMMC screens and operations (strings at `0x8C1C89D0..0x8C1C91xx`):
  - `eMMC CHECK`, `eMMC WRITE`, `eMMC Reliable WRITE`, `eMMC READ`,
    write/read loop tests;
  - `eMMC Information`, `eMMC Dump CID`;
  - `eMMC Create Partition` with partition size/attribute output;
  - implementation entry points include `0x8C08EB5C` (eMMC check menu) and
    `0x8C08F82C` (partition information helper).
- Backup/restore screens (strings at `0x8C1C36C4..0x8C1C3Axx`):
  - `BACKUP` routine `0x8C07F812` writes `\crd0\BACKUP.bin`;
  - `RESTORE` routine `0x8C07FCB8` reads `\crd0\BACKUP.bin`, formats the
    user area and writes the image back;
  - `ROM DATA OUT` (`0x8C07F304`) / `ROM DATA IN` (`0x8C07F548`) read/write
    `\crd0\DATAOUT.bin` for the raw `DB_AREA` or `FILESYSTEM_AREA`;
  - related screens include `USERAREA COPY`, `TJFS PHYSICAL FORMAT` and
    `DELETE PASSWORD`.
- OS update screens exist (`OS UPDATE`, `SDCARD DATA UPDATE`,
  `USB OS UPDATE` at `0x8C1C402C..0x8C1C4160`), consistent with the OS
  recognizing `.bin` files in `drv0` as update packages.

These are factory/service test-menu handlers, not the public add-in syscall
interface. They call internal file, MMCIF and block helpers and may require
test-menu keys/state.

### Exact factory BACKUP/RESTORE format `[STATIC]`

The PVOS layout header is at `0x8C60DCC8` (pointer at `0x8C60DA98`).  Fields
used by the storage layer:

| PVOS offset | Snapshot / meaning |
|---:|---|
| `+0x10` | `0x00DEE000`: base LBA of `drv0` / `FILESYSTEM_AREA` |
| `+0x4C` | `"D800"` (`0x44383030`): machine/backup tag |
| `+0x68` | `0x0008C000` (573440): sector count of `drv0` |

`0x8C03405C()` returns `PVOS+0x10`. `0x8C034064(start, count, buf)` (write)
and `0x8C0340CC(start, count, buf)` (read) require `*0x8C034160 & 1` and
`start >= 0`, then require `(uint32_t)(start + count) <= PVOS+0x68`, take a
guard via `0x8C034164(0, ...)`, add `PVOS+0x10` to `start`, and call the raw
write `0x8C02A934` or raw read `0x8C02AAAA`. `0x8C034134()` returns `-1` if
`*0x8C034160 & 1` is clear, `0` if the initialization/state word
`*0x8C034174` is zero, and only otherwise returns `PVOS+0x68`.

#### `BACKUP` (`0x8C07F812(buf=0x8C780000)`)

1. Mounts `drv0` (`0x8C030E48`), checks `drv0` (`0x8C03101C`) and locks it
   (`0x8C03149C`), accepts the lock/mount "already" status codes (`-0x18`,
   `-9`).
2. Queries device geometry with `0x8C02F08C("drv0", info)`.  The returned
   structure has sector count at `+0x2c` (0x8C000 on this image) and
   bytes per sector at `+0x30` (0x200).
3. Creates/opens `\crd0\BACKUP.bin` and writes a **512-byte header**:
   - bytes `0..3`: the four bytes at `PVOS+0x4C` (`"D800"` in this image);
   - bytes `4..511`: zero.
   The full 512-byte header is written with `0x8C02FDE2`; the buffer itself is
   zeroed to 0x800 bytes first, but only 0x200 bytes are written. The file
   has no checksum or signature beyond this 4-byte tag and exact-size check.
4. Reads `drv0` raw with `0x8C0313AC("drv0", sector, buf, count)` in chunks
   (`count` up to 64 sectors / 32 KiB) over the full `PVOS+0x68` sector count,
   writing `count * 512` bytes to `BACKUP.bin` via `0x8C02FDE2`.
5. The resulting `BACKUP.bin` size is exactly
   `512 + 0x8C000 * 512 = 293,601,792` bytes (512-byte header + 280 MiB raw
   `drv0` image).
6. Unmounts/flushes `drv0` and `crd0` (`0x8C030F14`) on completion/error.

#### `RESTORE` (`0x8C07FCB8(buf=0x8C780000)`)

`RESTORE` is **destructive before it validates the backup file**:

1. Calls `0x8C030E48("drv0")` (mount, accepts `0`/`-0x18`), then
   `0x8C03149C("drv0")` (filesystem lock, accepts `0`/`-9`), then
   `0x8C03101C("drv0")` (volume check, 0 = OK).
2. Immediately formats/recreates the `drv0` filesystem:
   - if `0x8C03101C("drv0")` returned 0, calls `0x8C030D7C("drv0")` (generic
     format dispatcher for the current backend);
   - otherwise calls `0x8C04EFA8()`, a fallback that attempts up to three
     times: unmount `drv0` (`0x8C030F14`), clear volume state (`0xFD8039FC`,
     `0x8C60DCC4`, `0x8C027C64`), call `0x8C030C58("drv0", 1, -1)` (backend
     filesystem creation/format operation), then mount (`0x8C030E48`) and
     check (`0x8C03101C`).
   Both paths erase the filesystem area; neither touches boot/GP partitions
   directly.
3. Re-queries geometry with `0x8C02F08C("drv0", info)` and then opens
   `\crd0\BACKUP.bin` read-only with `0x8C02FB04(path, 1)`.
4. Validates the backup:
   - file size must be at least `0x200`;
   - `size - 0x200` must equal `info.sector_count * info.bytes_per_sector`;
   - the first four bytes must equal `PVOS+0x4C`.
   Failure prints `"Illegal Machine Backup File!!"` after the format has
   already occurred. Only the 4-byte PVOS tag and the exact length are ever
   validated.
5. Reads and raw-writes the payload in chunks with
   `0x8C0312BC("drv0", sector, buf, count)` (which adds `PVOS+0x10` and
   bounds-checks against `PVOS+0x68`), then closes the file and invokes
   `0x8C030F14` flush/unmount paths.
6. On success it starts a reset countdown (5 seconds) and resets/reboots.

The raw write chain is `0x8C0312BC` -> `0x8C027074` -> `0x8C034064` ->
`0x8C02A934` (reliable write helper; the factory also has normal write
`0x8C02A848`). The raw read chain is `0x8C0313AC` -> `0x8C0270DA` ->
`0x8C0340CC` -> `0x8C02AAAA`.

### ROM DATA OUT/IN raw area copy `[STATIC]`

`ROM DATA OUT` (`0x8C07F304`) offers two choices and writes the selected raw
LBA range to `\crd0\DATAOUT.bin` **without a header**:

| Menu choice | LBA range | Size |
|---:|---|---:|
| 1 `FILESYSTEM_AREA` | `PVOS+0x10` .. `PVOS+0x10 + PVOS+0x68 - 1` = `0x00DEE000..0x00E79FFF` | 280 MiB |
| 2 `DB_AREA` | `0` .. `PVOS+0x10 - 1` = `0x00000000..0x00DEDFFF` | 0x00DEE000 sectors (~7.0 GiB) |

It calls absolute-LBA `0x8C02AAAA(lba, count, buf)` in 1 MiB (`0x800`-sector)
chunks and writes `count * 512` bytes via `0x8C02FDE2`.  It does not mount,
format or lock `drv0`.

`ROM DATA IN` (`0x8C07F548`) reads `\crd0\DATAOUT.bin` and raw-writes the
selected range with `0x8C02A848(lba, count, buf)` (absolute LBA; no PVOS
translation).  It is also a destructive raw-write operation and has the same
`FILESYSTEM_AREA` / `DB_AREA` selection.

### Read-only eMMC access inventory `[STATIC]`

The internal low-level helpers are present in the image even though no raw
block syscall exists:

| Function | Access | Scope / limits |
|---|---|---|
| `0x8C02AAAA(lba,count,buf)` | Read (CMD17/CMD18 via `0x8C02A242` / `0x8C029BD8` / `0x8C029D98`) | **Current eMMC partition** selected by `PARTITION_CONFIG`. Absolute LBA, no PVOS bounds check. Retries up to three attempts; see raw-block helper table above. Used by ROM DATA OUT. |
| `0x8C0313AC("drv0",sector,buf,count)` | Read via backend `0x8C0270DA` -> `0x8C0340CC` | Adds PVOS base LBA and enforces `sector+count <= PVOS+0x68` behind flag/state guards; confined to `drv0`. |
| `0x8C07F304` | Read | Factory `ROM DATA OUT`: raw `DB_AREA` or `FILESYSTEM_AREA` to `DATAOUT.bin` in 1 MiB chunks. |
| `0x8C02A118(dst512)` | Read (CMD8 SEND_EXT_CSD) | Reads the full 512-byte EXT_CSD from the card through MMCIF; refreshes the cached EXT_CSD copy used by the driver. |
| `0x8C02A1EE(buf)` / `0x8C02A80A(buf)` | Read (CMD10 SEND_CID) | Reads card CID; `0x8C08FC70` decodes/displays manufacturer/product data. |
| `0x8C028C9C(i,&size,&attr)` | Read cached geometry | For partitions 0..3: returns sector count and enhanced attribute from cached EXT_CSD as detailed in partition geometry above. |
| `0x8C02ACFA()` | Read cached partition access | Returns current `EXT_CSD[0xB3] & 7`: `0` for user, `access << 16` for boot/RPMB (`1..3`), `access - 4` for GP (`4..7`). |
| `0x8C02AC60(part)` / `0x8C02A3D8(part)` | Partition selection (CMD6 SWITCH) | Selects which partition subsequent CMD17/18/25 access. `0x8C02A3D8` first prepares `ERASE_GROUP_DEF` (`EXT_CSD[0xAF]=1`), then writes `PARTITION_CONFIG` access bits, sends CMD13 status, and rereads EXT_CSD to verify. This is non-destructive to stored data but is a **card configuration write**, not a strictly read-only command. |
| `0x8C0807A0(...)` | Read boot partition 0 | Calls `0x8C02AC60(-3)` (boot0), reads sector 0 into `0x8D31C800` with `0x8C02AAAA`, validates the `"CASIOIPL_V00"` header (`0x8C080702`) and checksum (`0x8C08089A`), then reads the boot image into `0xD1000000` with `0x8C02AB46` in `0x80`-sector chunks. Demonstrates a working boot0 read path in firmware. |
| `0x8C024566(...)` | Read boot partition 0 | Another boot0 reader: selects `0x8C02AC60(-3)` during USB/update negotiation and reads sector 0 with `0x8C02AAAA(0,1,buf)`. |
| `0x8C02A848` / `0x8C02A934` / `0x8C029F3A` | Write | Absolute-LBA write / reliable-write / DMA write helpers. Used by ROM DATA IN and factory tests; not read-only. |
| `0x8C02A55A` / `0x8C02AC58` | Partition configuration write | CMD6 writes GP_SIZE_MULT / PARTITION_SETTING_COMPLETED; persistent eMMC repartitioning, not read-only. |
| `0x8C02A3D8(-1)` | RPMB selection only | Sets PARTITION_ACCESS=3; no RPMB authentication/key/request protocol implementation was found, so this does not provide usable RPMB reads. |

The partition mapping is: `-3` boot0 (`PARTITION_ACCESS=1`), `-2` boot1
(`2`), `-1` RPMB (`3`); when `PARTITION_SETTING_COMPLETED` is clear `0`
selects the user area (`0`), and when set `0..3` select GP0..GP3 (`4..7`).

The cached EXT_CSD, CID, CSD and geometry fields live in the outside-image
RSRAM state area (`0xFD803B04..`, `0xFD803D04`, `0xFD803D14`, `0xFD803D24`,
`0xFD803D28`, `0xFD803D2C`, `0xFD803D30`; other flags at
`0xFD803B93..0xFD803B95`, `0xFD8039FC`), so their runtime contents are not
present in the 16 MiB snapshot. The RSRAM duplicate MMCIF driver that
populates these fields is relocated from `0x8C322AD8`; see
`10-rsram-services.md`.

### Backup coverage limits `[STATIC]`

The factory `BACKUP.bin` format is **not a full eMMC backup**:

- It covers only the internal `drv0` filesystem partition
  (`0x00DEE000..0x00E79FFF`, 280 MiB) plus its 512-byte model tag header.
- It excludes the low user-area `DB_AREA` (`0..0x00DEDFFF`) including any
  bootloader/partition metadata, the final `0x16000` sectors (44 MiB,
  `0x00E7A000..0x00E8FFFF`) after LBA `0x00E79FFF`, eMMC boot partitions,
  RPMB, GP partitions, and all card configuration.
- `ROM DATA OUT` can separately dump `DB_AREA` and `FILESYSTEM_AREA`, but only
  one selection at a time, overwriting `DATAOUT.bin`; it still excludes
  boot/GP/RPMB/EXT_CSD/identity configuration.
- Boot-partition raw sizes are `BOOT_SIZE_MULT (EXT_CSD[0xE2]) * 128 KiB`;
  GP partition sizes are described by the GP geometry formula above.
- No public syscall exposes raw block access or boot-partition selection; the
  helpers above are internal P1 functions and require execution in the
  firmware image with MMCIF/card initialized.
- Raw `SEND_EXT_CSD` (`0x8C02A118`) and CID helpers (`0x8C02A1EE`/`0x8C02A80A`)
  read the cached card identity/configuration fields. `PARTITION_CONFIG`,
  `PARTITION_SETTING_COMPLETED`, `GP_SIZE_MULT`, `ENH_SIZE_MULT/START_ADDR`,
  boot enable/write-protect bits and `ERASE_GROUP_DEF` control partitioning or
  lock state; they are not passive metadata.

### Read-only access and recovery limits `[STATIC]`

- The raw read path (`0x8C02AAAA`, and the bounded
  `0x8C0313AC`/`ROM DATA OUT` path) issues no MMC write commands and does not
  change `PARTITION_CONFIG`, but it only covers the **currently selected
  partition** (normally the user area). A strictly read-only path without
  card-configuration changes therefore cannot reach boot0/boot1/GP partitions
  through this firmware: even the boot0 checksum routine `0x8C0807A0` first
  calls `0x8C02AC60(-3)` (CMD6).
- RPMB is unavailable through this implementation: selecting access 3 is not
  sufficient without the authenticated request/key protocol, which is not
  implemented in the image.
- Recovery is not a public capability. The factory `RESTORE` routine
  destructively formats/recreates `drv0` before validating `\crd0\BACKUP.bin`
  and depends on an external `crd0` file; `ROM DATA IN` is a raw-write path
  from `\crd0\DATAOUT.bin`; no full-flash restore implementation is present
  in this image.

## microSD / SDHI `[STATIC][DOC]`

- SDHI host base: `0xA4D00000`, 16-bit register spacing.
- Firmware references offsets `+0x00..+0x1C8`, including command, argument,
  clock, status, and buffer fields.
- This is the removable microSD controller, separate from the internal
  MMCIF/eMMC path.
- DATAPLUS 10 family documentation specifies microSD/microSDHC support up to
  16 GB, FAT16/FAT32; exFAT/SDXC is not supported.
