# Domain — pelihuoneen varausjärjestelmä

Taktinen DDD-kuvaus: sanasto, käsitteet ja säännöt paikkoineen. Ei bounded contexteja eikä domain-eventtejä.

> **Luonnos.** Lähde-sarake kertoo, mistä sääntö on peräisin. **arkk** = `arkkitehtuuri.md` nimeää säännön suoraan. **OLETUS** = sääntö on päätelty `arkkitehtuuri.md`:n tiedosto- ja use case -nimistä, ja se pitää tarkistaa specejä 001–009 vasten. Kun sääntö on varmistettu, poista sarake.

## Sanasto

Asiakkaan sanat. Sama sana koodissa: Koodissa-sarake on ainoa sallittu vastine.

| Sana | Koodissa | Yksi lause |
|------|----------|------------|
| Pelihuone | `GameRoom` | Huone E303, jolla on pelipisteet, aukioloajat ja varausasetukset. Tässä versiossa niitä on yksi. |
| Pelipiste | `GamingStation` | Yksi varattava laite, jolla on tunnus (`PC-1` … `PC-6`, PS5, Switch), alusta ja tila. |
| Alusta | `Platform` | PC, PS5 tai Switch. |
| Pisteen tila | `StationStatus` | Käytössä tai pois käytöstä. Pois käytöstä olevaa pistettä ei voi varata. |
| Sijainti | `Position` | Pisteen paikka huoneessa ja sen naapurit (parit PC-1+2, PC-3+4, PC-5+6). |
| Varaus | `Booking` | Yhden käyttäjän oikeus yhteen pelipisteeseen yhdellä aikavälillä. |
| Aikaväli | `TimeSlot` | Varauksen alku ja loppu. Loppuhetki ei kuulu väliin (14–16 ja 16–18 eivät mene päällekkäin). |
| Tapahtuma | `RoomEvent` | Henkilökunnan järjestämä koko huoneen varaus, esim. turnaus. Ei koskaan `Event`. |
| Aukioloaika | `OpeningHours` | Viikonpäiväkohtaiset kellonajat, joiden sisällä varaus on. |
| Poikkeusaukiolo | `OpeningException` | Yksittäisen päivän muutettu aukiolo tai sulkeminen. |
| Varausasetukset | `BookingPolicy` | Säännöissä käytetyt raja-arvot (ks. alla). Pääkäyttäjä muuttaa niitä ilman koodimuutosta. |
| Käyttäjä | `User` | Opiskelija tai henkilökunta. Näkyy tunnuksena ja näyttönimenä, ei koskaan sähköpostina. |
| Rooli | `Role` | Opiskelija, henkilökunta tai pääkäyttäjä. |
| Kirjautumiskoodi | `LoginCode` | Sähköpostiin lähetetty kertakäyttöinen koodi. Tallennetaan vain tiivisteenä. |
| Istunto | `DeviceSession` | Kirjautumisen tulos: satunnainen tunniste, jolla on vanhenemisaika. |
| Esto | `Suspension` | Määräaikainen kielto varata. |
| Huoneen säännöt | `RoomGuidelines` | Teksti, jonka käyttäjä hyväksyy ennen ensimmäistä varausta. |
| Vapaana nyt / tänään | `GetAvailabilityNow` / `ForDay` | Laskettu näkymä, ei tallennettu olio (ks. Lasketut näkymät). |
| Käytetty aika | `GetUsedTime` | Käyttäjän päivän varausaika unionina, laskettu. |

Valinta: asiakas puhuu sekä koneesta että pelipisteestä. Pelipiste valittiin, koska se kattaa myös konsolit.

## Käsitteet

Kentät sanoina.

