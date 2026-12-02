<!-- Liitä tämä specs/001-varaa-pelipiste.md:n loppuun. Säännöt ja tasot on otettu arkkitehtuuri.md:n
     varaa-use casen kulusta. Tarkista kriteerinumerot omasta specistäsi ja täytä <kriteerit>-kohdat. -->

## Tehtävät

Askeleet tehdään yksi kerrallaan tässä järjestyksessä. Jokainen askel kuuluu yhdelle roolille (`docs/agentit.md`) ja on yksi commit. Tässä ei kerrota, miten askel toteutetaan, vaan mistä tiedetään, että se on valmis.

1. **Domain: arvot ja yhteiset tyypit**
   `TimeSlot`, `OpeningHours`, `OpeningException`, `BookingPolicy`, `Result`, `RuleViolation`, `IClock`.
   Säännöt 1 ja 2.
   **Valmis kun:** `dotnet test tests/Pelihuone.Domain.Tests` menee läpi. Säännöillä 1 ja 2 on hylkäys- ja läpimenotesti (esim. `TimeSlot.Create` 14.10 hylätään ja 14.00 hyväksytään), ja testit ajavat ilman web-palvelinta ja tietokantaa.

2. **Domain: entiteetit**
   `GameRoom`, `GamingStation`, `Booking`, `BookingStatus`, `CancellationReason`.
   Säännöt 3–7 ja 9. (!)-säännöille 10 ja 11 kirjoitetaan testit, jotka ohitetaan.
   **Valmis kun:**
   - Jokaisella säännöllä on hylkäys- ja läpimenotesti.
   - Kellotesti on olemassa: kun kello siirretään alun yli, `Cancel` hylkää (sääntö 9).
   - `dotnet test` näyttää säännöt 10 ja 11 nimettyinä `Skipped`-riveinä.
   - Kriteerit <numerot> on ajettu Domain-tasolla.

3. **Domain: portit ja arkkitehtuuritesti**
   `Ports/`-kansion rajapinnat, joita varaaminen ja peruminen tarvitsevat (`IBookingRepository`, `IRoomRepository`, `IRoomEventRepository`, `ISuspensionRepository`, `IUnitOfWork`).
   **Valmis kun:** `dotnet build` tulostaa `0 Warning(s)`, ja arkkitehtuuritesti todistaa, ettei Domain viittaa EF Coreen, ASP.NET Coreen eikä Applicationiin.

4. **Application: varaa pelipiste**
   `BookStation` ja fake-tallennukset (`Fakes/`). Säännöt 14, 15, 16, 17 ja 19.
   **Valmis kun:**
   - `dotnet test tests/Pelihuone.Application.Tests` menee läpi.
   - Jokaisella säännöllä on hylkäystesti `docs/testaus.md`:n testiaineistosta.
   - Kiintiötesti todistaa, että kaksi päällekkäistä varausta eri koneille kuluttaa vain yhteisen ajan.
   - Asetustesti todistaa, että sama pyyntö onnistuu asetuksilla A ja hylätään asetuksilla B.

5. **Infrastructure: tallennus ja kello**
   `PelihuoneDbContext`, ensimmäinen migraatio, repositoriot, `EfUnitOfWork` (transaktio), uniikki-indeksi (pelipiste, alku) voimassa oleville varauksille, `SystemClock`.
   **Valmis kun:** `dotnet build` menee läpi ilman varoituksia, migraatio luo taulut tyhjään SQLite-tiedostoon, eikä Domainissa eikä Applicationissa ole EF Coren nimeä.

6. **API: varausreitti ja rinnakkaisuus**
   `Program.cs` (composition root), `BookingsController` varaa-reitille, DTO:t, `RuleViolationMapper`.
   **Valmis kun:**
   - Kriteerit <varaamisen numerot> menevät läpi HTTP:llä numerojärjestyksessä.
   - Rinnakkaisuustesti menee läpi: kaksi samanaikaista varausta samalle pisteelle ja välille tuottaa yhden varauksen ja yhden 409-vastauksen.

7. **Application: peru ja saatavuus**
   `CancelBooking`, `GetAvailabilityNow`, `GetAvailabilityForDay`. Peruminen hyödyntää sääntöä 9 (Domain). Saatavuus lasketaan, eikä sitä tallenneta (kielto 6).
   **Valmis kun:** testit menevät läpi fakeilla, ja saatavuus muuttuu, kun `FixedClock`ia siirretään. Tallennettua saatavuutta ei ole.

8. **API: loput reitit ja tietosuoja**
   Peru-, vapaana nyt- ja vapaana tänään -reitit.
   **Valmis kun:**
   - `dotnet test --filter "FullyQualifiedName~Spec001"` ajaa kriteerit 1–50 järjestyksessä ilman virheitä. (!)-kriteerit näkyvät ohitettuina.
   - Tietosuojatesti todistaa, ettei yhdessäkään vastauksessa ole sähköpostia, koodia tai tiivistettä (kriteeri 50).
   - Kirjautumaton käyttäjä näkee vapaat pisteet, mutta ei nimiä.

9. **API: käsiajon tiedosto**
   `tests/http/spec-001.http`: yksi pyyntö per kriteeri kriteerin numerolla otsikoituna, ja odotettu vastaus kommenttina.
   **Valmis kun:** ihminen ajaa tiedoston `docs/testaus.md`:n tavalla (kiinteä kello kehitysympäristössä), ja jokainen vastaus vastaa kommenttia.

Askel, joka tarvitsee kahta kerrosta, jaetaan kahdeksi askeleeksi. Jos jokin askel ei mahdu yhteen rooliin, agentti pysähtyy ja kysyy.
