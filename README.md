# Pikkukarhun joulumatka – tuki ja tietosuoja

Tämä repo on Pikkukarhun joulumatka -sovelluksen (iPhone, iPad ja Android) julkinen tukisivu ja tietosuojaseloste.
Sivut julkaistaan GitHub Pagesilla, ja niiden osoitteet ovat App Store Connectissa ja Google Play Consolessa:

- Tukisivu: https://someset.eu/joulumatka-tuki/
- Tietosuojaseloste: https://someset.eu/joulumatka-tuki/privacy.html

Molemmilla sivuilla on kaikki sovelluksen 10 kieltä (fi, sv, en, de, es, da, nb, fr, it, ja) omina osioinaan.
Kielivalikon linkit (`#fi`, `#sv` …) ja tukisivun linkit `privacy.html#<kieli>` osoittavat osioiden id:ihin.

## Rakenne

- `osat/tuki-<kieli>.html` ja `osat/tietosuoja-<kieli>.html`: yhden kielen `<section>`-osio. Suomi on lähdeteksti.
- `index.html` ja `privacy.html`: valmiit sivut. Ne kootaan osat/-kansion tiedostoista järjestyksessä
  fi, sv, en, de, es, da, nb, fr, it, ja, osioiden välissä `<hr />`. Pää (`<head>`, tyylit, joissa tumman tilan
  lohko on viimeisenä, ja kielivalikko) ja alatunniste pysyvät sivussa itsessään.

## Lähde ja julkaisu

Lähde on sovelluksen repossa `joulumatka/docs/tuki/` (siirretty 15.12.2026 erillisestä joulumatka-tuki-kansiosta,
commit 7c8a2b6). Julkinen repo `58smdstjdt-sys/joulumatka-tuki` on vain julkaisukohde: älä muokkaa sitä suoraan.

1. Muuta osio `osat/`-kansiossa ja aja `python3 tools/tuki/kokoa.py` (sovellusrepon juuressa).
2. Tietosuojaselosteen muutoksessa päivitä päivityspäivä kaikilla kielillä.
3. Commitoi, aja kuivana `tools/tuki/julkaise.sh` ja tarkista muutokset.
4. Omistajan luvalla `tools/tuki/julkaise.sh --push`.
Painikkeiden nimet (esim. Aikuisille, Avaa kaikki luukut, Sulje kaikki luukut) lainataan täsmälleen sovelluksen
`src/texts.ts`-tiedostosta.
