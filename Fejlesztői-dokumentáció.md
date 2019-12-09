# Fejlesztői dokumentáció

## Feladat
A kollégiumfejlesztési projekt az ajtónyitórendszer modernizálását mutatja be. A fejlesztés lényege a kulcsok lecserélése ujjlenyomatolvasókra, melyek beépítése nem igényelne komolyabb szerkezeti változtatást, valamint költséghatékony módon történne. Az időbeli, valamint anyagi korlát miatt ez csak egy prototípus, mely az ujjlenyomatolvasó helyett gombokkal operál. Az ajtó egy motor segítségével nyílik ki, vagy záródik be, melyet a belépő jogosultsága határoz meg. A modellben az egyes gombok jelentik az egyes jogosultságokat, ezek a tulajdonos, a vendég és az idegen. A rendszer a tulajdonosokat e-mail-ben értesíti, amennyiben egy vendég belépett a szobába (az értesítés tartalmazza azt is, hogy a vendég mely tulajdonoshoz kapcsolható). A jelenlegi rendszer a belépési adatokat egy Excel táblába gyűjti ki, a választás okára a későbbiekben szintén visszatérek.

## Tervezési fázis
A projekt az első gondolatok szerint egy ujjlenyomatolvasóval operáló prototípus lett volna, ám ezt az ötletet elvetettük (az okára a „Felmerülő problémák” cím alatt fogok kitérni). Az ujjlenyomatolvasót először négy, majd három nyomógombra cseréltük, melyek eredetileg 1-1 LED-del voltak összekapcsolva, melyet a későbbiek folyamán egy RGB LED-re cseréltünk a kábelek átláthatósága és a letisztultabb forma érdekében. 

## Felmerülő problémák
- Az első probléma, amibe ütköztünk az ujjlenyomatolvasó szenzor beszerzése volt. A dilemmánk az volt, hogy a megbízható belföldi forrásból beszerezhető modell meghaladta az anyagi korlátjainkat, a külföldről behozható olcsóbb modellek esetében féltünk, hogy nem fog megfelelően funkcionálni, vagy esetleg nem is érkezik meg az szükséges időn belül. Ezeket mérlegelve, valamint szaktanári engedélyt kérve döntöttünk a gombos megoldás mellett.
- Problémát jelentett még a kábelek elrendezése, melyek akadályozták a gombok lenyomását, az elrendezés, valamint a három LED egy RGB LED-re cserélése nagyban megkönnyítette a dolgunkat.
## Áramköri rajzok

## Felhasznált elemek
- Arduino Leonardo
- 3 db mini nyomógomb
- 1 db RGB LED
- 1 db DC motor

## Környezet
- Arduino IDE fejlesztői környezet
- Arduino Leonardo futtatási környezet

## Forráskód

## Tesztelés

## Fejlesztési lehetőségek
- A jelenlegi fázisban mi egy olyan prototípust készítettünk, mely gombokkal operál, valamint az adatokat egy Excel fájlba gyűjti, mely természetesen csak a prototípus adatmennyiségét képes kezelni. Az értesítési rendszer e-mail-en keresztül működik.
- A következő fázisban, azaz a tényleges üzembe helyezés során a nagyobb adatmennyiség tárolásának érdekében egy SQL-adatbázis (pl.: MySQL, mely ingyenesen letölthető) használata javasolt. Ebben a fázisban, amennyiben a modell nincs hálózatra kötve egy ujjlenyomathoz supervisor-i jogosultságot lehetne kötni, mellyel minden szobához hálózat nélkül is hozzá lehetne rendelni az ujjlenyomatokat.
- A második fázisban a hálózatra kötés következne, mely segítségével egy központi server segítségével az egész rendszer távfelügyelettel működtethető volna, a jelenlegi rendszerbe integrálható lenne.
- Egyéb felhasználási területe lehet egy munkaidő figyelőre rendszer, melyben a nap első belépése és utolsó kilépése közt eltelt időt lehetne megfigyelni, pl.: az egyetemi dolgozók esetében.