- **Pelihuone:** nimi, aukioloajat, poikkeusaukiolot, varausasetukset, pelipisteet.
- **Pelipiste:** tunnus, alusta, tila, sijainti ja naapurit.
- **Varaus:** pelipiste, varaaja, aikaväli, tila (`Active`, `CheckedIn`, `Cancelled`), Switchillä käyttötapa (TV tai käsikonsoli), peruutuksen syy ja perujan tunnus (jos peruttu).
- **Tapahtuma:** nimi, järjestäjä, aikaväli, tila (voimassa tai peruttu).
- **Käyttäjä:** tunnus, sähköposti (ei koskaan vastauksessa), näyttönimi, rooli, säännöt hyväksytty (hetki tai puuttuu).
- **Esto:** käyttäjä, alku, loppu, syy, asettaja.

### Varausasetukset (oletusarvot `appsettings.json`:ssa, kielto 9)

| Asetus | Oletus | Lähde |
|--------|--------|-------|
| Aikavälin askel | 30 min | arkk |
| Päiväkiintiö opiskelijalle | 4 h | arkk ("ei viidettä tuntia samalle päivälle") |
| Kuinka pitkälle etukäteen saa varata | 60 pv | OLETUS |
| Istunnon voimassaolo | 24 h | OLETUS |
| Kirjautumiskoodin voimassaolo | 10 min | OLETUS |
| Check-in-armoaika alun jälkeen | 15 min | OLETUS (!) |
| Aukioloaika | 7–21 | arkk |

## Invariantit

Paikan ratkaisee kysymys, mitä tietoa tarkistus tarvitsee. Yhden olion oma data → entiteetti tai arvo. Haku tai toinen olio → use case.

### Domain (1–13)

| # | Sääntö | Paikka | Miksi juuri siinä | Lähde |
|---|--------|--------|-------------------|-------|
| 1 | Aikavälin alku on ennen loppua, ja molemmat osuvat askeleen ruudukkoon (14.10 ei kelpaa) | `TimeSlot.Create` (arvo) | Kaksi hetkeä, joilla on yhteinen sääntö. Virheellistä aikaväliä ei voi luoda. | arkk |
| 2 | Varaus on kokonaan aukioloajan sisällä, poikkeusaukiolo huomioiden | `GameRoom.IsOpen` | Aukioloajat ovat pelihuoneen omaa dataa. | arkk |
| 3 | Varauksen kesto on vähintään yksi askel ja enintään päiväkiintiön verran | `Booking.Create` | Kesto ja asetukset annetaan parametrina. | arkk (numero), OLETUS (sisältö) |
| 4 | Varaus alkaa tulevaisuudessa ja enintään 60 pv päästä | `Booking.Create` | Tarvitsee vain `now`-parametrin ja asetuksen. | arkk (numero), OLETUS (sisältö) |
| 5 | Varaajalla on näyttönimi, ja hän on hyväksynyt huoneen säännöt | `User` | Käyttäjän omaa dataa. | OLETUS (`SetDisplayName`, `AcceptGuidelines`) |
| 6 | Pois käytöstä olevaa pistettä ei voi varata | `GamingStation.CanBook` | Pisteen tila on sen omaa dataa. | arkk (numero), OLETUS (sisältö) |
| 7 | Switchin varauksessa on käyttötapa (TV tai käsikonsoli), muilla alustoilla ei | `GamingStation.CanBook` | Alusta on pisteen omaa dataa. | arkk (numero), OLETUS (sisältö) |
| 8 | Varausasetukset ja aukioloajat ovat johdonmukaisia (esim. alku ennen loppua, kiintiö jaollinen askeleella) | `BookingPolicy`, `OpeningHours` (arvot) | Virheellistä asetusta ei voi tallentaa. | arkk ("asetusten johdonmukaisuus"), OLETUS (numero) |
| 9 | Varauksen voi perua vain ennen sen alkua, perui sen kuka tahansa | `Booking.Cancel` | Alku ja tila ovat varauksen omaa dataa, `now` annetaan parametrina. | arkk |
| 10 (!) | Check-in onnistuu vain ikkunassa. Varaus raukeaa, jos check-iniä ei tehdä armoajan kuluessa. | `Booking.CheckIn`, `Booking.StatusAt(now)` | Varauksen omaa dataa. Raukeaminen lasketaan, sitä ei tallenneta. | arkk |
| 11 (!) | Varauksen voi lopettaa etuajassa vain check-in-tilassa ja ennen loppua | `Booking.EndEarly` | Varauksen omaa dataa. | arkk |
| 12 | Varausta voi siirtää tai jatkaa vain ennen sen alkua, ja uusi aikaväli täyttää säännöt 1–4 | `Booking.Move`, `Booking.Extend` | Varauksen omaa dataa. | OLETUS (spec 004) |
| 13 | Kirjautumiskoodi on kertakäyttöinen ja voimassa vain asetuksen ajan. Istunto vanhenee asetuksen ajan jälkeen. | `LoginCode`, `DeviceSession` | Käytetty-merkintä ja vanhenemishetki ovat olion omaa dataa. | OLETUS (spec 005) |

