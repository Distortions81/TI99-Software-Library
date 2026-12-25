# Harrison’s XB Compiler

Compile a supported subset of TI Extended BASIC. The package includes all three compiler segments and the DEMO7 examples.

**By** Bruce Harrison

**Requires** 32K, Editor/Assembler, disk drive and TI Extended BASIC

## Run

Import the TIFILES into a dedicated working directory or disk and retain their internal names. Read INSTRUCT1 first. Save the XB input in MERGE format on a working disk. Keep COMP1, COMP2 and COMP3 together. From Editor/Assembler option 5 run `DSK1.COMP1`. Use a different output name. For the assembly step you must supply your own compatible assembler. The LOADASM helper is also omitted because it depends on that assembler.

## Files

- [COMP1.tfi](COMP1.tfi)
- [ACCTIME_O.tfi](ACCTIME_O.tfi) · TI name `ACCTIME/O`
- [CMPCHAR.tfi](CMPCHAR.tfi)
- [COLOR.tfi](COLOR.tfi)
- [COMP2.tfi](COMP2.tfi)
- [COMP3.tfi](COMP3.tfi)
- [DEMO7.tfi](DEMO7.tfi)
- [DEMO7MER.tfi](DEMO7MER.tfi)
- [DEMO7_A.tfi](DEMO7_A.tfi) · TI name `DEMO7/A`
- [DEMO7_C.tfi](DEMO7_C.tfi) · TI name `DEMO7/C`
- [DEMO7_M.tfi](DEMO7_M.tfi) · TI name `DEMO7/M`
- [DEMO7_S.tfi](DEMO7_S.tfi) · TI name `DEMO7/S`
- [ERRTRAP.tfi](ERRTRAP.tfi)
- [FORNEXT.tfi](FORNEXT.tfi)
- [GCHAR.tfi](GCHAR.tfi)
- [HVCHAR.tfi](HVCHAR.tfi)
- [INSTRUCT1.tfi](INSTRUCT1.tfi)
- [KEY.tfi](KEY.tfi)
- [LINBYLIN1.tfi](LINBYLIN1.tfi)
- [LOADCOMP.tfi](LOADCOMP.tfi)
- [ONGTS.tfi](ONGTS.tfi)
- [PRINT.tfi](PRINT.tfi)
- [PRINTINST.tfi](PRINTINST.tfi)
- [STDDAT.tfi](STDDAT.tfi)
- [STDOPN.tfi](STDOPN.tfi)
- [STDSUB.tfi](STDSUB.tfi)

## Redistribution

INSTRUCT1 places the compiler disk in the public domain with two explicit exceptions, Art Green’s RAGASM and RAGASN. The separate assembler, its loader and the standalone High Memory Loader are omitted. Keep the credits in the compiler files intact.

## Provenance

[WHTech · COMPILER.DSK](https://ftp.whtech.com/emulators/pc99/Harrison/COMPILER.DSK) · Normalized disk SHA-256 `d8d5fd89ed74b78a1a71c2278809c3f038785f8d17055ce0e22b0f81da2b4983`

[Library](../../README.md) · [File checksums](SHA256SUMS)
