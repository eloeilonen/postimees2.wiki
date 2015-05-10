# Etapp 6
## Funktsionaalsused
* Autentimine Facebookiga
  * Ülevalt ribalt on võimalik Facebooki kasutajaga sisse logida
* Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)
  * Kui logitakse sisse näiteks uudise lehelt siis pärast sisselogimist viiakse kasutaja tagasi selle uudise juurde, kust ta logis sisse
* Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)
  * Toimetaja toimingute leht on avalik ainult sisselogitud kasutajale, kellel on luba seda lehte näha

## Automaattestid
1. TestSuite UI_testid - testib kogu olemasolevat funktsionaalsust
  * testNavigeerimine - testib kas lahenduses on võimalik ringi navigeerida ehk kas lingid töötavad
  * testToimetajaLogin - testib, kas toimetaja saab sisse logida
  * testToimetajaNavigeerimine - testib, kas toimetaja saab lahenduses ringi navigeerida ehk kas lingid töötavad
  * testUudiseLisamine - testib, kas uudise lisamine on võimalik ja õnnestub