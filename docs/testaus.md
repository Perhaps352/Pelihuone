# Testaus

Tämä tiedosto kertoo, millä aineistolla ja kellolla testit ja hyväksymiskriteerit ajetaan, kuka ajaa ne ja milloin. Testitasot ja pakolliset testit ovat `arkkitehtuuri.md`:n Testit-osiossa. Kriteerit ovat speceissä.

> **[TARKISTA]**-merkityt kohdat on päätelty `arkkitehtuuri.md`:stä. Vertaa ne `domain.md`:hen ja speceihin ja poista merkintä, kun arvo on varmistettu.

## Testiaineisto

Kaikilla testeillä ja speceillä on sama lähtötila. Specin Given kuvaa vain poikkeaman tästä.

**Kiinteä "nyt": keskiviikko 11.3.2026 klo 10.00 (Europe/Helsinki).** Kun spec puhuu torstaista, se tarkoittaa 12.3.2026:ta.

### Pelihuone ja asetukset

| Asia | Arvo |
|------|------|
| Pelihuone | E303 (ainoa) |
| Aukioloaika | joka päivä 7–21 |
| Poikkeusaukioloajat | ei yhtään |
| Varausasetukset | 30 min, 4 h, 60 pv, 24 h, 10 min, 15 min **[TARKISTA]** mikä arvo vastaa mitäkin asetusta `domain.md`:n Varausasetuksissa (esim. aikavälin askel 30 min, päiväkiintiö 4 h, varaus enintään 60 pv etukäteen) |

### Pelipisteet

| Tunnus | Alusta | Tila | Huom. |
|--------|--------|------|-------|
| PC-1 … PC-6 | PC | käytössä | parit PC-1+2, PC-3+4, PC-5+6 |
| PS5 **[TARKISTA tunnus]** | PS5 | käytössä | TV:llä |
| SWITCH **[TARKISTA tunnus]** | Switch | käytössä | TV:llä tai käsikonsolina (sääntö 17) |

### Käyttäjät

| Tunnus | Rooli | Näyttönimi | Huom. |
|--------|-------|------------|-------|
| 123 | opiskelija **[TARKISTA]** | Opiskelija 123 | ei varauksia |
| 456 | opiskelija **[TARKISTA]** | Opiskelija 456 | ei varauksia |
| 900 | henkilökunta / pääkäyttäjä **[TARKISTA]** | Henkilökunta 900 | ensimmäinen pääkäyttäjä konfiguraatiosta |

Lähtötilassa ei ole varauksia, tapahtumia eikä estoja.

### Miten aineisto syntyy kullakin tasolla

| Taso | Miten |
|------|-------|
| Domain | `new` ja tehdasmetodit testin sisällä. `now` annetaan parametrina. Ei yhteistä tilaa. |
| Application | `Fakes/Testiaineisto.cs` rakentaa yllä olevan lähtötilan `InMemory*Repository`-fakeihin. `FixedClock` on 11.3.2026 klo 10.00. |
| API | Jokainen testiluokka saa oman SQLite-tiedoston. Lähtötila luodaan API:n omilla reiteillä (pääkäyttäjä 900 luo pisteet ja asetukset, käyttäjät kirjautuvat koodilla). **Ei seed-dataa**, koska käynnistys ei lisää demodataa. Ensimmäinen pääkäyttäjä tulee testin konfiguraatiosta. |

## Kiinteä kello ajossa

Testeissä kello on `FixedClock`. Käynnissä olevaan ohjelmaan ihminen asettaa kellon näin:

1. **Vain kehitysympäristössä** (`ASPNETCORE_ENVIRONMENT=Development`) `Program.cs` rekisteröi `IClock`-toteutukseksi `AdjustableClock`in, jos `appsettings.Development.json`:ssa on `"Kello": { "Nyt": "2026-03-11T10:00:00+02:00" }`. Muuten käytössä on `SystemClock`.
2. Kelloa siirretään ajon aikana reitillä `PUT /dev/kello` (runko: `{ "nyt": "2026-03-12T14:05:00+02:00" }`). Reitti rekisteröidään vain kehitysympäristössä, eikä se ole osa `api/v1`:tä.
3. Tuotanto ei lue `Kello`-asetusta, eikä `/dev/kello`-reittiä ole siellä olemassa. Tämän todistaa API-testi, joka ajaa tuotantoympäristössä ja saa reitistä vastauksen 404.

**Kirjautumiskoodi kehitysympäristössä:** koodia ei saa kirjoittaa lokiin (kielto 8). Kehitysympäristössä `IEmailSender`-toteutus on `DevFileEmailSender`, joka kirjoittaa viestin tiedostoon `.dev/sahkopostit.txt` (`.gitignore`ssa). Ihminen lukee koodin sieltä. API-testeissä toteutus on `RecordingEmailSender`, josta testi lukee koodin.

> `AdjustableClock`, `DevFileEmailSender` ja `/dev/kello` pitää lisätä `arkkitehtuuri.md`:n kansiopuuhun ja `rajapinta.md`:hen kehitysympäristön reittinä.

## Hyväksymiskriteerien ajo

**Automaattisesti:**

```
dotnet test --filter "FullyQualifiedName~Spec001"
```

Odotettu tuloste: `Passed!`, testit kriteerinumeron järjestyksessä (`Spec001VaraaPelipisteTests.Kriteeri01_...`), ja (!)-säännön kriteerit näkyvät `Skipped`-riveinä syineen.

**Käsin:** `tests/http/spec-001.http` (VS Coden REST Client tai Visual Studion .http-tuki). Siinä on yksi pyyntö per kriteeri, ja otsikkona on kriteerin numero:

```http
@api = http://localhost:5080/api/v1
@istunto = <kirjautumisen vastauksesta>

### Kriteeri 2: toinen varaus samalle pisteelle samalle välille hylätään
POST {{api}}/varaukset
Authorization: Bearer {{istunto}}
Content-Type: application/json

{ "pelipiste": "PC-4", "alku": "2026-03-12T14:00:00+02:00", "loppu": "2026-03-12T16:00:00+02:00" }

# Odotettu: 409, syy "paallekkainen-varaus"
```

**[TARKISTA]** reitti, kenttien nimet ja istunnon otsake `rajapinta.md`:stä. Esimerkki näyttää vain muodon.

**Specien ajojärjestys käsin:** ensin kirjautuminen ja pelihuoneen asetukset, koska ne luovat lähtötilan. Sen jälkeen varaukset ja lopuksi tapahtumat, koska tapahtuma peruu varauksia. **[TARKISTA specien numerot.]** Automaattisissa testeissä järjestyksellä ei ole väliä, koska jokainen testiluokka aloittaa omasta tietokannastaan.

**Mihin tulos kirjataan:** askeleen tulos johtajan lopetusviestiin ja PR:n kuvaukseen (`versiohallinta.md`), koeajon tulos `havainnot.md`:n Koeajo-osioon.

## Kattavuusmatriisi

Katselmoijan tarkistuslista: jokaisella säännöllä on hylkäystesti Paikan tasolla. Säännön nimi ja Paikka tulevat `domain.md`:stä.

| Sääntö | Mitä | Taso (Paikka) | Specit | Hylkäystesti |
|--------|------|---------------|--------|--------------|
| 1 | Aikavälin muoto (esim. 14.10 ei kelpaa) | Domain: `TimeSlot` | 001 | `TimeSlot.Create` 14.10 → hylkäys |
| 2 | Varaus aukioloaikana | Domain: `GameRoom` | 001, 008 | alku klo 6.30 → hylkäys |
| 3 | **[TARKISTA]** | Domain: `Booking` | 001 | |
| 4 | **[TARKISTA]** | Domain: `Booking` | 001 | |
| 5 | **[TARKISTA]** | Domain | 001 | |
| 6 | **[TARKISTA]** (esim. piste pois käytöstä) | Domain: `GamingStation` | 001 | |
| 7 | **[TARKISTA]** | Domain: `GamingStation` | 001 | |
| 8 | **[TARKISTA]** | | | |
| 9 | Peru vain ennen alkua | Domain: `Booking.Cancel` | 001 | kello alun yli → `Cancel` hylkää |
| 10 (!) | Check-in ja raukeaminen | Domain: `Booking` | 003 **[TARKISTA]** | ohitettu: odottaa vahvistusta |
| 11 (!) | Lopetus etuajassa | Domain: `Booking` | 003 **[TARKISTA]** | ohitettu: odottaa vahvistusta |
| 12 | **[TARKISTA]** (asetusten johdonmukaisuus?) | Domain | 008 | |
| 13 | **[TARKISTA]** | Domain | | |
| 14 | Päällekkäinen varaus samalle pisteelle | Application: `BookStation` | 001 | PC-4 14–16 kahdesti → 409 |
| 15 | Ei varausta tapahtuman aikana | Application: `BookStation` | 001, 002 | varaus tapahtuman sisään → hylkäys |
| 16 | Päiväkiintiö unionina (osa (!)) | Application: `BookStation` | 001 | 5. tunti samalle päivälle → hylkäys |
| 17 | PS5 ja Switch TV:llä eivät samaan aikaan | Application: `BookStation` | 001 | Switch TV:llä PS5:n aikana → hylkäys |
| 18 | **[TARKISTA]** | Application | | |
| 19 | Estetty ei voi varata | Application: `BookStation` | 001 | estetty 456 varaa → hylkäys |
| 20–25 | **[TARKISTA]** (roolit, kirjautuminen, asetukset) | Application | 005, 008 | |

Lisäksi `arkkitehtuuri.md`:n pakolliset erikoistestit: rinnakkaisuus (spec 001, Tehtävät 6), tietosuoja (spec 001 kriteeri 50, spec 005 kriteeri 41), kello, arkkitehtuuri ja asetukset (spec 008 kriteeri 22).

## Milloin ja kuka

| Milloin | Kuka | Ajaa | Tulos menee |
|---------|------|------|-------------|
| Askeleen aikana | Työntekijä | Oman testiprojektinsa `dotnet test` | Palautus johtajalle |
| Ennen committia | Katselmoija | Lukee diffin kattavuusmatriisia ja kieltoja vasten | Löytölista johtajalle |
| Ennen committia | Johtaja | `dotnet build`, `dotnet format --verify-no-changes`, `dotnet test` | Commitin runko ja lopetusviesti |
| Ennen PR:n yhdistämistä `development`-haaraan | Ihminen | `dotnet test` itse ja specin `.http`-tiedosto kiinteällä kellolla | PR:n kommentti |
| Ennen yhdistämistä `master`-haaraan | Ihminen | Kaikkien julkaisuun kuuluvien specien `.http`-tiedostot alusta loppuun | Julkaisu-PR:n kuvaus |

## Mitä ei testata

- suorituskyky ja kuormitus
- oikea sähköpostin lähetys (SMTP-yhteys)
- selain ja käyttöliittymä (ei-tavoite)
- (!)-säännöt ennen asiakkaan vahvistusta: testit kirjoitetaan, mutta ne ohitetaan
- EF Coren ja SQLiten toiminta sinänsä, getterit ja setterit sekä DTO:n kenttien kopiointi erikseen
