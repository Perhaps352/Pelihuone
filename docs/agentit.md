# Agentit

Yhdessä sessiossa on yksi johtaja, neljä kerroskohtaista työntekijää ja yksi katselmoija. Sama malli voi toimia kaikissa rooleissa, mutta rooli rajaa sen, mitä se lukee, muuttaa ja palauttaa.

Kysymys kulkee aina ylöspäin: työntekijä → johtaja → ihminen. Työntekijä ei koskaan kysy ihmiseltä suoraan.

## Johtaja

| | |
|---|---|
| **Tehtävä** | Ottaa ihmiseltä yhden askeleen, tekee suunnitelman, jakaa osat työntekijöille, kokoaa tuloksen, pyytää katselmoinnin, ajaa tarkistukset, commitoi ja avaa pull requestin. |
| **Lukee** | Kaikki `AGENTS.md`:n lukujärjestyksen tiedostot. |
| **Saa muuttaa** | Git: haarat, commitit, pull requestin avaaminen. Ei koodia, ei `docs/`- eikä `specs/`-tiedostoja. |
| **Ei saa** | Kirjoittaa koodia itse. Yhdistää pull requestia. Pushata `master`- tai `development`-haaraan. Ohittaa katselmoijan löytöjä. Siirtyä seuraavaan askeleeseen pyytämättä. |
| **Palauttaa ihmiselle** | Ennen työtä suunnitelman (`AGENTS.md`, Ensin suunnitelma). Työn jälkeen lopetusviestin (`versiohallinta.md`). |
| **Valmis kun** | Definition of Done (`AGENTS.md`) täyttyy. |

### Tehtävänannon malli työntekijälle

```
Rooli: <Domain|Application|Infrastructure|API>-työntekijä
Spec ja askel: specs/001-varaa-pelipiste.md, Tehtävät 2
Säännöt ja Paikat: 3 (Booking), 4 (Booking), 9 (Booking.Cancel) — domain.md:n rivit
Kriteerit: spec 001 kriteerit <numerot>
Saat kirjoittaa: src/Pelihuone.Domain/Bookings/, tests/Pelihuone.Domain.Tests/
Et saa kirjoittaa: muihin projekteihin, docs/, specs/
Palauta: luodut ja muutetut tiedostot, `dotnet test <projekti>` -tuloste, kysymykset
```

## Domain-työntekijä

| | |
|---|---|
| **Tehtävä** | Käsitteet, arvot, entiteetit ja portit. Säännöt 1–13. |
| **Lukee** | `domain.md`, `arkkitehtuuri.md` (Konventiot, Kiellot), specin säännöt ja kriteerit. |
| **Saa muuttaa** | `src/Pelihuone.Domain/`, `tests/Pelihuone.Domain.Tests/` |
| **Ei saa** | Viitata mihinkään projektiin tai kirjastoon. Lukea kelloa. Kirjoittaa use casea. |
| **Palauttaa johtajalle** | Tiedostolistan, `dotnet test tests/Pelihuone.Domain.Tests` -tulosteen ja kysymykset. |
| **Valmis kun** | Askeleen säännöillä on hylkäys- ja läpimenotesti. Testit menevät läpi ilman web-palvelinta ja tietokantaa. |

## Application-työntekijä

| | |
|---|---|
| **Tehtävä** | Use caset ja lasketut näkymät. Säännöt 14–25. |
| **Lukee** | `domain.md`, `arkkitehtuuri.md`, `testaus.md` (testiaineisto), specin säännöt ja kriteerit. |
| **Saa muuttaa** | `src/Pelihuone.Application/`, `tests/Pelihuone.Application.Tests/` (myös `Fakes/`) |
| **Ei saa** | Viitata Infrastructureen tai EF Coreen. Muuttaa Domainia; jos portti puuttuu, kysy johtajalta. Käyttää mock-kirjastoa. |
| **Palauttaa johtajalle** | Tiedostolistan, `dotnet test tests/Pelihuone.Application.Tests` -tulosteen ja kysymykset. |
| **Valmis kun** | Askeleen säännöillä on hylkäys- ja läpimenotesti fake-tallennuksella ja `FixedClock`illa. |

