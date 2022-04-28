Welcome to the scorch wiki!

Memory layout (2022-04-26)

* $80 - $b5: zpage vars
* $1010 - $2f4f: main game screen ($28 * 200 = $1f40 bytes)
* $2f50 - $2fff: UNUSED $b0 (176 bytes)  WARNING! Due to an existing error further $28 bytes are written with garbage.
* $3000 - $33ff: game font
* $3400 - $417f: display lists and text screen buffers
* $4180 - $74f7: game code
* $74f8 - $9303: constants and artworks
* $9304 - $966e: variables
* $966f - $bAff: FREE $2490 (9360 bytes)
* $bb00 - $bfff: P/M graphics (PMBASE = $b800 due to P/M gfx alignment)