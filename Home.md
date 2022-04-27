Welcome to the scorch wiki!

Memory layout (2022-04-26)

* $80 - $b5: zpage vars
* $1010 - $2f4f: main game screen ($28 * 200 = $1f40 bytes)
* $2f51 - $300f: unused area. It is cleared between rounds, because screen cleaning routine works with whole pages. Can be optimized.
* $3000 - $33ff: game font
* $3400 - $417f: display lists and text screen buffers
* $4180 - $74f7: game code
* $74f8 - $9303: constants and artworks
* $9304 - $9813: variables
* $9814 - $bAff: FREE $22eb (8939) (due to P/M gfx alignment)
* $bb00 - $bfff: P/M graphics (PMBASE = $b800)