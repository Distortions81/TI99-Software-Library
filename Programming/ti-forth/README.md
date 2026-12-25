# TI Forth 3.0

The original TI-99/4A Forth system in a 90 KiB disk image. The disk contains FORTH, FORTHSAVE and SYS-SCRNS. The system uses fixed disk sectors for its screens. Keep the disk layout intact.

**By** Texas Instruments · Leon Tietz and Leslie O’Hagan

**Requires** 32K, Editor/Assembler and DSK1

## Run

1. Make a working copy of [TI-FORTH.DSK](TI-FORTH.DSK) and mount it as DSK1. Keep the master image unchanged.
2. Select Editor/Assembler, then option 3, **Load and Run**. Enter `DSK1.FORTH` at the file prompt.
3. At the Forth prompt, try `2 3 + .` to print 5. Use `MENU` to list the optional packages.

See [Starting Forth, section 1.3](https://www.whtech.com/ftp/user%20groups/TI-MES-England/Disk_Library/pdf_manuals/TI_FORTH_Manual-2ndEd%28LES%29.pdf) for the load options. The [two assembly source disks](../ti-forth-source/) are optional for running the system.

## Files

- [TI-FORTH.DSK](TI-FORTH.DSK)

## Redistribution

The [manual dedication](https://www.whtech.com/ftp/user%20groups/TI-MES-England/Disk_Library/pdf_manuals/TI_FORTH_Manual-2ndEd%28LES%29.pdf#page=3) records that TI placed the system in the public domain on December 21, 1983. [MICROpendium, December 1984, page 37](https://4apedia.com/magazines/micropendium/1984/12%20-%20December%201984.pdf#page=37) independently reports the release. The later edited manual is linked separately. The system credits Ed Ferguson’s TMS9900 adaptation of fig-FORTH as its starting point.

## Provenance

[Chicago TI Faire library · TI_FORTH.DSK](https://ftp.whtech.com/video/Chicago%20TI%20Fair%202014%20Videos/Chicago%20TI%20Faire%20Disk%202014/LIBRARIES/LIB_TI_DISKS_81/T_V_16/TI_FORTH.DSK) · SHA-256 `076ed555bca3073f0a28ca995e777f3a818000d974f4313b7542759ff7d110da`

The image matches the archived PHD 5098 copy (volume `10NOV82`, SHA-256 `9ea399ea39f2ed8de95ee4649bda36cdd6b2061fb37368ac68c3bdbd9607a67d`) outside the ten-byte volume name field. Its FORTH loader also matches BOOTOBJ on source disk B. No alternative cartridge loader is included.

[Library](https://github.com/Distortions81/TI99-Software-Library) · [Package checksums](SHA256SUMS)
