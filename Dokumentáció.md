# Natív komponens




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

