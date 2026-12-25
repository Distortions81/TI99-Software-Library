# Nuts & Bolts · Volume 1

**100 merge files** · 615 numbered lines · [Read the manual](manual.txt) · [Instructions and release history](../README.md)

[Jim Peterson’s Tigercub collection](https://ftp.whtech.com/emulators/pc99/tigercub/contents.txt) includes routines by several contributors. Keep the credits in the original files and manuals.

## Original files

- [Lima 1155A](https://ftp.whtech.com/user%20groups/Lima/library/1155A.DSK) · [Lima 1155B](https://ftp.whtech.com/user%20groups/Lima/library/1155B.DSK)
- Companion program · [TUTORIAL.XB](TUTORIAL.XB)
- Original manual records · [NB1DOC/1](docs/NB1DOC_1.tfi) · [NB1DOC/2](docs/NB1DOC_2.tfi) · [NB1DOC/3](docs/NB1DOC_3.tfi) · [NB1DOC/4](docs/NB1DOC_4.tfi)

The text copy omits the editor control records. The original TIFILES copies retain them. The table shows the line numbers each file can replace in your program. Some files contain several subprograms or supporting statements.

| TI file | Lines | SUB names |
|---|---|---|
| [ALTERNATE](merge/ALTERNATE.tfi) | 20451–20480 | ALTERNATE |
| [AVERAGE](merge/AVERAGE.tfi) | 20392–20392 | AVERAGE |
| [BELL](merge/BELL.tfi) | 20427–20427 | BELL |
| [BIGCHAR](merge/BIGCHAR.tfi) | 20086–20094 | BIGCHAR |
| [BIGCHAR2](merge/BIGCHAR2.tfi) | 20095–20101 | BIGCHAR2 |
| [BINARYDEC](merge/BINARYDEC.tfi) | 20120–20123 | BINARYDEC |
| [BORDER](merge/BORDER.tfi) | 20226–20227 | BORDER, WIPE |
| [CALENDAR](merge/CALENDAR.tfi) | 20061–20065 | CALENDAR |
| [CALLBELL](merge/CALLBELL.tfi) | 20501–20503 | CALLBELL |
| [CARDS](merge/CARDS.tfi) | 20260–20268 | CARDS |
| [CHAMELEON](merge/CHAMELEON.tfi) | 20044–20053 | CHAMELEON, CHAMWIPE |
| [CHARFACE](merge/CHARFACE.tfi) | 20066–20074 | CHARFACE |
| [CHARSAVE](merge/CHARSAVE.tfi) | 20114–20115 | CHARSAVE |
| [CHARSAVE2](merge/CHARSAVE2.tfi) | 20591–20595 | CHARSAVE2 |
| [CHARSET2](merge/CHARSET2.tfi) | 20602–20608 | CHARSET2 |
| [CHECK](merge/CHECK.tfi) | 20163–20163 | CHECK |
| [CHECKSAY](merge/CHECKSAY.tfi) | 20229–20229 | CHECKSAY |
| [CLOCK](merge/CLOCK.tfi) | 1–20450 | CLOCK |
| [COLORTEXT](merge/COLORTEXT.tfi) | 20504–20508 | COLORTEXT |
| [COLUMNIZER](merge/COLUMNIZER.tfi) | 20384–20387 | COLUMNIZER |
| [COUNTER](merge/COUNTER.tfi) | 21050–21052 | COUNTER |
| [CRAWL](merge/CRAWL.tfi) | 20128–20131 | CRAWL |
| [CURSOR](merge/CURSOR.tfi) | 21000–21010 | CURSOR, HEX_DEC |
| [CURSORCONT](merge/CURSORCONT.tfi) | 20139–20152 | CURSORCONT |
| [CURTAIN](merge/CURTAIN.tfi) | 20153–20156 | CURTAIN |
| [CURTAIN2](merge/CURTAIN2.tfi) | 20157–20162 | CURTAIN2 |
| [DIFFERENT](merge/DIFFERENT.tfi) | 20398–20401 | DIFFERENT |
| [FACTORIAL](merge/FACTORIAL.tfi) | 20356–20359 | FACTORIAL |
| [FADE-IN](merge/FADE-IN.tfi) | 20269–20274 | FADE_IN |
| [FADE-OUT](merge/FADE-OUT.tfi) | 20275–20282 | FADE_OUT |
| [FAILSAFE](merge/FAILSAFE.tfi) | 20433–20435 | FAILSAFE |
| [FASTJOY](merge/FASTJOY.tfi) | 20481–20481 | FASTJOY |
| [FLAG](merge/FLAG.tfi) | 20111–20113 | FLAG |
| [FLASH](merge/FLASH.tfi) | 20284–20287 | FLASH |
| [FLASH-ON](merge/FLASH-ON.tfi) | 20288–20292 | FLASH_ON |
| [FORMATTER](merge/FORMATTER.tfi) | 20164–20190 | FORMATTER, WAIT |
| [HEX-DEC](merge/HEX-DEC.tfi) | 20483–20487 | HEX_DEC |
| [HIGHLOW](merge/HIGHLOW.tfi) | 20388–20391 | HIGHLOW |
| [HIGHSCORE](merge/HIGHSCORE.tfi) | 20528–20534 | HIGHSCORE |
| [HIGHSCRAM](merge/HIGHSCRAM.tfi) | 20490–20500 | HIGHSCRAM |
| [HOLD](merge/HOLD.tfi) | 20440–20443 | HOLD |
| [INTERLUDE](merge/INTERLUDE.tfi) | 20105–20112 | INTERLUDE |
| [INVERSE](merge/INVERSE.tfi) | 20632–20639 | INVERSE |
| [JIGGLE](merge/JIGGLE.tfi) | 20523–20527 | JIGGLE |
| [JOYSELECT](merge/JOYSELECT.tfi) | 20132–20138 | JOYSELECT |
| [JOYWRAP](merge/JOYWRAP.tfi) | 20482–20482 | JOYWRAP |
| [KEYBOARD](merge/KEYBOARD.tfi) | 20293–20298 | KEYBOARD |
| [KILLQUIT](merge/KILLQUIT.tfi) | 1–20644 | KILLQUIT |
| [LARGECHAR](merge/LARGECHAR.tfi) | 20191–20215 | LARGECHAR |
| [LONGSHELL](merge/LONGSHELL.tfi) | 20321–20328 | LONGSHELL |
| [LONGSHELLN](merge/LONGSHELLN.tfi) | 20557–20564 | LONGSHELLN |
| [LOWERCASE](merge/LOWERCASE.tfi) | 20054–20060 | LOWERCASE |
| [MAJORSCALE](merge/MAJORSCALE.tfi) | 20240–20245 | MAJORSCALE |
| [MINORSCALE](merge/MINORSCALE.tfi) | 20246–20251 | MINORSCALE |
| [MIRROR](merge/MIRROR.tfi) | 20509–20517 | MIRROR |
| [MONGOLIAN](merge/MONGOLIAN.tfi) | 20230–20231 | MONGOLIAN |
| [MONTH](merge/MONTH.tfi) | 20343–20343 | MONTH |
| [MUSIC](merge/MUSIC.tfi) | 20240–20250 | MUSIC |
| [NO-REPEAT](merge/NO-REPEAT.tfi) | 20393–20397 | NO_REPEAT |
| [OUTSIDE-IN](merge/OUTSIDE-IN.tfi) | 20342–20344 | OUTSIDE_IN |
| [PACKING](merge/PACKING.tfi) | 20535–20539 | PACKING |
| [PACKNUM](merge/PACKNUM.tfi) | 20609–20617 | PACKNUM |
| [PASSWORD](merge/PASSWORD.tfi) | 20232–20236 | PASSWORD |
| [PAUSE](merge/PAUSE.tfi) | 20436–20439 | PAUSE |
| [PLAY](merge/PLAY.tfi) | 20252–20254 | PLAY |
| [PLAYORGAN](merge/PLAYORGAN.tfi) | 20256–20259 | PLAYORGAN |
| [PRICE](merge/PRICE.tfi) | 20075–20078 | PRICE |
| [QUICKSORT](merge/QUICKSORT.tfi) | 20307–20315 | QUICKSORT |
| [QUICKSORTN](merge/QUICKSORTN.tfi) | 20543–20551 | QUICKSORTN |
| [READCHAR](merge/READCHAR.tfi) | 20596–20600 | READCHAR |
| [READNUM](merge/READNUM.tfi) | 20618–20623 | READNUM |
| [READPACK](merge/READPACK.tfi) | 20540–20542 | READPACK |
| [READSCREEN](merge/READSCREEN.tfi) | 20601–20601 | READSCREEN |
| [RESORTNUM](merge/RESORTNUM.tfi) | 20565–20569 | RESORTNUM |
| [RESORTSORT](merge/RESORTSORT.tfi) | 20329–20333 | RESORTSORT |
| [RUSSIAN](merge/RUSSIAN.tfi) | 20216–20223 | RUSSIAN |
| [SAVESTRING](merge/SAVESTRING.tfi) | 20484–20489 | SAVESTRING |
| [SCALE](merge/SCALE.tfi) | 20237–20239 | SCALE |
| [SCREENGRID](merge/SCREENGRID.tfi) | 20019–20021 | SCREENGRID |
| [SCREENSAVE](merge/SCREENSAVE.tfi) | 20624–20631 | SCREENSAVE |
| [SCRUNCH](merge/SCRUNCH.tfi) | 20299–20306 | SCRUNCH |
| [SECTIONS](merge/SECTIONS.tfi) | 20375–20383 | SECTIONS |
| [SHOEHORN](merge/SHOEHORN.tfi) | 20334–20340 | SHOEHORN |
| [SHOEHORN-N](merge/SHOEHORN-N.tfi) | 20570–20576 | SHOEHORN_N |
| [SHUTOFF](merge/SHUTOFF.tfi) | 20585–20590 | SHUTOFF |
| [SLANT](merge/SLANT.tfi) | 20003–20018 | SLANT |
| [SLASH](merge/SLASH.tfi) | 20341–20341 | SLASH |
| [SLASHZERO](merge/SLASHZERO.tfi) | 20022–20027 | SLASHZERO |
| [SPRITESHOW](merge/SPRITESHOW.tfi) | 20124–20127 | SPRITESHOW |
| [TAKETURNS](merge/TAKETURNS.tfi) | 20518–20522 | TAKETURNS |
| [TIGER](merge/TIGER.tfi) | 20350–20355 | TIGER |
| [TITLE](merge/TITLE.tfi) | 20082–20085 | TITLE |
| [TWODIE](merge/TWODIE.tfi) | 20028–20043 | TWODIE |
| [TWOWAY](merge/TWOWAY.tfi) | 20000–20002 | TWOWAY |
| [UPDOWNWIPE](merge/UPDOWNWIPE.tfi) | 20640–20642 | UPDOWNWIPE |
| [UPSIDEDOWN](merge/UPSIDEDOWN.tfi) | 20079–20081 | UPSIDEDOWN |
| [WAIT](merge/WAIT.tfi) | 20577–20582 | WAIT |
| [WAITING](merge/WAITING.tfi) | 20428–20432 | WAITING |
| [WAITMUSIC](merge/WAITMUSIC.tfi) | 20102–20103 | WAITMUSIC |
| [WIPES](merge/WIPES.tfi) | 20360–20368 | WIPES |

## Source image checksums

- 1155A · `2ac149a9d6ad05e3413dcafcace2d87924925974d517d21f4f24610fe5f20871`
- 1155B · `c8d71e8e1f7e22ba2afaf76f7f53fa8dfbcdca4462d9e7ba7054aa3cc8b3b2c1`
