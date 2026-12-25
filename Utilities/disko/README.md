# DISKO · Disk Patch

Inspect disk sectors in hex or ASCII. The object module identifies itself as DPATCH.

**By** Texas Instruments

**Requires** 32K, Editor/Assembler and disk drive

## Run

Import the TIFILES into a dedicated working directory or disk and retain their internal names. **Use a write-protected copy for inspection. FCTN+8 rewrites the sector and can destroy data.** In Editor/Assembler select option 3, load `DSK1.DISKO`, end the file list with Enter and enter `START`. Choose the drive and the starting sector in hexadecimal. FCTN+1 shows hex and FCTN+2 shows ASCII. Read DISKO/DOC for the key list.

## Files

- [DISKO.tfi](DISKO.tfi)
- [DISKO_DOC.tfi](DISKO_DOC.tfi) · TI name `DISKO/DOC`

## Redistribution

The Ottawa TI-99/4 Users’ Group reported TI’s public-domain release of DISKO in April 1986. [Newsletter, page 16](https://ftp.whtech.com/user%20groups/OTIUG%20Ottawa/ottawa-1986-04.pdf#page=16). The standard object file matches the [JPUTIL copy](https://ftp.whtech.com/emulators/pc99/utils/jputil.dsk). All 143 checksummed object records and the START entry were verified. The separate DISKO2 is outside this package.

## Provenance

[WHTech · B09.ZIP](https://ftp.whtech.com/emulators/pc99/pc99%20dsk%20collection/Wayne/B/B09.ZIP) · Normalized disk SHA-256 `d4d1c0b6ba3144468ff8c40a6a7ae4fcb196e3cbec039d54f9cea7f8c390f0a2`

[Library](../../README.md) · [File checksums](SHA256SUMS)
