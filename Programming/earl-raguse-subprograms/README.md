# Extended BASIC Subprograms

Earl Raguse’s collection of 80 MERGE files, 31 examples and supporting programs, and 10 documentation files. The [routine list](merge/README.md) and [CSV](INDEX.csv) give the line numbers used by each file.

**By** Earl Raguse

**Requires** Extended BASIC with MERGE and disk storage

## Run

Start with [BOXDEMO](examples/BOXDEMO.XB). Import the examples as TI PROGRAM files into DSK1 using the names before the extension. Include DBLBOXDEMO and DIR so the example can change screens. Enter `OLD DSK1.BOXDEMO` and `RUN`.

For a single subprogram, import [DECTOHEX](merge/DECTOHEX.tfi) intact. In a fresh Extended BASIC session enter `NEW`, `MERGE DSK1.DECTOHEX` and `LIST 8050`. Save your own work before merging. Even line 1 can be replaced.

The original disk menu is preserved for context. The original LOAD/PEEK file was absent. MUSICBASE, MUSICDEMO and UNDERLINER are also unavailable. Start examples directly from the [included files](examples/). Import [the manual files](docs/) as TIFILES and read the DISPLAY/VARIABLE 80 records with a compatible text reader. SUBLIST and SUBDOCSF1 are good starting points.

## Files

- [INDEX.csv](INDEX.csv)
- [merge/README.md](merge/README.md)
- [examples/ABOUTDISK.XB](examples/ABOUTDISK.XB)

## Redistribution

Public-domain collection. Earl Raguse’s included ABOUTDISK lines 110–150 record his public-domain donation and request attribution to him and other contributors. Keep original credits. The WARN examples acknowledge ideas by Gene Bohot. Third-party and unverified items, including SUBX, NOTEGENER, UNDERLINER and the related music examples, are excluded.

## Provenance

[WHTech · 0572.DSK](https://ftp.whtech.com/user%20groups/Lima/library/0572.DSK)

The normalized source disk has SHA-256 `07dd01c6e79026aa12c32c29fc2f80625f778ad99f6242609f959920b75b9411`.

[Library](https://github.com/Distortions81/TI99-Software-Library) · [Package checksums](SHA256SUMS)