### Use case (14–25)

| # | Sääntö | Paikka | Miksi juuri siinä | Lähde |
|---|--------|--------|-------------------|-------|
| 14 | Samaa pelipistettä ei voi varata kahdelle päällekkäiselle aikavälille | `BookStation`, `MoveBooking`, `ExtendBooking` | Vaatii haun pisteen muista voimassa olevista varauksista. Uniikki-indeksi on vain varmistus (ADR 0002). | arkk |
| 15 | Tapahtuman aikana ei ole yksittäisvarauksia. Tapahtuman luonti peruu alkamattomat varaukset (syy: tapahtuma) ja palauttaa ne listana. | `BookStation`, `OrganizeRoomEvent` | Vaatii haun tapahtumista tai varauksista (ADR 0001). | arkk |
| 16 | Opiskelijan päivän varausaika on enintään päiväkiintiö. Päällekkäiset varaukset lasketaan unionina. (!) Lasketaanko rauennut ja etuajassa lopetettu aika kulutukseksi? | `BookStation`, `GetUsedTime` | Vaatii haun käyttäjän päivän varauksista. | arkk |
| 17 | PS5 ja Switch TV:llä eivät ole varattuina samaan aikaan. Switch käsikonsolina voi olla. | `BookStation` | Vaatii haun toisen pisteen varauksista. | arkk |
| 18 | Tapahtumat eivät mene päällekkäin | `OrganizeRoomEvent` | Vaatii haun tapahtumista. | OLETUS |
| 19 | Estetty käyttäjä ei voi varata eston aikana | `BookStation` | Vaatii haun estoista. | arkk |
| 20 | Kirjautumiskoodin saa vain sallitun verkkotunnuksen sähköpostiin | `RequestLoginCode` | Sallitut verkkotunnukset ovat järjestelmäasetuksissa (`SetAllowedDomains`). | OLETUS |
| 21 | Tapahtuman voi järjestää ja perua vain henkilökunta tai pääkäyttäjä | `OrganizeRoomEvent`, `CancelRoomEvent` | Vaatii kutsujan roolin (`ICurrentUser`). | Tilaus, OLETUS (numero) |
| 22 | Varauksen voi perua, siirtää tai jatkaa varaaja itse. Pääkäyttäjä voi perua kenen tahansa varauksen. | `CancelBooking`, `MoveBooking`, `ExtendBooking` | Vaatii kutsujan ja varauksen vertailun. | arkk (syy "admin"), OLETUS (numero) |
| 23 | Pelipisteitä, asetuksia, estoja ja rooleja hallitsee vain pääkäyttäjä. Viimeistä pääkäyttäjää ei voi poistaa. | `Rooms/`, `Settings/`, `Access/` | Vaatii roolin ja haun pääkäyttäjistä. | OLETUS |
| 24 | Kun piste merkitään pois käytöstä tai poistetaan, sen alkamattomat varaukset perutaan ja palautetaan listana | `SetStationStatus`, `RemoveStation` | Vaatii haun pisteen varauksista. | OLETUS |
| 25 | Esto peruu estetyn käyttäjän alkamattomat varaukset eston ajalta (syy: esto) | `Suspend` | Vaatii haun käyttäjän varauksista. | arkk (syy "esto"), OLETUS (numero) |

