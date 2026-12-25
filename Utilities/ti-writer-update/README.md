# TI-Writer update

True lowercase characters and formatter changes, including a choice of two serial printer defaults. This package requires your existing software.

**By** Texas Instruments · user-group distribution

**Requires** TI-Writer cartridge and system disk

## Install

1. Back up the original TI-Writer system disk. Work on a copy.
2. Import CHARA1 and replace EDITA1 and EDITA2. Preserve the TI filenames inside the TIFILES containers.
3. Choose **one** formatter pair below. Set the destination names on the copy to `FORMA1` and `FORMA2` in either case.

| Printer default | Import as FORMA1 | Import as FORMA2 |
|---|---|---|
| `RS232.BA=1200.LF` | FORMA1.tfi | FORMA2.tfi |
| `RS232.BA=4800.LF` | FORMA4800A.tfi | FORMA4800B.tfi |

Start TI-Writer as usual. Both copies of the second formatter segment have identical data. The two original filenames are preserved to match TI’s instructions.

## Files

- [CHARA1.tfi](CHARA1.tfi)
- [EDITA1.tfi](EDITA1.tfi)
- [EDITA2.tfi](EDITA2.tfi)
- [FORMA1.tfi](FORMA1.tfi)
- [FORMA2.tfi](FORMA2.tfi)
- [FORMA4800A.tfi](FORMA4800A.tfi)
- [FORMA4800B.tfi](FORMA4800B.tfi)

## Redistribution

The [TI letter reproduced in August 1984](https://www.whtech.com/ftp/user%20groups/Kankakee/K3-1984-08.pdf#page=2) identifies these 7 files by name. [MICROpendium, December 1984, page 37](https://4apedia.com/magazines/micropendium/1984/12%20-%20December%201984.pdf#page=37) lists the file updates among TI’s public-domain releases. This package covers only the named updates. The cartridge, full system disk and third-party modifications are excluded.

## Provenance

[Cedar Valley · CV293.DSK](https://ftp.whtech.com/user%20groups/Cedar%20Valley/library/CV293.DSK) · normalized disk SHA-256 `aaef37f670af8a9889bb8bb70a0bbdf0dfb1ae4d504baf6071046f29228d1db3`

All 7 files match the same TI records on eight additional images, including [Boston Computer Society disk 005](https://ftp.whtech.com/user%20groups/Boston%20Computer%20Society/library/BCS005.DSK) and the [update disk with MICROpendium’s instructions](https://ftp.whtech.com/emulators/pc99/pc99%20dsk%20collection/TISoftwareLibrary/Multiplan/UPG/3152.ZIP). The TIFILES wrappers preserve the filenames, contents and record types.

[Library](https://github.com/Distortions81/TI99-Software-Library) · [Package checksums](SHA256SUMS)
