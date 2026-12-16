[README.md](https://github.com/user-attachments/files/36433280/README.md)
# Englannin sanasto

**Englannin sanasto** on Windows-työpöytäsovellus englannin sanaston harjoitteluun. Harjoittele englannista suomeen tai suomesta englantiin, kertaa vaikeita sanoja ja seuraa edistymistäsi.

> **Lataa ohjelma:** [Avaa uusin GitHub Release](https://github.com/JaniHeikkila/EnglantiSanasto/releases/latest). Lataa julkaisun ZIP-tiedosto ja pura se kokonaan ennen käynnistämistä.

## Kuvia sovelluksesta

### Etusivu

<img width="1476" height="1015" alt="Näyttökuva 2026-12-16 133019" src="https://github.com/user-attachments/assets/33db9989-2232-4a21-a6cd-2cf3818860a2" />


### Sanaston osiot

<img width="1477" height="1016" alt="Näyttökuva 2026-12-16 133058" src="https://github.com/user-attachments/assets/fd936ddf-2ace-47bf-b83b-b30ae3a7f537" />


### Harjoittelu

<img width="1472" height="1015" alt="Näyttökuva 2026-12-16 133127" src="https://github.com/user-attachments/assets/d6af8acd-8607-4717-9668-36e8ba5750bd" />


## Ominaisuudet

- Noin 2 950 sanastomerkintää ja 60 osiota.
- Kaksi harjoittelusuuntaa: englanti → suomi ja suomi → englanti.
- Automaattinen harjoitus, joka painottaa kertausta ja vaikeita sanoja.
- Pikaharjoitus tai vapaa harjoittelu.
- Harjoittele yhtä osiota, useita osioita, koko sanastoa tai harjoittelussa muodostuneita sanalistoja.
- Hae sanoja englanniksi tai suomeksi ja lisää omia hyväksyttäviä käännöksiä.
- Näe osaamistasot, harjoitteluhistoria ja tilastot.
- Keskeytä harjoitus ja jatka sitä myöhemmin.
- Vie tai palauta harjoittelutiedot JSON-varmuuskopiosta.
- Valinnainen englanninkielinen puheääni toimii paikallisesti Piper-moottorilla.

## Lataaminen ja käyttöönotto

1. Avaa [uusin julkaisu](https://github.com/JaniHeikkila/Englanti-Sanasto/releases/latest).
2. Lataa julkaisun liitteenä oleva Windows ZIP.
3. Pura ZIP kokonaan omaan kansioonsa.
4. Käynnistä EnglantiSanastoV3.exe.
5. Säilytä ZIP-paketin sisältämä _internal-kansio EXE-tiedoston vieressä.

Ohjelma ei tarvitse erillistä Python-asennusta. Älä siirrä EXE-tiedostoa erilleen _internal-kansiosta.

## Järjestelmävaatimukset

- 64-bittinen Windows.
- Ohjelman pienintä tuettua Windows-versiota ei ole määritelty projektissa.
- Pythonia ei tarvitse asentaa valmiin Windows-koontipaketin käyttämiseen.
- Ääntäminen edellyttää toimivaa äänentoistoa; itse puhesynteesi ei tarvitse internetyhteyttä.

## Sanasto ja harjoittelun toiminta

Sanastotiedosto sisältää noin 2 950 merkintää. Sanat on jaettu 60 osioon, joita voi valita harjoituksiin. Harjoittelussa kirjoitetaan käännös, ja sovellus tallentaa vastauksen sekä päivittää sanan osaamistasoa.

Automaattinen harjoitus huomioi kertauksen tarpeen, vaikeat sanat ja uudet sanat. Sanalistoista voi valita esimerkiksi harjoittelua vaativia tai äskettäin väärin vastattuja sanoja.

Sanastoa voi päivittää sovelluksen asetuksissa JSON-tiedostosta. Sanastonäkymässä voi muokata käännöksiä ja lisätä niille omia vaihtoehtoja.

## Offline-käyttö ja puheääni

Harjoittelu, sanasto ja edistymisen tallennus toimivat paikallisesti. Sovellus käyttää mukana toimitettua Piper-puhemoottoria ja en_US-john-medium-äänimallia englanninkielisten sanojen ääntämiseen. Puheäänen voi kytkeä päälle tai pois asetuksista.

## Tallennus ja tietosuoja

Windows-versio tallentaa käyttäjäkohtaiset tiedot kansioon:

    %APPDATA%\EnglantiSanasto\

Tietokanta sisältää harjoittelun edistymisen, vastaushistorian ja asetuksia. Muokattava sanasto tallennetaan samaan käyttäjäkohtaiseen kansioon. Varmuuskopiot tehdään sovelluksen Asetukset-näkymästä.

Tarkastetusta sovelluskoodista ei löytynyt käyttäjätiliä, telemetriaa tai pilvisynkronointia. Puheäänen synteesi tapahtuu omalla laitteella.

## Versiohistoria

Avaa [GitHub Releases](https://github.com/JaniHeikkila/Englanti-Sanasto/releases) nähdäksesi julkaistut versiot, muutoskuvaukset ja ladattavat ohjelmapaketit. Uusi ohjelmaversio julkaistaan tekemällä GitHubissa uusi tagitettu Release ja liittämällä siihen Windows ZIP.

Nykyisen koontipaketin nimi on EnglantiSanastoV3. Projektissa ei ole määritelty erillistä semanttista versionumerointia.

## Lisenssit

Projektista ei löytynyt sovelluksen omaa LICENSE-tiedostoa tai ilmoitettua lisenssiä. Sovelluksen käyttö- ja edelleenjakeluoikeuksia ei siksi voi päätellä tästä README-tiedostosta.

Piper-moottori on GPL-3.0-or-later-lisensoitu. Mukana olevan äänimallin mallikortti kertoo koulutusaineiston olevan public domain -aineistoa, mutta tämä ei yksin vahvista mallipainojen lisenssiä tai edelleenjakeluoikeutta. Selvitä sovelluksen, Piperin ja äänimallin ehdot ennen ohjelmapaketin julkista edelleenjakelua.

- [Piperin lisenssiselvitys](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/LICENSING.md)
- [Piperin GPLv3-lisenssi](https://github.com/OHF-Voice/piper1-gpl/blob/main/COPYING)
- [en_US-john-medium-äänimallin tiedot ja mallikortti](https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US/john/medium)
- [Qt for Pythonin lisenssitiedot](https://doc.qt.io/qtforpython-6/)

## Virheistä ilmoittaminen

Ilmoita virheestä repositoryn [Issues-välilehdellä](https://github.com/JaniHeikkila/Englanti-Sanasto/issues). Kerro, mitä teit ja mitä tapahtui. Älä liitä mukaan tietokantaa, varmuuskopiota tai henkilötietoja.
