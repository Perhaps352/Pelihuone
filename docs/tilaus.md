# Tilaus

## Tilaus

> Opiskelijakunta ylläpitää kampuksen pelihuonetta. Siellä on pelitietokoneita ja konsoleita. Nyt varaukset tehdään Discord-kanavalla ja oven paperilapulla. Se ei toimi: sama kone on luvattu kahdelle, joku istuu koneella koko iltapäivän, ja turnauspäivänä tilassa on ihmisiä, jotka "varasivat koneen viime viikolla".
>
> Opiskelijan pitää pystyä varaamaan yksi pelipiste tietyksi ajaksi. Henkilökunnan pitää pystyä järjestämään tapahtuma, joka varaa koko tilan. Kenen tahansa pitää nähdä, mikä on vapaana juuri nyt ja tänään.
>
> Säännöt ovat ehdottomia: samaa pelipistettä ei saa kahdelle samaan aikaan, tapahtuman aikana ei ole yksittäisvarauksia, varaus on aukioloaikojen sisällä, varauksella on yläraja, ja varauksen voi perua vain ennen sen alkua.
>
> Sääntöjen ei pidä olla kiinni tallennustavassa. Ensi vuonna tila laajenee toiselle kampukselle, ja silloin katsotaan uudestaan, mihin data menee.
>
> Seuraava tekijä ei ole käynyt huoneessa eikä muista tätä keskustelua. Ennen kuin se kirjoittaa ohjelman, sen pitää lukea reposta kieli, säännöt ja niiden paikka, osien rajat ja se, miten repoa käsitellään.

## Tarkennukset

Vastaukset kirjataan **sanatarkasti** niin kuin opettaja ne asiakkaan roolissa sanoi. Älä tulkitse.

> **Täytä itse.** Sarake "Arvo kuvauksessa" kertoo, mitä `arkkitehtuuri.md` tällä hetkellä olettaa. Jos asiakkaan vastaus oli eri, korjaa kuvaus, älä vastausta.

### Tila ja laitteet

| # | Kysymys | Asiakkaan vastaus (sanatarkasti) | Arvo kuvauksessa |
|---|---------|----------------------------------|------------------|
| 1 | Montako pelipistettä on, ja mitä ne ovat? | | 6 PC:tä, PS5, Switch |
| 2 | Eroavatko pisteet toisistaan varaamisen kannalta? | | PS5 ja Switch jakavat TV:n (sääntö 17) |
| 3 | Voiko piste olla pois käytöstä, ja kuka sen merkitsee? | | `StationStatus` |
| 4 | Mikä on pelipisteen tunniste huoneessa? | | `PC-1` … |
| 5 | Kuka hallinnoi tilaa ja asetuksia? | | pääkäyttäjä |

### Ihmiset ja nykyinen tapa

| # | Kysymys | Asiakkaan vastaus (sanatarkasti) | Arvo kuvauksessa |
|---|---------|----------------------------------|------------------|
| 6 | Kuka saa varata? | | opiskelija |
| 7 | Kuka saa luoda tapahtuman? | | henkilökunta |
| 8 | Miten opiskelija tunnistetaan? | | kirjautumiskoodi sähköpostiin |
| 9 | Mitä tapahtuu, kun varaaja ei tule paikalle? | | check-in ja raukeaminen (!) |
| 10 | Voiko varauksen lopettaa etuajassa? | | (!) |
| 11 | Voiko käyttäjän estää varaamasta, ja kuka voi? | | esto (sääntö 19) |

### Säännöt ja rajat

| # | Kysymys | Asiakkaan vastaus (sanatarkasti) | Arvo kuvauksessa |
|---|---------|----------------------------------|------------------|
| 12 | Mitkä ovat aukioloajat? Onko poikkeuspäiviä? | | 7–21, poikkeukset `OpeningException` |
| 13 | Mikä on varauksen yläraja? Onko päiväkohtainen raja? | | 4 h / päivä |
| 14 | Millä tarkkuudella varataan (esim. puolen tunnin välein)? | | 30 min |
| 15 | Kuinka pitkälle etukäteen saa varata? | | 60 pv |
| 16 | Saako yhdellä opiskelijalla olla kaksi varausta samaan aikaan? | | kyllä, kiintiö lasketaan unionina |
| 17 | Mitä olemassa oleville varauksille tapahtuu, kun tapahtuma luodaan niiden päälle? | | alkamattomat perutaan ja palautetaan listana |
| 18 | Mihin asti varauksen voi perua? | | ennen alkua (sääntö 9) |
| 19 | Mitä Discordille tapahtuu? | | ei ilmoituksia, ei-tavoite |

## Huoneessa selvitettävät

Kysymykset, joihin vastaus oli "katsokaa itse". Vastaukset kirjataan `havainnot.md`:hen.

- [ ] Pelipisteiden määrä ja tunnisteet (tarrat, numerot)
- [ ] Mitkä pisteet ovat pareittain, ja mihin TV:hen konsolit on kytketty
- [ ] Onko jokin piste rikki tai pois käytöstä
- [ ] Oven lappu: miten varaus nyt kirjataan ja perutaan
- [ ] Aukioloajat ovessa
- [ ] Kuvat: pisteet ja oven lappu → `docs/images/`

## Kysymättä jääneet

Asiat, jotka huomattiin vasta myöhemmin. Ne kysytään asiakkaalta, ja vastaus siirretään Tarkennuksiin.

| Huomattu milloin | Kysymys | Oletus siihen asti (myös `havainnot.md`:ssä) |
|------------------|---------|----------------------------------------------|
| | | |
