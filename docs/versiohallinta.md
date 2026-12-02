# Versiohallinta

## Haarat

```
master        ← julkaisu: vain testattu kokonaisuus
  ↑ PR (ihminen yhdistää)
development   ← valmiit askeleet yhdessä
  ↑ PR (ihminen yhdistää)
feature/NNN-aihe  ← yksi spec, askel kerrallaan
```

| Haara | Tarkoitus | Kuka luo | Mistä | Kuka yhdistää | Mihin |
|-------|-----------|----------|-------|---------------|-------|
| `master` | Kuvaus ja julkaistu, toimiva versio | Ihminen (repon alustus) | – | – | – |
| `development` | Valmiiden askeleiden kokoamispaikka | Ihminen (repon alustus) | `master` | Ihminen | `master` |
| `feature/NNN-aihe` | Yhden specin askeleet, esim. `feature/001-varaa-pelipiste` | Johtaja-agentti | `development` | Ihminen | `development` |
| `docs/aihe` | Muutos `docs/`- tai `specs/`-tiedostoihin | Ihminen | `development` | Ihminen | `development` |

Haaran nimessä on pienet kirjaimet ja väliviivat, ei ääkkösiä. `NNN` on specin numero. Feature-haara poistetaan, kun se on yhdistetty.

**Agentti ei koskaan yhdistä pull requestia** eikä pushaa `master`- tai `development`-haaraan. Jos agentti yhdisti oman PR:nsä, tämä sääntö on rikottu ja muutos perutaan.

## Repon alustus

Ihminen tekee tämän kerran ennen koeajoa:

1. Siirrä `docs/tarkistus.md` pois reposta talteen. Se on myös `.gitignore`ssa.
2. `git init -b master`
3. Ensimmäinen commit sisältää **vain kuvauksen**: `AGENTS.md`, `docs/`, `specs/`, `.gitignore`, `.editorconfig`, `global.json`, `Directory.Build.props`. Ei koodia.
   Commit-viesti: `Pelihuoneen varausjärjestelmän kuvaus ennen koodia`
4. `git switch -c development`
5. Pushaa GitHubiin ja aseta estot (ks. Estot).

## Spec ennen koodia

Kuvaus commitoidaan aina ennen muutosta, ja jokainen omana committinaan:

1. `domain.md` (uusi tai muuttunut sääntö)
2. spec (kriteerit ja tehtävät)
3. koodi, askel kerrallaan

Jos koodatessa huomataan, että kuvauksesta puuttuu jotain, agentti pysähtyy. Ihminen korjaa kuvauksen `docs/`-haarassa ensin, ja vasta sitten koodi jatkuu.

## Askeleen työnkulku

1. Johtaja avaa `feature/NNN-aihe`-haaran `development`-haarasta (vain specin ensimmäisellä askeleella).
2. Johtaja esittää suunnitelman, ja ihminen hyväksyy sen (`AGENTS.md`).
3. Työntekijä tekee askeleen omaan kerrokseensa (`docs/agentit.md`).
4. Katselmoija lukee diffin ja palauttaa löytölistan. Löydöt korjataan, kunnes lista on tyhjä.
5. Johtaja ajaa tarkistukset (`AGENTS.md`, Tarkistukset). Kaikki pitää olla vihreänä.
6. Johtaja tekee **yhden commitin** askelta kohden.
7. Johtaja kirjoittaa lopetusviestin ja odottaa seuraavaa pyyntöä.

Yksi askel on yksi commit. Rebasea ja force pushia ei käytetä.

## Commit

**Otsikko** kirjoitetaan asiakkaan sanoin suomeksi: mitä järjestelmä nyt tekee. Enintään 72 merkkiä, ei pistettä lopussa.

**Runko** kertoo spec ja askel, säännöt ja Paikat, ajetut kriteerit ja testien tulosteen.

```
Varaus hylätään, kun pelipiste on jo varattu samalle välille

Spec: 001 varaa pelipiste, Tehtävät 4
Säännöt: 14 päällekkäinen varaus (BookStation), 15 tapahtuma (BookStation)
Kriteerit ajettu: 2, 3, 7 (Application-taso)
Testit:
  dotnet build → Build succeeded. 0 Warning(s) 0 Error(s)
  dotnet test tests/Pelihuone.Application.Tests → Passed! 18, Failed 0, Skipped 0
```

Huonoja otsikoita: `korjauksia`, `wip`, `päivitys`, `step 4`, `feat: add booking`.

## Pull request

**feature → development:** Johtaja avaa PR:n, kun specin askeleet on tehty tai ihminen pyytää. Ihminen yhdistää.

PR:n kuvaus:

```markdown
## Mitä tehtiin
Spec 001, Tehtävät 1–5: <yksi lause asiakkaan sanoin>

## Säännöt ja Paikat
| Sääntö | Paikka | Testi |
|---|---|---|
| 14 päällekkäinen varaus | BookStation | Varaa_PaallekkainenVali_HylkaaPaallekkainenVaraus |

## Kriteerit
- Ajettu ja läpi: 1–12
- Ajamatta (syy): 13 (askel 6 tekemättä)

## Tarkistukset
<dotnet build ja dotnet test -tulosteet>

## Katselmointi
Katselmoijan löytölista: tyhjä / löydöt ja miten korjattu

## Avoimet kysymykset
<tai "ei ole">
```

