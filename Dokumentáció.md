# Natív komponens




# Szerveralkalmazás
## Authentication
A felhasználók azonosítását az ASP Identity végzi. Bejelentkezéskor a kapott felhasználói adatok alapján ellenőrzi a jelszó helyességét. A felhasználó adatai (azonosító, szerepkörök) egy sütibe kerülnek tárolásra, amelyet a hívó kliens visszakap.

## Authorization
A felhasználók autorizációját a [TODO] végzi. A bejelentkezéskor visszakapott cookie-k segítségével a rendszer minden híváskor eldönti, hogy az adott felhasználó rendelkezik-e a megfelelő jogosultságokkal az oldal megtekintéséhez. Ez lehet szerepkör-ellenőrzés, például a jóváhagyások esetében. Lehet azonban egyszerűen annak vizsgálata is, hogy be van-e jelentkezve a felhasználó, például a vásárlás oldalon.

## Accounting
A logolás Serilog használatával történik. A kritikus végpontok hívása logolásra kerül, ennek segítségével utólag felderíthető, ha egy felhasználó például gyanúsan sok kritikus végpontot hívott meg, vagy egyáltalán melyik végpontokat használta.

A logfájlokba mentésre kerül, hogy melyik felhasználó mikor melyik végponton milyen műveletet hajtott végre, és arra milyen státuszkódot kapott válaszul. 

A logfájlok naponta új indexbe kerülnek, így azok feldolgozhatósága, kereshetősége lényegesen javul.



## Tesztelés


