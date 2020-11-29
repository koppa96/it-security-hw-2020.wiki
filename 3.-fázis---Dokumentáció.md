# Natív komponens
## Architektúra
Az architektúra alapötlete az, hogy a program fő parse-olási funkcióit egy natív osztálykönyvtár tartalmazza, amit utána tetszőleges alkalmazásból fel lehet használni, mint statikus könyvtár (.lib fájl, C/C++ esetén), vagy mint dinamikus könyvtár (.dll / .so fájl, más nyelvekhez). A natív komponens egyetlen alkalmazásként is fordítható, ehhez további instrukciók a [Readme](https://github.com/koppa96/it-security-hw-2020) oldalon találhatók.

### Projekt struktúrája
A [projekt](https://github.com/koppa96/it-security-hw-2020/tree/main/parser) 3 alprojektre osztható, ezek:
- **parser_core:** a parser fő funkcionalitása, ez alkotja az osztálykönyvtárat.
- **parser_test:** C++ teszt alkalmazás, amely felhasználja parser_core-t. Egyetlen alkalmazásként történő fordítás esetén, ez az alkalmazás fő projektje.
- **parser_test_cs:** C# teszt alkalmazás, amely felhasználja parser_core-t. Példakódként szolgál arra, hogy hogyan lehet az osztálykönyvtárat más technológiákkal készült alkalmazásokban (pl. az elkészített webshop) felhasználni.

### Külső interface
Az osztálykönyvtár kifelé egyetlen függvényt biztosít, ennek definíciója:

`unsigned long long ParseAnimation(const char* in_buffer, unsigned long long in_len, char* out_buffer, unsigned long long out_len)`

**Bemeneti paraméterek:**
- **in_buffer:** bemeneti buffer, egy CAFF fájl nyers, bájtokban beolvasott tartalma.
- **in_len:** bemeneti buffer hossza.
- **out_buffer:** kimeneti buffer, ahová a hívó a kimenetet várja, tartalma a feldolgozott CAFF fájlhoz generált előnézet nyers bájtjai.
- **out_buffer_len:** a kimeneti bufferben elférő bájtok maximális száma.

**Kimenet:** a kimeneti bufferbe írt adatok tényleges hossza (mindig kisebb vagy egyenlő kell, hogy legyen a kimeneti buffer maximális hosszával).

### Főbb komponensek
- **LibApi:** a külső interface definícióit tartalmazza.
- **Parser:** feladata egy CAFF fájl tartalmának feldolgozása és egy Parse objektum előállítása, gyakorlatilag egy parse-olási folyamatként is felfogható. A folyamat eredményeként kiválasztódik az animáció képei közül az is, amely majd annak előnézeteként lesz felhasználva, ez tipikusan a leghosszabb ideig látható képet jelenti.
- **Parse:** egy feldolgozott CAFF fájl adatait tartalmazó objektum.
- **ParseImage:** egy Parse által tartalmazott objektum, amely egy az animáció egy képének (CIFF) adatait tartalmazza.
- **ImageBuilder:** feladata, hogy egy ParseImage objektumból egy megjeleníthető képet generáljon, kimenete egy Preview objektum, ami a nyers képet és annak hosszát tárolja.
- **Defines:** a program definícióit és konfigurációs beállításait tartalmazza.

## Biztonság biztosítása
Natív komponensről lévén szó, a programban különös figyelmet fektettünk a memória kezelés helyességére és biztonságosságára, ennek során a direkt memória foglalások (new) helyett smart pointereket (shared_ptr) használunk, redukálva a felszabadítatlan memóriából adódó hibákat.

Ahol erre lehetőség van, figyelünk a túlindexelés elkerülésére, a maximális lehetséges hosszok (pl. foglalt memória méretéből adódóan) ellenőrzésével és tiszteletben tartásával.

Ezen felül különböző (konfigurálható) követelményeket írunk elő a feldolgozandó adatok hosszára (pl. adatok maximális mérete) és integritására vonatkozóan (pl. a fájlnak fejléccel kell kezdődnie, amiből csak egy darab fordulhat elő), az egyes problémás, illetve veszélyes bemenetek elkerülése céljából.

A fentiek mellett szigorúan ellenőrizzük, hogy a specifikációban megadott követelmények teljesülnek-e (pl. egy CIFF fájl tartalmának mérete a szélessége * magassága * 3 kell, hogy legyen), amennyiben nem, a bemenetet hibásnak minősítjük.

## Tesztelés
A programot kézzel, saját bemenetekkel, illetve a fuzzer (AFL) segítségével teszteltük, utóbbinak egy példa kimenete alább látható:

<p align="center">
  <img width="783" height="614" src="https://user-images.githubusercontent.com/6017679/100548943-4331df80-3270-11eb-8e5e-952c1965b036.png"><br>
<i>AFL egy futtatásának kimenete</i>
</p>

A fuzzert többször, több számítógépen és környezetben is futtattuk, az eredményekről összességében elmondható, hogy 0 darab crash, illetve 0 darab hang jelentkezett, timeout-ok sajnos időnként, még a a program sebességre történő optimalizálása (a fenti kép még ezelőtt készült) után is előfordultak.
# Szerveralkalmazás
## Authentication
A felhasználók azonosítását az ASP Identity végzi. Bejelentkezéskor a kapott felhasználói adatok alapján ellenőrzi a jelszó helyességét. A felhasználó adatai (azonosító, szerepkörök) egy sütibe kerülnek tárolásra, amelyet a hívó kliens visszakap. Ez a cookie HttpOnly, azaz a kliens nem tudja JavaScript kódból elérni és módosítani. A kliens a böngésző bezárásakor törlődik, a felhasználó ezáltal kijelentkeztetésre kerül.

## Authorization
A felhasználók autorizációját a [TODO] végzi. A bejelentkezéskor visszakapott cookie-k segítségével a rendszer minden híváskor eldönti, hogy az adott felhasználó rendelkezik-e a megfelelő jogosultságokkal az oldal megtekintéséhez. Ez lehet szerepkör-ellenőrzés, például a jóváhagyások esetében. Lehet azonban egyszerűen annak vizsgálata is, hogy be van-e jelentkezve a felhasználó, például a vásárlás oldalon.

Az alkalmazás az alábbi három jogosultsági szintet különbözteti meg:
* **ADMIN**: Adminisztrátor felhasználó. Lehetősége van további felhasználókat adminisztrátorrá előléptetni. A feltöltött, elbírálásra váró animációkat elfogadhatja vagy elutasíthatja. Bármelyik animációt letöltheti vásárlás nélkül is. Az egyes animációkhoz fűzött kommenteket törölheti.
* **Bejelentkezett felhasználó**: aki nincs explicit adminisztrátor szerepkörben de bejelentkezett a rendszerbe. A feltöltött animációk közül csak a már elfogadottakat tekintheti meg. Kommentelhet, de nem törölheti más kommentjeit. Csak az általa feltöltött, vagy az általa már megvásárolt animációkat töltheti le.  
* **Bejelentkezés nélküli felhasználó**: aki egyáltalán nem jelentkezett be. Számára csak az elfogadott animációk listázása, illetve az animációk megtekintése elérhető. Bejelentkezés után kerül át a fenti két szerepkör egyikébe aszerint, hogy adminisztrátor-e vagy sem.

## Accounting
A logolás Serilog használatával történik. A kritikus végpontok hívása logolásra kerül, ennek segítségével utólag felderíthető, ha egy felhasználó például gyanúsan sok kritikus végpontot hívott meg, vagy egyáltalán melyik végpontokat használta.

A kritikus végpontok logolásakor mentésre kerül, hogy melyik felhasználó mikor melyik végponton milyen műveletet hajtott végre, és arra milyen státuszkódot kapott válaszul. Egyéb végpontoknál csak üzleti logikában történő explicit logolás történik, a felhasználó személyazonossága ekkor is rögzítésre kerül.

A logfájlok naponta új indexbe kerülnek, így azok feldolgozhatósága, kereshetősége lényegesen javul.

Logolás egyszerre történik konzolra, valamint az ElasticSearch sinkjére is. Ezek a logok később az ES által könnyen visszakereshetők, vetíthetők, transzformálhatók. Grafikus megjelenítésre a Kibana használata javasolt.


## Tesztelés
Az alkalmazást SonarQube használatával statikus analízisnek vetettük alá. A SonarQube az egyik legnépszerűbb statikus elemzési eszköz, többek között támogatja a C# nyelvet is.  
A futás eredménye az alábbi képen látható:
![SonarQube result](https://user-images.githubusercontent.com/22445736/100545874-79fefa00-325e-11eb-9176-9ba38afc637b.png)
A képen látható, hogy biztonságosság szempontjából remekül vizsgázott az elkészült alkalmazás. A jelzett hibákat manuálisan felülvizsgáltuk, ezek java része jelentéktelen, a szemantikus HTML-lel kapcsolatos, így ezeket figyelmen kívül hagytuk.

A vizsgálat nem terjedt ki a generált kódra, illetve a külső könyvtárakra. Ennek köszönhetően az eredmény az általunk megírt kód minőségét reflektálja, valós képet adva annak biztonságosságáról és megbízhatóságáról.

