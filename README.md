# Pikkukarhun joulumatka – tuki ja tietosuoja

Tämä repo on Pikkukarhun joulumatka -sovelluksen (iPhone, iPad ja Android) julkinen tukisivu ja tietosuojaseloste.
Sivut julkaistaan GitHub Pagesilla, ja niiden osoitteet ovat App Store Connectissa ja Google Play Consolessa:

- Tukisivu: https://58smdstjdt-sys.github.io/joulumatka-tuki/
- Tietosuojaseloste: https://58smdstjdt-sys.github.io/joulumatka-tuki/privacy.html

Molemmilla sivuilla on kaikki sovelluksen 10 kieltä (fi, sv, en, de, es, da, nb, fr, it, ja) omina osioinaan.
Kielivalikon linkit (`#fi`, `#sv` …) ja tukisivun linkit `privacy.html#<kieli>` osoittavat osioiden id:ihin.

## Rakenne

- `osat/tuki-<kieli>.html` ja `osat/tietosuoja-<kieli>.html`: yhden kielen `<section>`-osio. Suomi on lähdeteksti.
- `index.html` ja `privacy.html`: valmiit sivut. Ne kootaan osat/-kansion tiedostoista järjestyksessä
  fi, sv, en, de, es, da, nb, fr, it, ja, osioiden välissä `<hr />`. Kokoamisen voi tehdä käsin: kopioi pää
  (`<head>`, tyylit, joissa tumman tilan lohko on viimeisenä) ja kielivalikko, liitä osiot ja lisää alatunniste.

Kun tekstiä muutetaan, muuta ensin osio, kokoa sivu uudelleen ja päivitä tietosuojaselosteen päivityspäivä kaikilla kielillä.
Painikkeiden nimet (esim. Aikuisille, Avaa kaikki luukut, Sulje kaikki luukut) lainataan täsmälleen sovelluksen
`src/texts.ts`-tiedostosta.
