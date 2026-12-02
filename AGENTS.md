# AGENTS.md — pelihuoneen varausjärjestelmä

Tämä on repon etusivu jokaiselle agentille roolista riippumatta. Täällä ei toisteta muita tiedostoja. Täällä kerrotaan, mitä luet, kuka tekee mitäkin ja milloin pysähdyt.

## Lue tässä järjestyksessä

1. `docs/domain.md`: sanasto, säännöt 1–25 ja niiden Paikka
2. `docs/arkkitehtuuri.md`: osat, suunta, konventiot ja kiellot 1–13
3. `docs/rajapinta.md`: reitit, kentät, statuskoodit ja virhesyyt
4. `docs/testaus.md`: testiaineisto, kello ja kriteerien ajo
5. `docs/versiohallinta.md`: haarat, commit ja pull request
6. `docs/agentit.md`: roolit
7. `docs/adr/`: tehdyt rakennepäätökset
8. Se `specs/NNN-*.md`, jota tehtävä koskee

`docs/tilaus.md` ja `docs/havainnot.md` ovat taustaa. Lue ne, kun jokin tuntuu puuttuvan.

## Roolit lyhyesti

```
ihminen
   │  (vain johtaja puhuu ihmiselle)
johtaja ── jakaa askeleen, kokoaa, commitoi, avaa PR:n
   ├── Domain-työntekijä          src/Pelihuone.Domain + tests/Pelihuone.Domain.Tests
   ├── Application-työntekijä     src/Pelihuone.Application + tests/Pelihuone.Application.Tests
   ├── Infrastructure-työntekijä  src/Pelihuone.Infrastructure
   ├── API-työntekijä             src/Pelihuone.Api + tests/Pelihuone.Api.Tests
   └── katselmoija ── lukee diffin, ei muuta tiedostoja
```

- Vain johtaja puhuu ihmiselle ja tekee git-toimenpiteitä.
- Työntekijä kirjoittaa vain oman kerroksensa projektiin ja sen testiprojektiin.
- Katselmoija ei muuta yhtään tiedostoa.
- Kysymys kulkee aina ylöspäin: työntekijä kysyy johtajalta ja johtaja ihmiseltä.
- Yksityiskohdat ovat tiedostossa `docs/agentit.md`.

## Ensin suunnitelma

Ennen yhtäkään muutosta johtaja esittää pyydetyn askeleen suunnitelman ja odottaa ihmisen hyväksyntää. Suunnitelmassa kerrotaan:

- mitkä tiedostot luettiin
- mitkä tiedostot luodaan tai muutetaan ja mikä rooli tekee minkä osan
- jokaisen askeleeseen kuuluvan säännön Paikka (`domain.md`:n rivi)
- mitkä testit kirjoitetaan ja minkä kriteerin kukin todistaa
- millä komennolla askeleen valmius todetaan
- mitkä kohdat ovat epäselviä

Yksi pyyntö on yksi askel specin Tehtävät-osiosta. Seuraavaan askeleeseen ei siirrytä ilman uutta pyyntöä.

## Pysähdy ja kysy, kun

- säännöllä ei ole Paikkaa `domain.md`:ssä tai Paikka on ristiriidassa specin kanssa
- spec ja `docs/`-tiedosto sanovat eri asiaa
- `havainnot.md`:n avoin kohta tai (!)-merkitty sääntö koskee tehtävää
- askel vaatisi kirjoittamista oman roolin tai kerroksen ulkopuolelle
- tarvitaan uusi projekti, kansio, NuGet-paketti, reitti, käsite tai rooli, jota kuvaus ei nimeä
- testi ei mene läpi kahden korjausyrityksen jälkeen

Älä keksi käsitettä, projektia, reittiä, roolia tai haaramallia, jota kuvaus ei nimeä. Älä aloita tutoriaalista äläkä yleisestä Clean Architecture -pohjasta: rakenne on `arkkitehtuuri.md`:n kansiopuu.

## Tarkistukset

| Komento | Odotettu tuloste |
|---------|------------------|
| `dotnet build` | `Build succeeded. 0 Warning(s) 0 Error(s)` |
| `dotnet format --verify-no-changes` | ei tulostetta, paluuarvo 0 |
| `dotnet test tests/Pelihuone.Domain.Tests` | `Passed!`. Skipped-rivit nimeävät (!)-säännön. Kesto alle 2 s. |
| `dotnet test` | `Passed!` kaikissa kolmessa testiprojektissa |
| `dotnet test --filter "FullyQualifiedName~Spec001"` | specin 001 kriteerit numerojärjestyksessä |

Ihminen ajaa hyväksymiskriteerit myös käsin `tests/http/spec-NNN.http`-tiedostolla (`docs/testaus.md`).

## Definition of Done

Askel on valmis, kun kaikki seuraavat pitävät paikkansa:

1. Askeleen hyväksymiskriteerit on ajettu, ja ne menevät läpi.
2. Jokaisella askeleen säännöllä on hylkäys- ja läpimenotesti Paikan tasolla.
3. `dotnet build` ja `dotnet test` tulostavat yllä olevan.
4. Katselmoija on palauttanut tyhjän löytölistan.
5. Askel on yksi commit `docs/versiohallinta.md`:n muodossa.
6. Repoon ei ole tullut mitään, mitä `.gitignore` tai `versiohallinta.md` kieltää.
7. Johtaja on kirjoittanut lopetusviestin `versiohallinta.md`:n rungolla. Pelkkä "valmis" ei kelpaa.
