# Fejlesztői dokumentáció

## Feladat
A kollégiumfejlesztési projekt az ajtónyitórendszer modernizálását mutatja be. A fejlesztés lényege a kulcsok lecserélése ujjlenyomatolvasókra, melyek beépítése nem igényelne komolyabb szerkezeti változtatást, valamint költséghatékony módon történne. Az időbeli, valamint anyagi korlát miatt ez csak egy prototípus, mely az ujjlenyomatolvasó helyett gombokkal operál. Az ajtó egy motor segítségével nyílik ki, vagy záródik be, melyet a belépő jogosultsága határoz meg. A modellben az egyes gombok jelentik az egyes jogosultságokat, ezek a tulajdonos, a vendég és az idegen. A rendszer a tulajdonosokat e-mail-ben értesíti, amennyiben egy vendég belépett a szobába (az értesítés tartalmazza azt is, hogy a vendég mely tulajdonoshoz kapcsolható). A jelenlegi rendszer a belépési adatokat egy Excel táblába gyűjti ki.

## Tervezési fázis
A projekt az első gondolatok szerint egy ujjlenyomatolvasóval operáló prototípus lett volna, ám ezt az ötletet elvetettük (az okára a „Felmerülő problémák” cím alatt még visszatérünk). Az ujjlenyomatolvasót először négy, majd három nyomógombra cseréltük, melyek eredetileg 1-1 LED-del voltak összekapcsolva, melyet a későbbiek folyamán egy RGB LED-re cseréltünk a kábelek átláthatósága és a letisztultabb forma érdekében. 

## Felmerülő problémák
- Az első probléma, amibe ütköztünk az ujjlenyomatolvasó szenzor beszerzése volt. A dilemmánk az volt, hogy a megbízható belföldi forrásból beszerezhető modell meghaladta az anyagi korlátjainkat, a külföldről behozható olcsóbb modellek esetében féltünk, hogy nem fog megfelelően funkcionálni, vagy esetleg nem is érkezik meg az szükséges időn belül. Ezeket mérlegelve, valamint szaktanári engedélyt kérve döntöttünk a gombos megoldás mellett.
- Problémát jelentett még a kábelek elrendezése, melyek akadályozták a gombok lenyomását, az elrendezés, valamint a három LED egy RGB LED-re cserélése nagyban megkönnyítette a dolgunkat.
## Áramköri rajzok