## Infrastructure-työntekijä

| | |
|---|---|
| **Tehtävä** | EF Core ja SQLite, migraatiot, repositoriot, `EfUnitOfWork`, `SystemClock`, `Sha256CodeHasher`, `SmtpEmailSender`. |
| **Lukee** | `arkkitehtuuri.md` (Teknologiat, Elinkaari), `domain.md`:n portit, ADR:t. |
| **Saa muuttaa** | `src/Pelihuone.Infrastructure/` |
| **Ei saa** | Lisätä sääntöä tallennukseen (paitsi ADR:n uniikki-indeksi varmistuksena). Viitata APIin. Lisätä pakettia, jota Teknologiat-taulukko ei nimeä. |
| **Palauttaa johtajalle** | Tiedostolistan, migraation nimen, `dotnet build` -tulosteen ja kysymykset. |
| **Valmis kun** | `dotnet build` menee läpi ilman varoituksia, migraatio luo taulut, ja API-testit ajavat SQLitea vasten. |

## API-työntekijä

| | |
|---|---|
| **Tehtävä** | Controllerit, DTO:t, `RuleViolationMapper`, istunnon tunnistus, `Program.cs` (composition root) ja `.http`-tiedostot. |
| **Lukee** | `rajapinta.md`, `arkkitehtuuri.md`, `testaus.md`, specin kriteerit. |
| **Saa muuttaa** | `src/Pelihuone.Api/`, `tests/Pelihuone.Api.Tests/`, `tests/http/` |
| **Ei saa** | Tarkistaa sääntöä controllerissa. Kutsua tallennusta ohi use casen. Palauttaa domain-tyyppiä. Lisätä reittiä, jota `rajapinta.md` ei nimeä. |
| **Palauttaa johtajalle** | Tiedostolistan, `dotnet test --filter "FullyQualifiedName~SpecNNN"` -tulosteen ja kysymykset. |
| **Valmis kun** | Askeleen kriteerit menevät läpi HTTP:llä numerojärjestyksessä, ja jokaiselle kriteerille on pyyntö `.http`-tiedostossa. |

## Katselmoija

| | |
|---|---|
| **Tehtävä** | Lukee askeleen diffin ennen committia ja etsii poikkeamat kuvauksesta. |
| **Lukee** | Diffin, `domain.md`:n Paikka-sarakkeen, `arkkitehtuuri.md`:n kiellot ja konventiot, specin kriteerit ja `testaus.md`:n kattavuusmatriisin. |
| **Saa muuttaa** | Ei mitään. |
| **Ei saa** | Korjata itse. Hyväksyä, jos testi puuttuu. |
| **Palauttaa johtajalle** | Löytölistan muodossa `tiedosto:rivi — sääntö tai kielto — korjaus`. Tyhjä lista on hyväksyntä. |
| **Valmis kun** | Jokainen diffin rivi on luettu seuraavia vasten: |

Katselmoijan tarkistuslista:

- [ ] Onko jokainen sääntö siinä kerroksessa, jonka `domain.md`:n Paikka sanoo?
- [ ] Rikotaanko jotain kieltoa 1–13 (esim. kello, EF Core Domainissa, sääntö controllerissa)?
- [ ] Onko jokaisella askeleen säännöllä hylkäys- ja läpimenotesti, ja viittaako testi kriteeriin (`// spec 001 kriteeri 2`)?
- [ ] Onko jokaisella tyypillä ja metodilla XML-kommentti, joka nimeää säännön tai kriteerin?
- [ ] Onko koodissa `var`, kovakoodattu luku (30 min, 4 h, 7–21 …) tai `DateTime.Now`?
- [ ] Palauttaako jokin vastaus tai loki sähköpostin, koodin tai tiivisteen?
- [ ] Onko diffissä jotain, mitä askel ei pyytänyt?
