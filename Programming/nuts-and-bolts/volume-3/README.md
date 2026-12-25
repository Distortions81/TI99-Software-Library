# Nuts & Bolts · Volume 3

**114 merge files** · 724 numbered lines · [Read the manual](manual.txt) · [Instructions and release history](../README.md)

[Jim Peterson’s Tigercub collection](https://ftp.whtech.com/emulators/pc99/tigercub/contents.txt) includes routines by several contributors. Keep the credits in the original files and manuals.

## Original files

- [Lima 1157B](https://ftp.whtech.com/user%20groups/Lima/library/1157B.DSK) · [Lima 1157A](https://ftp.whtech.com/user%20groups/Lima/library/1157A.DSK)
- Companion program · [WORKING.XB](WORKING.XB)
- Original manual records · [PAGE1](docs/PAGE1.tfi) · [PAGE2](docs/PAGE2.tfi) · [PAGE3](docs/PAGE3.tfi) · [PAGE4](docs/PAGE4.tfi) · [PAGE5](docs/PAGE5.tfi) · [PAGE6](docs/PAGE6.tfi) · [PAGE7](docs/PAGE7.tfi) · [PAGE8](docs/PAGE8.tfi) · [PAGE9](docs/PAGE9.tfi) · [PAGE10](docs/PAGE10.tfi) · [PAGE11](docs/PAGE11.tfi)

The text copy omits the editor control records. The original TIFILES copies retain them. The table shows the line numbers each file can replace in your program. Some files contain several subprograms or supporting statements.

| TI file | Lines | SUB names |
|---|---|---|
| [ACCEPTER](merge/ACCEPTER.tfi) | 21800–21802 | ACCEPTER |
| [ADVERB](merge/ADVERB.tfi) | 22635–22642 | ADVERB |
| [ARRAYFIND](merge/ARRAYFIND.tfi) | 21809–21815 | ARRAYFIND |
| [ARRAYSORT](merge/ARRAYSORT.tfi) | 21817–21837 | ARRAYSORT |
| [ARROW](merge/ARROW.tfi) | 21840–21840 | ARROW |
| [BACKDROP](merge/BACKDROP.tfi) | 21842–21845 | BACKDROP |
| [BACKFORTH](merge/BACKFORTH.tfi) | 21847–21850 | BACKFORTH |
| [BASIC](merge/BASIC.tfi) | 1–6 | — |
| [BETWEEN](merge/BETWEEN.tfi) | 21852–21855 | BETWEEN |
| [BIGLOW](merge/BIGLOW.tfi) | 21857–21885 | BIGLOW |
| [BIGWRITER](merge/BIGWRITER.tfi) | 21890–21891 | BIGWRITER |
| [BLACKCHAR](merge/BLACKCHAR.tfi) | 21893–21918 | BLACKCHAR |
| [BURST](merge/BURST.tfi) | 21920–21929 | BURST, SLURP |
| [BXB](merge/BXB.tfi) | 21931–21937 | BXB, CHAR, COLOR |
| [CALJUL](merge/CALJUL.tfi) | 21939–21939 | CALJUL |
| [CALLNUM](merge/CALLNUM.tfi) | 21941–21943 | CALLNUM |
| [CALLTEXT](merge/CALLTEXT.tfi) | 21945–21947 | CALLTEXT |
| [CHARMOVE](merge/CHARMOVE.tfi) | 21949–21961 | CHARMOVE |
| [CHECKFILE](merge/CHECKFILE.tfi) | 21963–21966 | CHECKFILE |
| [CHORD](merge/CHORD.tfi) | 21968–21969 | CHORD, CHORD |
| [CIRCLE](merge/CIRCLE.tfi) | 21970–21973 | CIRCLE |
| [CIRCLER](merge/CIRCLER.tfi) | 21975–21979 | CIRCLER |
| [CLOSEUP](merge/CLOSEUP.tfi) | 21981–21983 | CLOSEUP |
| [CODE](merge/CODE.tfi) | 21985–21989 | CODE |
| [CONVERT](merge/CONVERT.tfi) | 21991–21992 | CONVERT |
| [CURTAIN4](merge/CURTAIN4.tfi) | 21994–21998 | CURTAIN4 |
| [DEC_FRAC](merge/DEC_FRAC.tfi) | 22000–22002 | DEC_FRAC |
| [DELETE](merge/DELETE.tfi) | 22004–22005 | DELETE |
| [DIAGBAN](merge/DIAGBAN.tfi) | 22007–22010 | DIAGBAN |
| [DISPLAY](merge/DISPLAY.tfi) | 22012–22012 | DISPLAY |
| [DOODLE](merge/DOODLE.tfi) | 22014–22023 | DOODLE |
| [DOTPLOT](merge/DOTPLOT.tfi) | 22025–22043 | DOTPLOT, DIAGPLOT, BOXPLOT, LINEPLOT, CIRCPLOT |
| [DOUBLEHIGH](merge/DOUBLEHIGH.tfi) | 22045–22058 | DOUBLEHIGH |
| [DROPTITLE](merge/DROPTITLE.tfi) | 22062–22067 | DROPTITLE |
| [ED](merge/ED.tfi) | 22069–22074 | ED |
| [FANCYFONT](merge/FANCYFONT.tfi) | 22076–22082 | FANCYFONT |
| [FASTPLOT](merge/FASTPLOT.tfi) | 22084–22090 | FASTPLOT |
| [FIELD](merge/FIELD.tfi) | 22092–22094 | FIELD |
| [FIELDMAKE](merge/FIELDMAKE.tfi) | 22096–22101 | FIELDMAKE |
| [FIELDN](merge/FIELDN.tfi) | 22103–22106 | FIELDN |
| [FIELDPICK](merge/FIELDPICK.tfi) | 22108–22110 | FIELDPICK |
| [FIELDSAVE](merge/FIELDSAVE.tfi) | 22112–22113 | FIELDSAVE |
| [FIELDSORT](merge/FIELDSORT.tfi) | 22115–22122 | FIELDSORT |
| [FILL](merge/FILL.tfi) | 22124–22135 | FILL |
| [FIND](merge/FIND.tfi) | 22137–22144 | FIND |
| [FINISHED](merge/FINISHED.tfi) | 22146–22152 | FINISHED |
| [FLY](merge/FLY.tfi) | 22154–22161 | FLY |
| [FREEZE](merge/FREEZE.tfi) | 22163–22164 | FREEZE |
| [FUNNYFONT](merge/FUNNYFONT.tfi) | 22166–22172 | FUNNYFONT |
| [HALFCHAR](merge/HALFCHAR.tfi) | 22174–22185 | HALFCHAR |
| [HEBREW](merge/HEBREW.tfi) | 22187–22197 | HEBREW |
| [ING](merge/ING.tfi) | 1–22205 | ING |
| [JAPANESE](merge/JAPANESE.tfi) | 22206–22220 | JAPANESE |
| [JAWS](merge/JAWS.tfi) | 22222–22226 | JAWS |
| [JOYKEY](merge/JOYKEY.tfi) | 22228–22238 | JOYKEY |
| [JOYMOUSE](merge/JOYMOUSE.tfi) | 22240–22244 | JOYMOUSE |
| [JULCAL](merge/JULCAL.tfi) | 22246–22252 | JULCAL |
| [JUSTIFY](merge/JUSTIFY.tfi) | 22254–22254 | JUSTIFY |
| [JUSTIFY_N](merge/JUSTIFY_N.tfi) | 22256–22267 | JUSTIFY_N |
| [KEYJOY](merge/KEYJOY.tfi) | 22269–22270 | KEYJOY |
| [KEYSEARCH](merge/KEYSEARCH.tfi) | 22272–22291 | KEYSEARCH |
| [KINPUT](merge/KINPUT.tfi) | 22293–22297 | KINPUT |
| [KSPRITE](merge/KSPRITE.tfi) | 22299–22310 | KSPRITE |
| [LAST](merge/LAST.tfi) | 22312–22315 | LAST |
| [LOADPEEK](merge/LOADPEEK.tfi) | 22317–22318 | LOADPEEK |
| [LONGACCEPT](merge/LONGACCEPT.tfi) | 22320–22323 | LONGACCEPT |
| [LONGSHELLT](merge/LONGSHELLT.tfi) | 22325–22332 | LONGSHELLT |
| [MARKDOWN](merge/MARKDOWN.tfi) | 22334–22334 | MARKDOWN |
| [MARKUP](merge/MARKUP.tfi) | 22336–22336 | MARKUP |
| [MAXMIN](merge/MAXMIN.tfi) | 22338–22339 | MAXMIN |
| [MAXMINSTR](merge/MAXMINSTR.tfi) | 22341–22342 | MAXMINSTR |
| [MEDIAN](merge/MEDIAN.tfi) | 22344–22345 | MEDIAN |
| [MENU](merge/MENU.tfi) | 22347–22349 | MENU |
| [MENU2](merge/MENU2.tfi) | 22351–22354 | MENU2 |
| [MF](merge/MF.tfi) | 22356–22376 | SEC, CSC, COT, ARCSIN, ARCCOS, ARCSEC, ARCCSC, ARCCOT, SINH, COSH, TANH, SECH, CSCH, COTH, ARCSINH, ARCCOSH, ARCTANH, ARCSECH, ARCCSCH, ARCCOTH |
| [MID3](merge/MID3.tfi) | 22381–22381 | MID3 |
| [MOD](merge/MOD.tfi) | 22383–22383 | MOD |
| [MONEY](merge/MONEY.tfi) | 22385–22385 | MONEY |
| [NEON](merge/NEON.tfi) | 22387–22390 | NEON |
| [NEON2](merge/NEON2.tfi) | 22392–22400 | NEON2 |
| [NOTES](merge/NOTES.tfi) | 1–6 | — |
| [NUMST](merge/NUMST.tfi) | 22402–22407 | NUMST |
| [OLDENGLISH](merge/OLDENGLISH.tfi) | 22409–22427 | OLDENGLISH |
| [OLDSTYLE](merge/OLDSTYLE.tfi) | 22429–22437 | OLDSTYLE |
| [OPENER](merge/OPENER.tfi) | 22439–22449 | OPENER |
| [PRINTCODE](merge/PRINTCODE.tfi) | 22451–22453 | PRINTCODE |
| [RANDOM](merge/RANDOM.tfi) | 22455–22455 | RANDOM |
| [READER](merge/READER.tfi) | 22458–22466 | READER |
| [RECNUM](merge/RECNUM.tfi) | 22468–22472 | RECNUM, ENDFILE |
| [REDUCE](merge/REDUCE.tfi) | 22474–22475 | REDUCE |
| [ROUND](merge/ROUND.tfi) | 22477–22477 | ROUND |
| [SCATTER](merge/SCATTER.tfi) | 22479–22482 | SCATTER |
| [SEG](merge/SEG.tfi) | 22484–22485 | SEG |
| [SILENT](merge/SILENT.tfi) | 22487–22487 | SILENT |
| [SKINNY](merge/SKINNY.tfi) | 22489–22497 | SKINNY |
| [SLIDE](merge/SLIDE.tfi) | 22499–22505 | SLIDE |
| [SPOOKY](merge/SPOOKY.tfi) | 22507–22508 | SPOOKY |
| [SPRITETEXT](merge/SPRITETEXT.tfi) | 22511–22517 | SPRITETEXT |
| [SQUAT](merge/SQUAT.tfi) | 22519–22527 | SQUAT |
| [SQUIRMY](merge/SQUIRMY.tfi) | 22529–22535 | SQUIRMY |
| [SUBFLAG](merge/SUBFLAG.tfi) | 22537–22538 | SUBFLAG |
| [SUPERCHAR](merge/SUPERCHAR.tfi) | 22540–22546 | SUPERCHAR |
| [SWEEP](merge/SWEEP.tfi) | 22548–22553 | SWEEP |
| [THINLINE](merge/THINLINE.tfi) | 22555–22584 | THINLINE |
| [TIMEBAR](merge/TIMEBAR.tfi) | 22590–22595 | TIMEBAR |
| [TIMESTART](merge/TIMESTART.tfi) | 22597–22601 | TIMESTART, TIMEREAD |
| [TOL](merge/TOL.tfi) | 22603–22604 | TOL |
| [TOLP](merge/TOLP.tfi) | 22606–22607 | TOLP |
| [TRANSLIT](merge/TRANSLIT.tfi) | 22609–22611 | TRANSLIT |
| [TWOS](merge/TWOS.tfi) | 22613–22617 | TWOS |
| [UPSCROLL](merge/UPSCROLL.tfi) | 22619–22620 | UPSCROLL |
| [VARIANCE](merge/VARIANCE.tfi) | 22622–22623 | VARIANCE |
| [WALKING](merge/WALKING.tfi) | 22625–22626 | WALKING |
| [WINDOW](merge/WINDOW.tfi) | 22628–22631 | WINDOW |

## Source image checksums

- 1157B · `a3f5bf65cde9a020cfb6eb6271e029e31a865a291c89eadf70e858a2f62dbed9`
- 1157A · `98c05336225fda0fa0abae8c706977ddef5daa2e95a07c20c1ee6752cc98f24b`
