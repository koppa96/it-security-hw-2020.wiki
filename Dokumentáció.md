# Natív komponens




# Szerveralkalmazás
## Authentication
A felhasználók azonosítását az ASP Identity végzi. Bejelentkezéskor a kapott felhasználói adatok alapján ellenőrzi a jelszó helyességét. A felhasználó adatai (azonosító, szerepkörök) egy sütibe kerülnek tárolásra, amelyet a hívó kliens visszakap. Ez a cookie HttpOnly, azaz a kliens nem tudja JavaScript kódból elérni és módosítani. A kliens a böngésző bezárásakor törlődik, a felhasználó ezáltal kijelentkeztetésre kerül.

## Authorization
A felhasználók autorizációját a [TODO] végzi. A bejelentkezéskor visszakapott cookie-k segítségével a rendszer minden híváskor eldönti, hogy az adott felhasználó rendelkezik-e a megfelelő jogosultságokkal az oldal megtekintéséhez. Ez lehet szerepkör-ellenőrzés, például a jóváhagyások esetében. Lehet azonban egyszerűen annak vizsgálata is, hogy be van-e jelentkezve a felhasználó, például a vásárlás oldalon.

Az alkalmazás két szerepkört különböztet meg:
* **ADMIN**: Adminisztrátor felhasználó. Lehetősége van további felhasználókat adminisztrátorrá előléptetni. A feltöltött, elbírálásra váró animációkat elfogadhatja vagy elutasíthatja. Bármelyik animációt letöltheti vásárlás nélkül is. Az egyes animációkhoz fűzött kommenteket törölheti.
* **Mindenki más**: aki nincs explicit adminisztrátor szerepkörben, az egyszerű felhasználó. A feltöltött animációk közül csak a már elfogadottakat tekintheti meg. Kommentelhet, de nem törölheti más kommentjeit. Csak az általa feltöltött, vagy az általa már megvásárolt animációkat töltheti le.


## Accounting
A logolás Serilog használatával történik. A kritikus végpontok hívása logolásra kerül, ennek segítségével utólag felderíthető, ha egy felhasználó például gyanúsan sok kritikus végpontot hívott meg, vagy egyáltalán melyik végpontokat használta.

A logfájlokba mentésre kerül, hogy melyik felhasználó mikor melyik végponton milyen műveletet hajtott végre, és arra milyen státuszkódot kapott válaszul. 

A logfájlok naponta új indexbe kerülnek, így azok feldolgozhatósága, kereshetősége lényegesen javul.



## Tesztelés