(!)-merkittyjä sääntöjä (10, 11 ja 16:n kulutusosa) ei toteuteta ennen asiakkaan vahvistusta (kielto 11). Niiden testit kirjoitetaan, mutta ne ohitetaan.

## Arvo vai luku

- **Aikaväli on arvo**: kaksi hetkeä, joilla on yhteinen sääntö (1), eikä omaa identiteettiä.
- **Aukioloaika ja varausasetukset ovat arvoja**: niillä on johdonmukaisuussääntö (8), ja ne vaihdetaan kokonaan, ei kenttä kerrallaan.
- **Sähköposti on arvo**: sillä on muotosääntö, ja sitä ei koskaan palauteta (kielto 8).
- **Pelipisteen tunnus jää merkkijonoksi** (`"PC-1"`): se on asiakkaan sana, jolla ei ole omaa sääntöä.
- **Hetket ovat `DateTimeOffset` (UTC), kellonajat `TimeOnly` ja kestot `TimeSpan`.** Kesäaika ei siksi siirrä varauksia: aukioloaika on paikallinen kellonaika, varaus on hetki.

## Lasketut näkymät

**Vapaana nyt / tänään**, **käytetty aika** ja **rauennut tai päättynyt tila** lasketaan joka kysymyksellä varauksista, tapahtumista, pisteiden tiloista ja `now`-hetkestä. Niitä ei tallenneta (kielto 6). Tallennettu kopio voi erota lähteestään, laskettu ei, ja kun asetus muuttuu, näkymä korjaantuu ilman uudelleenlaskentaa. Sama syy kuin LeagueHubin sarjataulukolla.

## Käyttäytymiset

| Tekeminen | Kuka aloittaa | Sitovat säännöt | Mitä se ei tee |
|-----------|---------------|-----------------|----------------|
| Varaa pelipiste | Opiskelija, henkilökunta | 1–7, 14–17, 19 | Ei lähetä ilmoitusta. Ei varaa naapuria automaattisesti. |
| Peru varaus | Varaaja, pääkäyttäjä | 9, 22 | Ei poista varausta: tila muuttuu peruutetuksi, syy tallennetaan. |
| Siirrä tai jatka varausta | Varaaja | 12, 14–17, 22 | Ei vaihda pistettä toiseen alustaan. |
| Check-in / lopeta etuajassa (!) | Varaaja | 10, 11 | Ei ajastinta: raukeaminen lasketaan. |
| Katso vapaat nyt / tänään | Kuka tahansa, myös kirjautumaton | — | Ei näytä varaajien nimiä kirjautumattomalle. |
| Järjestä tapahtuma | Henkilökunta | 1, 2, 15, 18, 21 | Ei ilmoita peruttujen varausten varaajille: palauttaa listan. |
| Kirjaudu | Kuka tahansa sallitulla sähköpostilla | 13, 20 | Ei palauta koodia eikä sähköpostia. |
| Estä käyttäjä | Pääkäyttäjä | 23, 25 | Ei automaattista jäähyä. |
| Hallitse pisteitä ja asetuksia | Pääkäyttäjä | 8, 23, 24 | Ei muuta vanhoja varauksia, kun asetus muuttuu. |

## Yksi päätös

"Peru vain ennen alkua" (9) on Varauksessa, koska alku ja tila ovat varauksen omaa dataa. Mikään reitti, oli se varaajan, pääkäyttäjän tai tapahtuman, ei siksi pääse perumaan alkanutta varausta. "Ei päällekkäistä varausta" (14) on use casessa, koska yksi varaus ei tiedä muista. Tarkistus tarvitsee haun, ja se tehdään samassa transaktiossa tallennuksen kanssa. Jos molemmat olisivat controllerissa, seuraava reitti (siirrä, jatka) unohtaisi ne.
