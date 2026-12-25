# Super Bugger 3.1

Keep all three TI files with their copyright notices.

Navarone Industries · Copyright 1982 · Version dated February 19, 1983 · Also known as TI Advanced Assembly Debugger

Single-step a TMS9900 program, set breakpoints and examine memory or registers. Use a working disk. Save your work before modifying memory.

## Run with Editor/Assembler

1. Use a TI-99/4A with 32K expansion, a disk controller and Editor/Assembler. Import the three TIFILES into DSK1, retaining the internal names.
2. Choose option 3, **Load and Run**. Load the object modules of the program you want to debug first.
3. Load `DSK1.SBUG` last. Press Enter at the next empty file prompt.
4. Enter `SBUG` at the program name prompt. The banner should identify SUPER-BUG version 3.1.

## Files

- [SBUG.tfi](SBUG.tfi) is the standard object file.
- [SBUGC.tfi](SBUGC.tfi) is an alternative compressed object file for the Editor/Assembler loader. Load one version only. BASIC loaders require the standard file.
- [HELP.tfi](HELP.tfi) contains the original instructions, command reference and copyright notice. Read it as a TI DISPLAY/VARIABLE 80 file.

## Distribution history

[MICROpendium, December 1984, page 37](https://4apedia.com/magazines/micropendium/1984/12%20-%20December%201984.pdf#page=37) names Super Bugger among the programs TI released into the public domain. The [Tri-Cities 99er newsletter, February 1985, page 5](https://www.whtech.com/ftp/user%20groups/Tri%20Cities/TriCities-1985-02.pdf#page=5) identifies Navarone as the producer and TI as the distributor to user groups. The files retain Navarone’s copyright notice. We found no separate permission from Navarone for commercial redistribution. Please share this copy free of charge. This selection covers the three original 3.1 files only. SuperBug II and later modifications are excluded.

[Chicago TI Faire library · TI_ADV_ASM_DEBUGGER.DSK](https://ftp.whtech.com/video/Chicago%20TI%20Fair%202014%20Videos/Chicago%20TI%20Faire%20Disk%202014/LIBRARIES/LIB_TI_DISKS_81/T_V_16/TI_ADV_ASM_DEBUGGER.DSK) · SHA-256 `05b1adb5b926de55066b67fd5d52602a49ab4af54a25b3f300c28780752f6612`

The TIFILES containers preserve the original records. No hardware testing was performed for this release.

[Library](../../README.md) · [File checksums](SHA256SUMS)
