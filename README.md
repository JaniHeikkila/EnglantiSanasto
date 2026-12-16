[README.md](https://github.com/user-attachments/files/36432489/README.md)
# Englannin sanasto — GitHub-julkaisupaketti

Tämä kansio sisältää suomenkielisen, GitHub Pagesiin sopivan esittelysivuston ja julkaisudokumentit. Se on tarkoitettu ladattavaksi uuden GitHub-repositorion juureen. Windows-ohjelmaa tai sen rakennustiedostoja ei sisällytetä.

## Sisältö

- index.html — tuotteen esittely, ominaisuudet, järjestelmävaatimukset, UKK ja tietosuoja
- css/styles.css ja js/main.js — sivuston tyyli ja uusimman GitHub Release -julkaisun tietojen haku
- assets/logo.png ja assets/favicon.ico — alkuperäisestä projektista muuttamatta kopioidut brändikuvat
- assets/ui-preview.svg — käyttöliittymän kuvitus, ei ohjelmasta otettu kuvakaappaus
- .github/workflows/pages.yml — automaattinen GitHub Pages -julkaisu
- THIRD_PARTY_NOTICES.md — tunnistetut riippuvuudet ja lisenssitilanteen avoimet kohdat
- PRIVACY.md — sovelluksen paikallinen tallennus ja tietosuojan kuvaus
- CHANGELOG.md — tämän sivustopaketin muutokset

## Julkaise GitHub Pagesissa

1. Luo GitHubiin tyhjä repository ja pura tämän kansion sisältö sen juureen.
2. Tallenna tiedostot repositorion oletushaaraan (yleensä main).
3. Avaa repositorion Settings → Pages ja valitse Build and deployment -kohdasta GitHub Actions.
4. Odota Actions-välilehdellä Pages-työn valmistumista. Sivusto julkaistaan automaattisesti, kun main-haaraan tulee muutoksia.

Workflow ei sisällä käyttäjätunnusta tai repositoryn nimeä. Sivusto päättelee GitHub Releases -linkin GitHub Pages -projektiosoitteesta. Jos käytät omaa verkkotunnusta tai julkaiset organisaation juurisivustona, muuta repositorion asetuksia tai linkin muodostusta tiedostossa js/main.js.

## Julkaise Windows-ohjelma

Sovellusta ei ole julkaistu tämän kansion mukana. Rakenna se alkuperäisen projektin ohjeiden mukaan ja lataa Releases-julkaisuun koko ohjelmakansio ZIP-tiedostona, mukaan lukien .exe, _internal-kansio, KAYTTOOHJE.txt ja THIRD_PARTY_NOTICES.txt. Käyttäjän pitää purkaa ZIP ennen ohjelman käynnistämistä.

Luo GitHubissa tagitettu Release ja liitä ZIP-tiedosto julkaisuun. Sivuston latauspainike avaa automaattisesti uusimman Releasen ja käyttää ZIP-liitettä suoraan silloin, kun sellainen löytyy. Julkaisun nimi ja päiväys haetaan GitHubin rajapinnasta. Sivustoa ei tarvitse muuttaa uusien ohjelmaversioiden yhteydessä.

Ennen ensimmäistä ohjelmajulkaisua selvitä THIRD_PARTY_NOTICES.md-dokumentin Piper-, äänimalli- ja Qt-huomiot. Projektista ei löytynyt ohjelman omaa lisenssiä eikä valmista vastaavan lähdekoodin jakelupakettia.

## Paikallinen tarkistus

Avaa index.html selaimessa tai käynnistä projektikansion paikallinen staattinen palvelin. Ulkoisia JavaScript- tai CSS-kirjastoja ei tarvita. GitHub Releases -tietojen näyttö edellyttää internetyhteyttä; sivuston sisältö ja kuvat toimivat ilman sitä.

## Kuvakaappaus

Alkuperäisestä projektista löytyneet testikuvat renderöivät tekstit tyhjinä neliöinä, joten niitä ei käytetä tuotteen kuvakaappauksina. Sivun SVG-kuva on merkitty käyttöliittymän kuvitukseksi. Lisää myöhemmin Windowsissa otetut aidot ohjelmakaappaukset assets-kansioon ja päivitä kuvagalleria.
