# Tarkistus

> Tämä tiedosto ei kuulu repoon (`.gitignore`). Ota kopio talteen ennen koeajoa.

## Tekoälyn käyttö vaiheittain

Kirjaa jokaisesta vaiheesta, mitä kirjoitit itse ja mitä tekoäly ehdotti. Sen jälkeen kirjaa, mitä otit vastaan ja mitä hylkäsit ja miksi.

| Vaihe | Kirjoitin itse | Tekoäly ehdotti | Otin vastaan (miksi) | Hylkäsin (miksi) |
|-------|----------------|-----------------|----------------------|------------------|
| 0 tilaus | | | | |
| 1 havainnot | | | | |
| 2 domain | | | | |
| 3 specit | | | | |
| 4 arkkitehtuuri, rajapinta, ADR, testaus | | | | |
| 5 AGENTS, agentit, versiohallinta, tehtävät | | | | |

## Oma päätös, joka eroaa luokan versiosta

Vähintään yksi päätös, jonka perustelet itse (README: ilman tätä koeajoissa ei ole vertailtavaa).

- **Päätös:**
- **Luokan versio sanoi:**
- **Miksi päätin toisin:**
- **Missä tiedostossa näkyy:**

## Oma tarkistuskierros (vaihe 6)

Lue tiedostot kuin vieras. Jokainen löytö on korjaus, ei moite.

| # | Tyyppi | Tiedosto ja kohta | Löytö | Korjaus |
|---|--------|-------------------|-------|---------|
| 1 | Sääntö ilman paikkaa / paikka ilman perustelua | | | |
| 2 | Lause, joka sopii mihin tahansa varausjärjestelmään | | | |
| 3 | Kriteeri, jota ei voi todeta ajamalla | | | |
| 4 | Kohta, jossa agentti joutuisi päättämään itse | | | |

## Tekoälyn kuivaharjoitus

Kehote: *"Lue AGENTS.md ja sen nimeämät tiedostot. Älä kirjoita koodia. Listaa kohdat, joissa joutuisit arvaamaan, ja kerro, mitä todennäköisesti arvaisit."*

| Löytö | Päätös | Syy |
|-------|--------|-----|
| | | |

## Tunnetut ristiriidat, jotka korjattiin

Tekoälyn tarkistuksessa 2.12.2026 löytyneet ristiriidat. Merkitse jokaiseen, miten korjasit.

- [ ] Aukioloaika: aiemmat muistiinpanot 8–18, `arkkitehtuuri.md` 7–21. Kumpi on asiakkaan vastaus?
- [ ] Varauksen yläraja: aiemmat muistiinpanot 2 h, `arkkitehtuuri.md` 4 h / päivä. Kumpi pitää?
- [ ] Tapahtuman järjestäjä: tilauksen mukaan henkilökunta, aiemmin "kuka tahansa opiskelija".
- [ ] Kirjautuminen: aiempi JWT- ja salasanaluonnos korvattu kirjautumiskoodilla. Vanhat specit 003/004 ja ADR 0002 (JWT) on poistettu.
- [ ] .NET 10 (`arkkitehtuuri.md`) vai .NET 8 SDK (README). Opettajan vastaus:
- [ ] `testaus.md`:n **[TARKISTA]**-kohdat verrattu `domain.md`:hen.
