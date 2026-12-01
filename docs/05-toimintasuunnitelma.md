# Toimintasuunnitelma – Lähiavaruuden vahtikoira (Near Earth Dashboard)

## Osallistujat ja kunkin osuus
* **[Aleksios Tuovinen]** (`@aleksiost`): Yksilötyö. Vastuulla palautteen analysointi, kehityskohteiden priorisointi, tekninen ratkaisusuunnittelu, työmääräarviot sekä onnistumiskriteerien ja testitapausten määrittely.

## Palautteen analyysi ja kehityskohteiden tärkeysjärjestys

Vertaispalaute (https://moodle.metropolia.fi/mod/forum/discuss.php?d=238009&parent=551138) vahvistaa, että sovelluksen nykyinen käyttötapaus, lasimainen käyttöliittymä (UI) sekä virheenkäsittely (esim. verkkoyhteyden katkeaminen) toimivat selkeästi ja vastaavat avaruudesta kiinnostuneiden käyttäjien tarpeisiin. Visuaalista perusrakennetta tai nykyisiä suodattimia ei siis ole tarpeen muuttaa.

Palautteen keskeinen kehitysehdotus koskee **historiadatan tarkastelua**, joka jätettiin alkuperäisessä versiossa tietoisesti rajauksen ulkopuolelle:
* **Merkitys tavoitteisiin nähden:** Nykyisellään sovellus toimii vain kuluvan hetken tilannekuvana. Historiadatan lisääminen nostaisi sovelluksen arvoa merkittävästi, sillä käyttäjä voisi tutkia myös menneitä huomattavia asteroidiohituksia.
* **Tekninen toteutettavuus ja reunaehdot:** Sekä NASA:n NeoWs-rajapinta (`start_date` ja `end_date`) että EPIC-kuva-arkisto (`/api/natural/date/YYYY-MM-DD`, dataa vuodesta 2015 alkaen) tukevat päivämääräkohtaisia hakuja. Koska sovellus käyttää oletuksena NASA:n `DEMO_KEY`-avainta (rajoitus 30 kutsua tunnissa), useiden päivämäärien selaaminen tukkisi rajapinnan nopeasti ilman välimuistitusta.

**Priorisointi ja rajaus:**
1. **Prioriteetti 1 (Korkea): Päivämäärävalitsin ja historiadatan haku.** Vastaa suoraan vertaispalautteeseen ja tuo suurimman lisäarvon käyttäjälle.
2. **Prioriteetti 2 (Keskitaso): Haettujen päivämäärien istuntokohtainen välimuistitus.** Välttämätön tekninen tukiominaisuus, joka estää `DEMO_KEY`-kyselyrajan ylittymisen historiadataa selattaessa.
* **Ennallaan pidettävät rajaukset:** Etäisyyksien 1:1-mittakaavaa ei edelleenkään toteuteta, sillä se heikentäisi palautteessa kiiteltyä visuaalista selkeyttä ja tekisi kohteista vaikeasti havaittavia.

## Toimenpiteet

| Havainto ja merkitys | Toimenpide ja järjestys | Vastuu ja työmäärä | Onnistumiskriteeri ja tarkistustapa |
| :--- | :--- | :--- | :--- |
| **1. Historiadatan puute (Prioriteetti 1):**<br>Palautteen mukaan käyttäjät haluaisivat tutkia myös menneiden päivien asteroidiohituksia ja maapallokuvia pelkän nykyhetken sijaan. | 1. Lisätään HUD-paneeliin päivämäärävalitsin (`<input type="date">`), jonka oletusarvo ja yläraja (`max`) on nykyinen päivä.<br>2. Muokataan `app.js`-tiedoston `fetch`-kutsut hakemaan valitun päivän data NeoWs- ja EPIC-rajapinnoista.<br>3. Lukitaan asteroidien sijainnit kerran per valittu päivämäärä ja päivitetään HUD-aikaleimat. | **[Aleksios Tuovinen]** (`@aleksiost`)<br><br>**Arvio: 3,5 h**<br>(UI-komponentti 0,5 h, API-logiikka 2,0 h, testaus 1,0 h) | **Kriteeri:** Valitsemalla menneen päivämäärän ja painamalla *Scan* näkymään latautuvat kyseisen päivän EPIC-kuva ja asteroidit oikeilla aikaleimoilla.<br>**Tarkistus:** Testataan normaali mennyt päivämäärä (esim. `2025-10-15`), rajatapaus (tulevaisuuden päivämäärä estetty) sekä päivä, jolta EPIC-kuvaa ei ole saatavilla (selkeä virheilmoitus ilman kaatumista). |
| **2. API-kyselyrajojen täyttyminen historiavalinnoissa (Prioriteetti 2):**<br>Useiden eri päivämäärien selaaminen kuluttaa NASA:n `DEMO_KEY`-rajan (30 pyyntöä/h) nopeasti loppuun. | 1. Rakennetaan `app.js`:ään välimuistikerros (`sessionStorage`), joka tallentaa haetut JSON-vastaukset päivämääräavaimella.<br>2. Tarkistetaan välimuisti ennen uutta verkkopyyntöä.<br>3. Lisätään HTTP 429 -virhekoodille selkeä suomenkielinen ilmoitus kyselyrajan täyttymisestä. | **[Aleksios Tuovinen]** (`@aleksiost`)<br><br>**Arvio: 2,0 h**<br>(Välimuistilogiikka 1,0 h, virheenkäsittely ja testaus 1,0 h) | **Kriteeri:** Jo kertaalleen haetun päivämäärän avaaminen uudelleen ei tee uusia verkkopyyntöjä, ja rajan ylittyessä sovellus antaa ymmärrettävän ilmoituksen.<br>**Tarkistus:** Varmistetaan selaimen kehitystyökalujen (*Network*-välilehti) kautta, ettei uusia `api.nasa.gov`-kutsuja lähde välimuistissa olevalle päivälle. |
