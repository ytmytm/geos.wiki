
Proposed RAM layout

```
Bank0

$00000-$000ff - RAM expansion control page, DeskTop start/end/length, overlays data, first free page
$00100-$078ff - DeskTop cache (120 pages)
$07900-$0d8ff - DeskAccessory swap space (DeskAccessory may be only $6000 long)
$0d900-$0ffff - unused, space for 2 disk drivers ($0d80 long)

Bank1
$10000-$1ffff - 1541 #8 disk cache

Bank2
$20000-$2ffff - 1541 #8 disk cache

Bank3
$30000-$3aaff - 1541 #8 disk cache (683 pages)
$3ab00-$3ffff - unused / start 1541 #9 cache here / start RAM disk here / 85 pages / 21K

Bank4
$40000-$4ffff - continue whatever is in top of bank 3 / 64K

Bank5
$50000-$5ffff - ditto / 64K

Bank6
$60000-$6ffff - ditto / 64K / 213K of RAM disk if whole space used, at least 32K more available in bank 7

Bank7
$70000-$77FFF - ditto
$7B000-$7BFFF - uncompressed standard icons?
$7C000-$7DFFF - back screen
$7E000-$7FFFF - front screen, use the top 192 unused bytes for display list
```
