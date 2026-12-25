# TI Forth assembly source disks

The two assembly source disks for [TI Forth](../ti-forth/), with nine plain-text listings for reading on a modern computer.

**By** Texas Instruments

**Requires** Editor/Assembler and DSK2 for the COPY paths

## Using the disks

- **Disk A** contains ASMSRC, its three included source files and FORTH2. The dictionary source uses `DSK2.ASMSRC1` through `DSK2.ASMSRC3`.
- **Disk B** contains DRIVER, UTILEQU, UTILROM, UTILRAM, BOOT and BOOTOBJ. DRIVER reads its three utility files from DSK2.

For assembly, mount a copy of the appropriate disk as DSK2 and use separate output storage. The [TI instructions](https://www.whtech.com/ftp/user%20groups/Kankakee/K3-1984-08.pdf#page=3) explain how the two parts fit together and why changes to the memory image may require changes to BOOT. To run Forth directly, use the [system disk](../ti-forth/).

The listings in `source/` preserve the original names inside COPY statements. Each TI record becomes one line with trailing spaces removed. The two sector images retain all 11 original files including the object files.

## Files

- [FORTH-A.DSK](FORTH-A.DSK)
- [FORTH-B.DSK](FORTH-B.DSK)
- [Read the assembly source](source/)

## Redistribution

[TI’s user-group letter](https://www.whtech.com/ftp/user%20groups/Kankakee/K3-1984-08.pdf#page=2) and the [accompanying technical notes](https://www.whtech.com/ftp/user%20groups/Kankakee/K3-1984-08.pdf#page=3) document this separate two-disk source release. The [manual dedication](https://www.whtech.com/ftp/user%20groups/TI-MES-England/Disk_Library/pdf_manuals/TI_FORTH_Manual-2ndEd%28LES%29.pdf#page=3) and [MICROpendium, December 1984, page 37](https://4apedia.com/magazines/micropendium/1984/12%20-%20December%201984.pdf#page=37) document the public-domain status of the Forth system. The letter supplies the source to user groups without a separate explicit public-domain declaration for these disks. This evidence applies to this historical release only.

## Provenance

Boston Computer Society library, normalized to 90 KiB sector images. All 11 files match the TI-4TH-A and TI-4TH-B copies in the PC99 Forth collection.

- [BCS009.DSK · A](https://ftp.whtech.com/user%20groups/Boston%20Computer%20Society/library/BCS009.DSK) · SHA-256 `46ceedf4c41f322b0a5296d83df806c02d5ae27ad246e2dec86ccf915f5acf95`
- [BCS010.DSK · B](https://ftp.whtech.com/user%20groups/Boston%20Computer%20Society/library/BCS010.DSK) · SHA-256 `eed6db5080590030ab4f553197dda3663cf349d56227e83647b8ec33ba4f782c`

[Library](https://github.com/Distortions81/TI99-Software-Library) · [Package checksums](SHA256SUMS)
