Welcome to the scorch wiki!

Memory layout (2022-04-22)

* $80 - $b5: zpage vars
* $1010 - $2f4f: main game screen ($28 * 200 = $1f40 bytes)
* $2f51 - $300f: unused area. It is cleared between rounds, because screen cleaning routine works with whole pages. Can be optimized.
* $3010 - $3d92: display lists and text screen buffers
* $3d93 - $3fff: UNUSED $26d (621) bytes (font alignment)
* $4000 - $43ff: game font
* $4400 - $777e: game code
* $777f - $9303: constants and artworks
* $9304 - $9a99: variables
* $9a9a - $bAff: FREE $2066 (8294) (due to P/M gfx alignment)
* $bc00 - $bfff: P/M graphics (PMBASE = $b800)