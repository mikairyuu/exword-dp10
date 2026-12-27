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
  `0x8C57ECE0`, `0x8C57F5C8`, `0x8C57EDD0`) load function pointers from the
  `0xFD800xxx` service/control area and dispatch through them. That area is
  outside the 16 MiB P1 image, so the concrete filesystem backend behind the
  VFS layer is not visible in the image.
- Other observed slots used by platform/MMCIF code: `0xFD803B00`,
  `0xFD803D28`, `0xFD803D2C`, `0xFD803D30`.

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
- Internal MMCIF init and runtime state use the outside-image slots listed
  above; the complete filesystem policy is not inside the 16 MiB image.

### Raw-block access limitation `[STATIC]`

- No raw-block MMCIF entry was identified among the 586 syscall-table
  targets, and no documented public raw-block API was found in the analysed
  code.
- This does **not** prove that no raw-block service exists elsewhere:
  it could be reachable through unanalysed wrappers, internal P1 gateways, or
  the outside-image `0xFD800xxx` service area.
- The 16 MiB image is a RAM image. It does not contain eMMC boot partitions,
  the partition table, CID/EXT_CSD, or user-area data, and no full-flash
  restore implementation is present in the analysed code.

### Factory test-menu eMMC and backup paths `[STATIC]`

The firmware test-menu code contains eMMC card and backup/restore screens:

- eMMC screens and operations (strings at `0x8C1C89D0..0x8C1C91xx`):
  - `eMMC CHECK`, `eMMC WRITE`, `eMMC Reliable WRITE`, `eMMC READ`,
    write/read loop tests;
  - `eMMC Information`, `eMMC Dump CID`;
  - `eMMC Create Partition` with partition size/attribute output;
  - implementation entry points include `0x8C08EB5C` (eMMC check menu) and
    `0x8C08F82C` (partition creation helper).
- Backup/restore screens (strings at `0x8C1C36C4..0x8C1C39xx`):
  - `BACKUP` routine `0x8C07F812` writes `\crd0\BACKUP.bin` through the
    internal file layer;
  - `RESTORE` routine `0x8C07FCB8` reads `\crd0\BACKUP.bin`, offers to format
    the user area and writes the backup image back;
  - related screens include `USERAREA COPY`, `ROM DATA IN/OUT`, `TJFS PHYSICAL
    FORMAT` and `DELETE PASSWORD`.
- OS update screens exist (`OS UPDATE`, `SDCARD DATA UPDATE`,
  `USB OS UPDATE` at `0x8C1C402C..0x8C1C4160`), consistent with the OS
  recognizing `.bin` files in `drv0` as update packages.

These are factory/service test-menu handlers, not the public add-in syscall
interface. They call internal file, MMCIF and block helpers and may require
test-menu keys/state.

### Backup/restore feasibility and limits `[STATIC][HYP]`

- The identified backup/restore path is file based (`\crd0\BACKUP.bin`,
  user-area copy/format). The 16 MiB image does not establish that it saves or
  restores eMMC boot partitions, partition table, CID, or EXT_CSD.
- No raw-block write/read service was identified among the 586 syscall-table
  targets. The low-level block helpers (`0x8C028DB8..0x8C02AC60`) exist in the
  image, and factory test code calls block/MMCIF helpers, but exposing them
  through an add-in would require calling internal firmware paths or outside
  image services not documented here.
- A full-flash backup/restore using only the public add-in API is not
  supported by identified syscalls.
- Any attempt to run the factory format/partition/restore routines is
  destructive and is not recommended without a verified external recovery
  path.

## microSD / SDHI `[STATIC][DOC]`

- SDHI host base: `0xA4D00000`, 16-bit register spacing.
- Firmware references offsets `+0x00..+0x1C8`, including command, argument,
  clock, status, and buffer fields.
- This is the removable microSD controller, separate from the internal
  MMCIF/eMMC path.
- DATAPLUS 10 family documentation specifies microSD/microSDHC support up to
  16 GB, FAT16/FAT32; exFAT/SDXC is not supported.