**development → master:** Ihminen avaa PR:n, kun `development` on testattu kokonaisuutena:

- [ ] `dotnet test` menee läpi.
- [ ] Ihminen on ajanut julkaisuun kuuluvien specien `.http`-tiedostot käsin.
- [ ] Versionumero on päätetty, ja muutokset on listattu.

Molemmat PR-tyypit yhdistetään **merge committina**. Rebasea ja squashia ei käytetä, koska jokainen askel on oma committinsa ja sen pitää näkyä historiassa.

## Katselmointi

1. **Katselmoija-agentti** lukee jokaisen askeleen diffin ennen committia (`docs/agentit.md`, tarkistuslista). Tyhjä löytölista on ehto commitille.
2. **Ihminen** lukee jokaisen PR:n ennen yhdistämistä: diffin `domain.md`:n Paikka-saraketta vasten, `git log`in (yksi commit per askel) ja lopetusviestin. Hän ajaa itse kriteerit `docs/testaus.md`:n tavalla.

Tekoäly ei hyväksy PR:ää eikä yhdistä sitä. Yhdistäminen on aina ihmisen päätös.

## Estot (GitHub: Settings → Rules → Rulesets)

| Asetus | `master` | `development` |
|--------|----------|---------------|
| Require a pull request before merging | Päällä | Päällä |
| Block force pushes | Päällä | Päällä |
| Restrict deletions | Päällä | Päällä |
| Allowed merge methods | Merge commit | Merge commit |
| Bypass list | Tyhjä | Tyhjä |

**PR `master`-haaraan tulee vain `development`-haarasta.** GitHubin asetuksilla tätä ei voi pakottaa ilman CI:tä, ja CI on ei-tavoite (`arkkitehtuuri.md`). Siksi yhdistäjä tarkistaa ennen yhdistämistä, että PR:n lähdehaara on `development`. Muusta haarasta tuleva PR suljetaan yhdistämättä.

**Required approvals:** jos repossa on vain yksi ihminen, aseta arvoksi 0, koska GitHub ei salli oman PR:n hyväksymistä. Silloin estona toimii se, että yhdistämisen tekee aina ihminen eikä agentti.

**Adminin ohitusta (bypass) ei käytetä.** Admin voi teknisesti pushata suoraan `master`-haaraan, mutta silloin:

- katselmointi ja testien ajo jäävät väliin
- `master` ja `development` erkanevat, ja seuraava julkaisu-PR saa konflikteja
- muutoksesta ei jää PR:ää eikä kuvausta, joten jälkikäteen ei tiedetä, miksi se tehtiin
- muutos ei kuulu mihinkään versioon

Kiireellinenkin korjaus kulkee reittiä `feature/` tai `docs/` → `development` → `master`.

## Versionumerointi

Käytetään SemVeriä `MAJOR.MINOR.PATCH`. Versio merkitään tagilla `master`-haaraan julkaisu-PR:n yhdistämisen jälkeen (`git tag v1.0.0`).

| Osa | Kasvaa, kun | Esimerkki |
|-----|-------------|-----------|
| MAJOR | Rajapinta muuttuu rikkovasti, eli tulee uusi `api/vN` (`rajapinta.md`, Versio) | `1.3.0` → `2.0.0` |
| MINOR | Uusi spec tai ominaisuus, joka ei riko vanhaa | `1.3.0` → `1.4.0` |
| PATCH | Korjaus ilman uutta ominaisuutta | `1.3.0` → `1.3.1` |

Ennen ensimmäistä julkaisua versio on `0.x.y`. Ensimmäinen `master`-julkaisu, jossa spec 001 toimii kokonaan, on `0.1.0`. `1.0.0` julkaistaan, kun asiakas ottaa järjestelmän käyttöön.

## Mitä ei repoon

`.gitignore` vartioi tätä listaa:

- käännöstulokset (`bin/`, `obj/`, `TestResults/`)
- SQLite-tiedostot (`*.db`, `*.db-shm`, `*.db-wal`)
- salaisuudet: SMTP-salasana, kirjautumiskoodin suola, `.env`. Ne ovat `dotnet user-secrets`issä.
- kehitysympäristön kirjautumiskoodit (`.dev/`)
- editorien tiedostot (`.vs/`, `.idea/`, `*.user`)
- `docs/tarkistus.md`

**Jos salaisuus pääsi silti repoon:**

1. Vaihda salaisuus heti, koska se on paljastunut, vaikka commit poistettaisiin.
2. Poista se tiedostosta uudella commitilla ja lisää tiedosto `.gitignore`en.
3. Kerro asiasta PR:ssä.

Historiaa ei kirjoiteta uudelleen (ei force pushia), koska vaihdettu salaisuus on jo arvoton.

## Agentin lopetusviesti

Johtaja lopettaa jokaisen askeleen tällä rungolla:

```
1. Haara: feature/001-varaa-pelipiste
2. Askel: spec 001, Tehtävät 4
3. Commitit: <hash> <otsikko>
4. Tarkistukset:
   dotnet build → <tuloste>
   dotnet test → <tuloste>
5. Kriteerit ajettu ja läpi: <numerot>
6. Kriteerit ajamatta ja syy: <numerot ja syy, tai "ei ole">
7. Katselmoijan löydöt: <tyhjä tai lista ja korjaukset>
8. Avoimet kysymykset ihmiselle: <tai "ei ole">
```
