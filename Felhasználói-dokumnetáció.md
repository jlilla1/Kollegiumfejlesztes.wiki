# Felhasználói dokumentáció

## Általános ismertető
A kollégiumfejlesztési projekt az ajtónyitórendszer modernizálását mutatja be. A fejlesztés lényege a kulcsok lecserélése ujjlenyomatolvasókra, melyek beépítése nem igényelne komolyabb szerkezeti változtatást, valamint költséghatékony módon történne. Az időbeli, valamint anyagi korlát miatt ez csak egy prototípus, mely az ujjlenyomatolvasó helyett gombokkal operál. Az ajtó egy motor segítségével nyílik ki, vagy záródik be, melyet a belépő jogosultsága határoz meg. A modellben az egyes gombok jelentik az egyes jogosultságokat, ezek a tulajdonos, a vendég és az idegen. A rendszer a tulajdonosokat e-mail-ben értesíti, amennyiben egy vendég belépett a szobába (az értesítés tartalmazza azt is, hogy a vendég mely tulajdonoshoz kapcsolható). A jelenlegi rendszer a belépési adatokat egy Excel táblába gyűjti ki.

## Környezet
- Arduino IDE fejlesztői környezet
- Arduino Leonardo futtatási környezet

## Használat
A beléptető rendszer a gombok lenyomásának megfelelően nyitja ki vagy hagyja zárva az ajtót. 

A gombok, LED-k és funkcióik:

| Jogosultság | Sorszám | LED szín | Gomb pin | LED pin |
| ----------- | ------- | -------- | -------- | ------- |
| Tulajdonos | 1 | Zöld | 4 | 10 |
| Idegen| 2 | Piros| 2 | 9 |
| Vendég| 3 | Kék| 7| 11|

A program bemenete és eredménye:
A program a lenyomott gombnak megfelelően kiírja, hogy ki akart belépni és hogy azt mikor tette.

A vendégek belépése esetén e-mailt küld a tulajdonosoknak, hogy ki és mikor lépett be, valamint, hogy a személy kinek a vendége.

