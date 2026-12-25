# Nuts & Bolts

Jim Peterson’s three Tigercub programming volumes bring together **322 distinct Extended BASIC MERGE files**. Use them to add a menu, draw a line, sort data or handle a joystick. The [searchable CSV index](INDEX.csv) lists filenames, line ranges, subprograms and checksums.

## Files

| Collection | MERGE files | Lines | Text | Original archive |
|---|---:|---:|---|---|
| [Volume 1](volume-1/) | 100 | 615 | [Manual](volume-1/manual.txt) | [Lima 1155A](https://ftp.whtech.com/user%20groups/Lima/library/1155A.DSK) · [Lima 1155B](https://ftp.whtech.com/user%20groups/Lima/library/1155B.DSK) |
| [Volume 2](volume-2/) | 108 | 743 | [Manual](volume-2/manual.txt) | [Lima 1156A](https://ftp.whtech.com/user%20groups/Lima/library/1156A.DSK) · [Lima 1156B](https://ftp.whtech.com/user%20groups/Lima/library/1156B.DSK) |
| [Volume 3](volume-3/) | 114 | 724 | [Manual](volume-3/manual.txt) | [Lima 1157B](https://ftp.whtech.com/user%20groups/Lima/library/1157B.DSK) · [Lima 1157A](https://ftp.whtech.com/user%20groups/Lima/library/1157A.DSK) |

## Try one routine

1. Save your existing program first. Import [AVERAGE.tfi](volume-1/merge/AVERAGE.tfi) into a TI directory as a TIFILES file. Keep its internal name AVERAGE and its DISPLAY/VARIABLE 163 format.
2. In Extended BASIC, enter `NEW`, then `MERGE DSK1.AVERAGE`.
3. Type `LIST 20392` to see the routine. Consult the [Volume 1 manual](volume-1/manual.txt) for its arguments.

MERGE can replace matching line numbers. Consult the table before combining files. Keep the volumes in separate directories because some TI filenames recur. Use the companion XB programs with a raw Extended BASIC loader. The original manual mentions disk menus that are outside this collection.

## Release history

Charles Good records that Peterson’s heirs released Nuts & Bolts into the public domain. The 1995 Lima catalog confirms the later release of all three sets. Sources include the [WHTech collection introduction](https://ftp.whtech.com/emulators/pc99/tigercub/contents.txt) · [Lima 0815](https://ftp.whtech.com/user%20groups/Lima/library/0815.DSK) and the `-READFIRST` file dated May 15, 1995. The original 1984–1987 manuals describe the earlier commercial editions. They are preserved here for historical context. The later announcement covers the Nuts & Bolts collection. Credit for individual contributions remains in the files and manuals.

[Library](https://github.com/Distortions81/TI99-Software-Library) · [Package checksums](SHA256SUMS)
