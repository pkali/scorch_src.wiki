Welcome to the scorch wiki!

Memory layout (2022-06-25)

* $80 - $c8: zpage vars
* $1010 - $2f4f: main game screen ($28 * 200 = $1f40 bytes)
* $2f50 - $2fff: UNUSED $b0 (176 bytes)
* $3000 - $33ff: game font
* $3400 - $417f: display lists and text screen buffers [PurchaseDL -- START]
* $41D8 - $7ec5: game code [START -- TankColoursTable]
* $7ec6 - $98a2: constants and artworks [TankColoursTable -- TanksNames]
* $98a3 - $9F1C: variables [TanksNames -- variablesEnd] 
* some random free space due to RMT player alignment to $100
* $9fe0 - $A4ff: RMT reserved space
* $A300 - RMT PLAYER
* $b105 - $bb00: FREE ($9fb, 2555 bytes...) [TheEnd]
* $bb00 - $bfff: P/M graphics (PMBASE = $b800 due to P/M gfx alignment)