[![CI](https://github.com/OP2-Syntax/Kalenteri/actions/workflows/ci.yml/badge.svg)](https://github.com/OP2-Syntax/Kalenteri/actions/workflows/ci.yml)
# KALENTERI

## Syntax

### Jäsenet:
- Joel Regner [JoelRegner](https://github.com/JoelRegner)
- Markus Ovaska [Markus-Ovaska](https://github.com/Markus-Ovaska)
- Andrey Khoroshev [AndreyKhoroshev](https://github.com/AndreyKhoroshev)
- Teemu Romppanen [teemarom](https://github.com/teemarom)
- Anton Mattila [antonmattila](https://github.com/antonmattila)

## Backlog
[Link to Backlog](https://github.com/orgs/OP2-Syntax/projects/1)

## Kalenterisovellus
Kalenteri on verkkosovellus omien menojen suunnitteluun ja yhteisten aikataulujen sopimiseen, jossa voi hallita tapahtumia, lisätä kavereita, perustaa ryhmiä ja kutsua muita mukaan. Se ratkaisee ongelman, jossa yhteisen ajan löytäminen usealle ihmiselle on työlästä ja vastaukset hajaantuvat eri viesteihin: tapahtumalle ehdotetaan useita aikavaihtoehtoja, osallistujat äänestävät, ja eniten ääniä saanut aika valitaan tapahtuman ajaksi. Sovellus on tarkoitettu kaikille, jotka haluavat parantaa aikatauluttamistaan ja sopia menoista helpommin kavereiden tai ryhmien kanssa.

## Linkit
- [Frontend](https://kalenteri-calendar-app-frontend.2.rahtiapp.fi/)
- [Backend](https://kalenteri-calendar-app-backend.2.rahtiapp.fi/)
- [Swagger Documentation](https://kalenteri-calendar-app-backend.2.rahtiapp.fi/swagger-ui/index.html)


## Projektin toiminnallisuudet
- Rekisteröityminen ja kirjautuminen (käyttäjätunnus + salasana tai Google)
- Tapahtumien lisäys, muokkaus ja poisto
- Kaverit: haku, kaveripyynnöt, hyväksyntä ja poisto
- Ryhmät: luonti, liittyminen kutsukoodilla, kaverien kutsuminen ja jäsenten hallinta
- Jaetut tapahtumat: osallistujien lisäys ja poisto
- Ajan äänestys: tapahtuman luoja asettaa aikavaihtoehdot, osallistujat äänestävät, eniten ääniä saanut valitaan
- Ilmoitukset kaveripyynnöistä ja ryhmäkutsuista
- Vaalea ja tumma teema

## Käytetyt teknologiat
- Spring Boot
- Spring Security + JWT
- React
- Material UI
- MySQL
- H2 (testit)
- Rahti pilvipalvelu

## Sovelluksen käynnistys paikallisesti

Sovellus koostuu kahdesta osasta: Spring Boot -backend (`calendar-backend`) ja React-frontend (`calendar-frontend`). Käynnistä ensin tietokanta ja backend, sitten frontend.

### Vaatimukset

- Java 25 (JDK)
- Node.js 22 ja npm
- MySQL 8 (tai Docker, jos ajat MySQL:n kontissa)

### 1. Tietokanta (MySQL)

Luo tietokanta `calendar_db`:

```sql
CREATE DATABASE calendar_db;
```

Backend käyttää oletuksena näitä asetuksia (`application.properties`):

| Muuttuja      | Oletusarvo                                  |
|---------------|---------------------------------------------|
| `DB_URL`      | `jdbc:mysql://localhost:3306/calendar_db`   |
| `DB_USER`     | `root`                                      |
| `DB_PASSWORD` | `root123`                                   |
| `JWT_SECRET`  | kehitysarvo (vaihda tuotannossa)            |

Jos MySQL-asetuksesi poikkeavat näistä, aseta ympäristömuuttujat ennen backendin käynnistystä. Taulut luodaan automaattisesti (`ddl-auto=update`).

### 2. Backend

```bash
cd calendar-backend
./mvnw spring-boot:run
```
Windowsissa: `mvnw.cmd spring-boot:run`

Backend käynnistyy osoitteeseen http://localhost:8080.

### 3. Frontend

Toisessa terminaalissa:

```bash
cd calendar-frontend
npm install
npm run dev
```

Frontend käynnistyy osoitteeseen http://localhost:5173. Se käyttää backendina osoitetta `http://localhost:8080`.

## Testit
Backendissä on automatisoituja testejä (JUnit 5, Spring Boot Test, MockMvc, H2-testitietokanta):
- **JwtUtilTest**: JWT-tokenin luonnin ja validoinnin yksikkötestit
- **ApiIntegrationTest**: rekisteröitymisen, kirjautumisen ja tapahtumien REST-endpointtien integraatiotestit
- **CalendarApplicationTests**: tarkistaa, että sovelluksen konteksti käynnistyy

Backend-testit ajetaan komentoriviltä backend-kansiossa:
```
cd calendar-backend
./mvnw test
```
Windowsissa: `.\mvnw.cmd test`

Testit käyttävät muistissa toimivaa H2-tietokantaa, joten MySQL:ää ei tarvita.

Frontendissä on automatisoituja testejä (Vitest, React Testing Library ja jsdom):
- **App.test.tsx**: kirjautumis- ja kalenterinäkymän näyttäminen, uloskirjautuminen sekä teeman vaihto
- **authApi.test.ts**: kirjautumis- ja rekisteröintipyyntöjen sisältö, virhetilanteet ja tokenin tallennus
- **LoginForm.test.tsx**: kirjautuminen ja rekisteröityminen lomakkeella sekä onnistumis- ja virhetilanteet
- **AddEventForm.test.tsx**: tapahtuman lisäys, pakolliset kentät, peruutus ja tallennusvirhe
- **Calendar.test.tsx**: tapahtumien lataus, lisäys, muokkaus ja poisto sekä kalenterinäkymän ohjaimet
- **calendarApi.test.ts**: tapahtumien API-pyynnöt, datan muunnokset, Authorization-header ja virhetilanteet

Frontend-testit ajetaan komentoriviltä frontend-kansiossa:
```
cd calendar-frontend
npm install
npm test
```

Testejä voi ajaa myös jatkuvassa watch-tilassa komennolla `npm run test:watch`. Frontend-testit käyttävät mockattuja API-kutsuja, joten backend-palvelimen ei tarvitse olla käynnissä. Lisätietoja on [frontendin README-tiedostossa](./calendar-frontend/README.md).



## Tietokantakaavio
<img width="433" height="329" alt="image" src="https://github.com/user-attachments/assets/ecfb339a-5717-4c43-ac2a-6e7f0f1effa8" />

## Lisenssi
Kalenteri on lisensoitu [MIT-lisenssin mukaisesti](./LICENSE.md).
