# Microsoft Multiplan update

The five Multiplan update files distributed by TI for improved responsiveness and automatic cursor repeat. This package requires your existing software.

**By** Texas Instruments · user-group distribution

**Requires** Microsoft Multiplan cartridge and system disk

## Install

1. Back up the original Microsoft Multiplan system disk. Work on a copy.
2. Replace MPBASE, MPCHAR, MPDATA, MPINTR and OVERLAY on that copy. Import all five TIFILES using their internal names. Keep the original record format of OVERLAY.
3. Leave the other files in place and start Multiplan as usual. Hold a cursor key to check automatic repeat.

## Files

- [MPBASE.tfi](MPBASE.tfi)
- [MPCHAR.tfi](MPCHAR.tfi)
- [MPDATA.tfi](MPDATA.tfi)
- [MPINTR.tfi](MPINTR.tfi)
- [OVERLAY.tfi](OVERLAY.tfi)

## Redistribution

The [TI letter reproduced in August 1984](https://www.whtech.com/ftp/user%20groups/Kankakee/K3-1984-08.pdf#page=2) identifies these 5 files by name. [MICROpendium, December 1984, page 37](https://4apedia.com/magazines/micropendium/1984/12%20-%20December%201984.pdf#page=37) lists the file updates among TI’s public-domain releases. This package covers only the named updates. The cartridge, full system disk and third-party modifications are excluded.

## Provenance

[Cedar Valley · CV293.DSK](https://ftp.whtech.com/user%20groups/Cedar%20Valley/library/CV293.DSK) · normalized disk SHA-256 `aaef37f670af8a9889bb8bb70a0bbdf0dfb1ae4d504baf6071046f29228d1db3`

All 5 files match the same TI records on eight additional images, including [Boston Computer Society disk 005](https://ftp.whtech.com/user%20groups/Boston%20Computer%20Society/library/BCS005.DSK) and the [update disk with MICROpendium’s instructions](https://ftp.whtech.com/emulators/pc99/pc99%20dsk%20collection/TISoftwareLibrary/Multiplan/UPG/3152.ZIP). The TIFILES wrappers preserve the filenames, contents and record types.

[Library](https://github.com/Distortions81/TI99-Software-Library) · [Package checksums](SHA256SUMS)
