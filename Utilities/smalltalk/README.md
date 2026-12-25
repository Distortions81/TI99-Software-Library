# Smalltalk 3.0

A 1990 bulletin board system with assembly source.

**By** Lloyd Galenzoski

**Requires** 32K, E/A option 5, RS-232, a writable drive, CHARA1 and a local USERLOG

## Run

Import the TIFILES into the same TI directory. Choose Editor/Assembler option 5 (Run Program File) and enter `DSK1.ST`. Before starting, supply CHARA1 and create your own USERLOG on the same drive. The author specifies DISPLAY/FIXED 80 records with an uppercase username (24 columns), a password (6), a call count (4) and a last-message number (4). Use a private, offline setup. Press Enter at Waiting for local mode.

## Files

- [ST.tfi](ST.tfi)
- [SU.tfi](SU.tfi)
- [STINIT.tfi](STINIT.tfi)
- [STMAIN.tfi](STMAIN.tfi)
- [STMENU.tfi](STMENU.tfi)
- [STMBAS.tfi](STMBAS.tfi)
- [STDATX.tfi](STDATX.tfi)
- [STFCAT.tfi](STFCAT.tfi)
- [STFXFR.tfi](STFXFR.tfi)
- [STCONF.tfi](STCONF.tfi)

## Redistribution

Public-domain declaration. The introduction to STDOCS dedicates the program to the public domain. John Bohlier contributed the transfer buffer.

## Provenance

[Lima · 1256.DSK](https://ftp.whtech.com/user%20groups/Lima/library/1256.DSK)

The release statement is in `STDOCS` on the source disk. The normalized sector image has SHA-256 `c00665876999ae65134f819613c0c46d25a1902f766e9e679a50b732c08c5590`.

| Original TI name | Packaged file |
|---|---|
| `ST` | [ST.tfi](ST.tfi) |
| `SU` | [SU.tfi](SU.tfi) |
| `STINIT` | [STINIT.tfi](STINIT.tfi) |
| `STMAIN` | [STMAIN.tfi](STMAIN.tfi) |
| `STMENU` | [STMENU.tfi](STMENU.tfi) |
| `STMBAS` | [STMBAS.tfi](STMBAS.tfi) |
| `STDATX` | [STDATX.tfi](STDATX.tfi) |
| `STFCAT` | [STFCAT.tfi](STFCAT.tfi) |
| `STFXFR` | [STFXFR.tfi](STFXFR.tfi) |

STCONF.tfi is a new configuration template using the seven original settings and a generic greeting. Review these settings before use. No historical accounts, messages or site-specific welcome text are distributed.

[Library](https://github.com/Distortions81/TI99-Software-Library) · [Package checksums](SHA256SUMS)