![kapcsolasirajz](https://user-images.githubusercontent.com/45033736/71089844-f27dbf80-21a1-11ea-9e0a-6ba0255db6c9.png)

## Felhasznált elemek
- Arduino Leonardo
- 3 db mini nyomógomb
- 1 db RGB LED
- 1 db DC motor
- 4 db ellenállás (4.70 KΩ)
- kábelek

![felhasznalt elemek](https://user-images.githubusercontent.com/45033736/71090023-50120c00-21a2-11ea-871d-d1f8d9ddcd22.png)

A gombok, LED-k és funkcióik:

| Jogosultság | Sorszám | LED szín | Gomb pin | LED pin |
| ----------- | ------- | -------- | -------- | ------- |
| Tulajdonos | 1 | Zöld | 4 | 10 |
| Idegen| 2 | Piros| 2 | 9 |
| Vendég| 3 | Kék| 7| 11|


## Környezet
- Arduino IDE fejlesztői környezet
- Arduino Leonardo futtatási környezet

## Forráskód
### Alapprogram (projekt1.0):
```c
byte motorPin1=13;
byte motorPin2=12;
byte motorPin3=8;
byte motorPin4=6;
byte motorPin5=5;
byte motorPin6=3;
```
Itt a motor bekötése látható, a byte típust memóriatakarékosság szempontjából előnyösnek találtuk, ezért esett rá a választásunk. Mivel nem rendelkeztünk külön motorvezérlő egységgel, így ennél kesevebb kábellel nem tudtunk elegendő áramot juttatni a motorba. Itt a tömbben tárolás is megfelelő opció lehet.
```c
struct tulaj{
  char nev[30];
  char nept[7];
  byte vdb;
};

struct vendeg{
  char nev[30];
  char nept[7];
  int tulaj;
};

struct LED{
  byte ledPin;
  byte buttonPin;
};
```
Itt definiáljuk a használt struct-okat. A tulaj, illetve a vendeg a belépő jogosultságokhoz tartozó struktúrák, melyekben megtalálhatóak az egyértelmű azonosításhoz szükséges adatok, azaz a név (nev) és a Neptun-kód (nept). Mindez az egyértelmű hozzárendelést szolgálja. A tulaj esetén szerepel még az egyes személyekhez tartozó vendégek száma (vdb). A kollégiumi szabályzat szerint egy embernek legfeljebb három vendége lehet, így nincs szükség byte-nál nagyobb típusra. A vendeg struct-ban szereplő tulaj mezőre azért van szükség, hogy meg tudjuk határozni, hogy mely vendég, mely lakóhoz tartozik. Erre biztonsági és felelősségvállalási szempontok miatt van szükség. Mindkét esetben a nept mező hosszát a fix zárókarakter miatt volt szükséges 6 helyett 7-re van állítani. 
A LED struct-ban az egyes LED színekhez rendeljük hozzá a gombokat.
```c
const LED myLed[] ={{10,4},{9,2},{11,7}};

tulaj T[]={{"Janoki Lilla","G4O424",0},{"Ori Viktoria","KH12Q2",0},{"Soos Brigitta","T42LZ8",0},{"Pap Martin Felician","GW1EP3",0}};
vendeg V[12]={{"Gipsz Jakab","AAAAAA",0},{"John Doe","BBBBBB",0},{"Valaki Valami","CCCCCC",0},{"Michael Jackson","DDDDDD",2},{"Selena Gomez","EEEEEE",3},{"Palvin Barbara","FFFFFF",3}};
byte buttonState = 0; 
byte n = 10;
```
Mivel a LED-ek, illetve a gombok bemenete is fix, így a konstans megfelelő megoldás. A tömb a három LED színnek megfelelően a LED lábak, valamint a hozzájuk tartozó gombok bemeneteit kapcsolja össze.
A tulaj tömbbe a szobában lakó személyek vannak felvéve. Természetesen ez egy mindennapokban használt rendszer esetén változik, nem négy fix emberrel operálunk. Erre megoldás az adatbázisban egy szobaszám oszlop felvétel lehetne, melyben ki tudnánk választani, hogy mely szoba lakóinak nevére van szükség.
A vendeg tömb fix 12 elemének oka az, hogy minden lakóhoz legfeljebb 3 vendég tartozhaz, a szoba lakói pedig maximum 4-en lehetnek. Amennyiben adatbázist használunk, az utolsó mezőben valószínűleg egy név fog szerepelni, de mivel mi fixen 4 személlyel dolgoztunk, a helytakarékosság miatt indexeket használtunk a vendégek és a tulajok összekötéséhez.
A buttonState értéke alaphelyzetben 0, lényegében egy bool változóként funkcionál, értéke 0 vagy 1 lehet, amennyiben 0, akkor a gomb nincs lenyomva.
Az n segédváltozó, csak a szimuláció része, a random generáláshoz szükséges. A alapértéknek a generáláson kívül eső értéket adtunk.
```c
void setup() {
  
  Serial.begin(9600);
   Serial.println("CLEARSHEET"); 
   Serial.println("CLEARDATA"); 
   Serial.println("LABEL,Date,Time,Name,Neptun,Jogok");
   
  pinMode(motorPin1,OUTPUT);
  pinMode(motorPin2,OUTPUT);
  pinMode(motorPin3,OUTPUT);
  pinMode(motorPin4,OUTPUT);
  pinMode(motorPin5,OUTPUT);
  pinMode(motorPin6,OUTPUT);
  
  for(byte i =0; i<3; i++){
    pinMode(myLed[i].buttonPin, INPUT );
    pinMode (myLed[i].ledPin,OUTPUT );
  }
  
  for(byte i =0; i<12; i++){
    if(T[V[i].tulaj].vdb < 4){
      T[V[i].tulaj].vdb = T[V[i].tulaj].vdb+1;
    }
  }
  

  Serial.println("RESETTIMER"); 
}
```
Ebben a kódrészben az Arduino Leonardo egység felprogramozása található. Itt határoztuk meg az alapinformációkat, azaz az egyes pin-ek jellegét. A Serial.begin az adatbevitelhez szükséges, ezzel indítjuk el a kommunikációt, pontosabb leírás a PLX-DAQ file dokumentációjában található. A motor pin-eket OUTPUT-ra állítottuk, így áramot adunk rájuk, valamint a gombokat az adatbekérés érdekében IN-, míg a LED-et a fényjelzés miatt OUTPUT-ra állítottuk. Az ebben a részletben szereplő utolsó for ciklusban azt vizsgáljuk, hogy mely tulajhoz hány vendég tartozik. Ezt annek érdekébentesszük, hogy ha valaki új vendéget szeretne hozzáadni, ám ez a vizsgálat nem feltétlen szükséges. A "RESETTIMER" sorról szintén megtalálható minden információ a PLX-DAQ file dokumentációjában.
```c
void loop() {
  for(byte i =0; i<3; i++){
     buttonState = digitalRead(myLed[i].buttonPin);
    if(buttonState == HIGH){
      analogWrite(myLed[i].ledPin,255); 
      switch(i){
        case 0:
          n = random(4);
          Serial.print("DATA,DATE,TIME,");
          Serial.print(T[n].nev);
          Serial.print(",");
          Serial.print(T[n].nept);
          Serial.print(",");
          Serial.print("nincs");
          Serial.print(",");
          Serial.println("Tulaj");
          open();
          delay(2000);
          break;
        case 2:
          n = random(6);
         

          Serial.print("DATA,DATE,TIME,");
          Serial.print(V[n].nev);
          Serial.print(",");
          Serial.print(V[n].nept);
          Serial.print(",");
          Serial.print(T[V[n].tulaj].nev);
          Serial.print(",");
          Serial.println("vendeg");
          open();
          delay(2000);
          break;
       case 1:
          Serial.print("DATA,DATE,TIME,");
          Serial.print("idegen");
          Serial.print(",");
          Serial.print("idegen");
          Serial.print(",");
          Serial.print("nincs");
          Serial.print(",");
          Serial.println("nincs");
          delay(2000);
          break;
      }

      
      
    }else{
      analogWrite(myLed[i].ledPin,0);
    }    
  }
}
```
Itt négy egymásba ágyazott függvény található, a void loop a futás során folyamatosan működik, a for ciklus folyamatosan figyeli a LED tömböt és végighalad rajta, ám a gyors futási idő miatt mi ebből semmiféle késedelmet nem érzékelünk. Az if függvény minden alkalommal végigmegy a gombokon és megvizsgálja, hogy azok le vannak-e nyomva (myLed[i].buttonPin), ha az érték HIGH, akkor a LED felvillan. A switch case pedig attól függően, hogy mely gombot nyomtuk le eldönti a további teendőket. Amennyiben tulaj vagy vednég lép be, a Log file-ban megjelenik a belépés ideje, a belépő neve, valamint Neptun-kódja. Vendég esetében az is szerepel, hogy a személy mely tulajhoz tartozik. Mindezek mellett még látható a jogosultság is a táblázatban. Idegen esetén adatok nem kerülnek rögzítésre a file-ban, valós rendszer esetén ezt célszerű megváltoztatni (pl.: amennyiben egy szintfelelős lép be a szobába érdemes lehet jelezni a bentlakóknak). Hogyha az érték LOW, a LED nem villan fel. Amennyiben a belépni kívánó személy arra jogosult, az open függvény elindul.
```c
void open(){
  digitalWrite(13,0);
  digitalWrite(12,0);
  digitalWrite(8,0);

  digitalWrite(6,1);
  digitalWrite(5,1);
  digitalWrite(3,1);
  delay(350);
  
  digitalWrite(13,0);
  digitalWrite(12,0);
  digitalWrite(8,0);

  digitalWrite(6,0);
  digitalWrite(5,0);
  digitalWrite(3,0);
  delay(5000);
  
  digitalWrite(13,1);
  digitalWrite(12,1);
  digitalWrite(8,1);

  digitalWrite(6,0);
  digitalWrite(5,0);
  digitalWrite(3,0);
  delay(350);

  digitalWrite(13,0);
  digitalWrite(12,0);
  digitalWrite(8,0);

  digitalWrite(6,0);
  digitalWrite(5,0);
  digitalWrite(3,0);

}
```
Ez a függvény nyitja ki az ajtót, azaz forgatja el a motort. A forgatási mechanizmus 350-ig fut (mivel így fordul el 90°-kal), majd 5s késleltetés után visszafordul, illetve kikapcsol.

### PLX-DAQ file:
https://forum.arduino.cc/index.php?topic=437398.msg3251256#msg3251256

### E-mail küldő prgramkód (Sheet1):
```c
VERSION 1.0 CLASS
BEGIN
  MultiUse = -1  'True
END
Attribute VB_Name = "Sheet1"
Attribute VB_GlobalNameSpace = False
Attribute VB_Creatable = False
Attribute VB_PredeclaredId = True
Attribute VB_Exposed = True
Private Sub Worksheet_Change(ByVal Target As Range)

    Dim KeyCells As Range
    Set KeyCells = Range("F:F")
    Dim val As String
    
If Not Application.Intersect(KeyCells, Range(Target.Address)) _
           Is Nothing Then
    val = Cells(Rows.Count, 6).End(xlUp).Value
    If val = "vendeg" Then
            Call Mail
        Else
           
    End If
        

End If
End Sub
```
Ez a rész figyeli azt, hogy érkezik-e be adat, amennyiben érkezik elindítja a levélküldő programot. A program mindig az Excel file F oszlopának utolsó elemét kapja meg, ha a mezőben a vendég szó szerepel meghívja a Mail-t, mely egy mások által előre megírt program, ami Outlook-on keresztül működik.
```c
Sub Mail()
    Dim OutApp As Object
    Dim OutMail As Object
    Dim strbody As String
    Dim vnev As String
    Dim vtnev As String
    Dim vdate As String
    
    vnev = Cells(Rows.Count, 3).End(xlUp).Value
    vtnev = Cells(Rows.Count, 5).End(xlUp).Value
    vdate = Cells(Rows.Count, 1).End(xlUp).Value & " " & Format(Cells(Rows.Count, 2).End(xlUp).Value, "h:m:s")
    Set OutApp = CreateObject("Outlook.Application")
    Set OutMail = OutApp.CreateItem(0)

    strbody = "Hello egy vendég belépett a szobába" & vbNewLine & vbNewLine & _
              "NÉV: " & vnev & vbNewLine & _
              "BEENGEDTE: " & vtnev & vbNewLine & _
              "EKKOR: " & vdate & vbNewLine & _
              "MINDENKI A SAJÁT VENDÉGEIÉRT TARTOZIK FELELÕSSÉGGEL! A VENDÉGEK BELÉPÉSÉRÕL A SZOBA MINDEN LAKÓJA ÉRTESÍTÉST KAP!"

    On Error Resume Next
    With OutMail
        .To = "pap.martin227@gmail.com"
        .CC = "janoki.lilla@gmail.com"
        .BCC = ""
        .Subject = "vendég belépés"
        .Body = strbody
        'You can add a file like this
        '.Attachments.Add ("C:\test.txt")
        .Send   'or use .Display
    End With
    On Error GoTo 0

    Set OutMail = Nothing
    Set OutApp = Nothing
End Sub
```
A format függvény azért volt szükséges, mert használata nélkül az időt tizedestörtként jelenítette meg az e-mail. Az OutApp más levelezőprogram használata esetén természetesen a programnak megfelelően változtatható. Az strbody segíttségével szövegeztük meg az e-mailt, mely tartalmazza , hogy ki lépett be, az illető mely lakó vendége, illetve, hogy mikor történt a belépés. A program valamilyen hiba esetén továbblép. Az OutMail Outlookhoz tartozó programrész, melyben beállíthatjuk, hogy a levél ki(k)nek megy, mi a tárgya, illetve szövege, valamint file(ok) csatolására is van lehetőség, mely funkcióra nekünk most nem volt szükségünk. Ezután a program befejződik. A log-oláshoz szükséges további kód a PLX-DAQ file-ban megtalálható.

## Tesztelés
A tesztelés során a modell megfelelően funkcionált. Kisebb bonyodalmat jelentett a gombok, valamint a motor időnkénti érintkezési hibája. A szerkezet az elvárt funkcióknak megfelelően működött, elfordította a kulcsot a zárban, valamint a késleltetés után vissza is csukta azt. Az e-mail küldést is végrehajtotta vendég belépése esetén.

## Fejlesztési lehetőségek
- A jelenlegi fázisban mi egy olyan prototípust készítettünk, mely gombokkal operál, valamint az adatokat egy Excel fájlba gyűjti, mely természetesen csak a prototípus adatmennyiségét képes kezelni. Az értesítési rendszer e-mail-en keresztül működik.
- A következő fázisban, azaz a tényleges üzembe helyezés során a nagyobb adatmennyiség tárolásának érdekében egy SQL-adatbázis (pl.: MySQL, mely ingyenesen letölthető) használata javasolt. Ebben a fázisban, amennyiben a modell nincs hálózatra kötve egy ujjlenyomathoz supervisor-i jogosultságot lehetne kötni, mellyel minden szobához hálózat nélkül is hozzá lehetne rendelni az ujjlenyomatokat.
- A második fázisban a hálózatra kötés következne, mely segítségével egy központi server segítségével az egész rendszer távfelügyelettel működtethető volna, a jelenlegi rendszerbe integrálható lenne.
- Egyéb felhasználási területe lehet egy munkaidő figyelőre rendszer, melyben a nap első belépése és utolsó kilépése közt eltelt időt lehetne megfigyelni, pl.: az egyetemi dolgozók esetében.
