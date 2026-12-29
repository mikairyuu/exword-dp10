# References

> Scope: companion to the XD-G4800 / DATAPLUS 10 / DY800 (BIOS 01.00,
> OS 01.00) architecture notes. Linked material is public cross-model
> documentation and hardware manuals.

## Related projects `[DOC]`

- **Dataplux** — DATAPLUS 10 platform and board documentation, hardware-verified
  on XD-Y6500 / XD-JTY6030 (CY761 / CY762); includes cross-model R1/R4 RAM
  takeover/staging ranges and P1/P2 cache-alias handling:
  <https://github.com/kuroma6666/exword-dataplux>
- **libdataplus** — DATAPLUS add-in SDK headers and libraries:
  <https://github.com/brijohn/libdataplus>
- **DOOM-DP9** — DATAPLUS 9 reference implementation, linker/layout notes and
  a 4 MiB allocated heap at `0x8D800000` on CY700:
  <https://github.com/SMB-Chan/DOOM-DP9>
- **libexword** — host-side USB/OBEX tooling and protocol references:
  <https://github.com/brijohn/libexword>
- **exword-template** — add-in project template / build rules:
  <https://github.com/brain-hackers/exword-template>

## Renesas manuals `[DOC]`

- **SH-4A Software Manual**, Rev. 1.50 (REJ09B0003-0150Z), October 2004:
  <https://www.renesas.com/en/document/mas/sh-4a-software-manual>
- **SH-4A Extended Functions Software Manual**, Rev. 2.00 (R01US0060EJ0200),
  January 2013:
  <https://www.renesas.com/en/document/mas/sh-4a-extended-functions-software-manual>
- **SH7724 User's Manual: Hardware** (SH-MobileR2R), REJ09B0560-0100,
  May 2010:
  <https://www.renesas.com/en/document/mat/sh7724-users-manual-hardware>
- **SH7734 User's Manual: Hardware**, Rev. 1.00 (R01UH0233EJ0100),
  June 2012:
  <https://www.renesas.com/en/document/mah/sh7734-users-manual-hardware>

## Graphics comparison sources `[DOC]`

These are public cross-model references for `08-graphics.md` and
`11-rgpvg-protocol.md`; they do not describe DY800-specific registers or
command encodings.

- **SH7724 GStreamer Multimedia Framework** (R01AN0511EU0100, Rev. 1.00,
  Jan 2011): DirectFB user-space 2D stack, UIO 2DG driver, Linux fbdev
  LCDC, VEU/BEU/JPU/CEU drivers:
  <https://www.renesas.com/en/document/apn/gstreamer-multimedia-framework-sh7724>
- **SH7734 2D Graphics Accelerator Drawing Example** (R01AN1394JJ0100,
  Rev. 1.00, Feb 2013): public 2DG command/display-list API usage:
  <https://www.renesas.com/ja/document/apn/905421>
- **Writing DirectFB gfxdriver For Your Embedded System**, Takanari Hayama,
  ELCE 2007: SH7722 gfxdriver model (`DFB_GRAPHICS_DRIVER(sh7722)`,
  `devmem` system module, `EmitCommands()`):
  <https://elinux.org/images/6/6c/Elce2007_directfb_gfx.pdf>
- **Khronos OpenVG 1.1 Specification**: path filling/stroking, image
  drawing, transforms and alpha blending semantics:
  <https://registry.khronos.org/OpenVG/specs/openvg-1.1.pdf>

## R-GPVG SDK references `[SDK][DOC]`

These public Renesas SH7268/SH7269 graphics-SDK materials are used for
comparative static analysis of the R-GPVG low-level driver and shader/command
structure in `11-rgpvg-protocol.md`; they are not DY800 firmware and are not
hardware-verified on XD-G4800:

- **SH7268/SH7269 Group Graphics Library RGA Application Note**,
  R01AN2840JJ0212 Rev. 2.12 (2018-01-26): RGA C/C++ API, Canvas2D/H-W
  acceleration table, initialization, RGPNCG porting layer and R-GPVG
  interrupt integration.
- **SH7268/SH7269 RGA SDK** (`RGA.lib`, `RGAH.lib`, `RGPNCG` sample sources
  and headers; PublicVersion 2.10, `RGAH_VERSION 101`): published Renesas
  vendor libraries distributed with the application note; only extracted
  inventory facts and original analysis are reproduced here.
- **SH7268/SH7269 RGA Test and RGA Tutorial application notes**
  (R01AN2865JJ0212, R01AN2856JJ0101), bundled with the same SDK package:
  usage/reference material for the RGA API.

## Audio codec comparison sources `[DOC]`

Public AKM codec datasheets are used only to compare register numbering
with the DY800 audio tables. They are not DY800 measurements and do not
identify the installed codec:

- **AKM AK4678** datasheet (official AKM PDF):
  <https://www.akm.com/content/dam/documents/products/audio/audio-codec/ak4678ecb/ak4678ecb-en-datasheet.pdf>
- **AKM AK4675** datasheet (public mirror):
  <https://datasheet4u.com/pdf/1098705/AK4675.pdf>
- **AKM AK4679** datasheet (public mirror):
  <https://datasheet4u.com/pdf/798670/AK4679.pdf>
