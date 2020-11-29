## Authentication
A felhasználók azonosítását az ASP Identity végzi. Bejelentkezéskor a kapott felhasználói adatok alapján ellenőrzi a jelszó helyességét. A felhasználó adatai (azonosító, szerepkörök) egy Json Web Tokenbe kerülnek tárolásra, amelyre aláírás kerül, így egy rosszindulatú kliens nem tudja meghamisítani a benne szereplő adatokat, tehát a token "source of truth"-nak tekinthető. A hívó kliens ezt a tokent egy cookie-ban visszakapja.

## Authorization
A felhasználók autorizációját a [TODO] végzi. A bejelentkezéskor visszakapott cookie-k segítségével a rendszer minden híváskor eldönti, hogy az adott felhasználó rendelkezik-e a megfelelő jogosultságokkal az oldal megtekintéséhez. Ez lehet szerepkör-ellenőrzés, például a jóváhagyások esetében. Lehet azonban egyszerűen annak vizsgálata is, hogy be van-e jelentkezve a felhasználó, például a vásárlás oldalon.

## Accounting



## Tesztelés


