# Etapp 7
## Lahendusvõtted
* Võrguühenduseta kasutatav vähemalt osa funktsionaalsust (2.3) - võrguühenduseta saab näha uudise esilehte ning lugeda seal olevaid uudiseid.
  * Testimiseks:
    * mine http://postimees2-test.tech-thing.org/
    * katkesta võrguühendus
    * uuenda lehte
    * Tulemus: lugeda saab esilehete

### Automaattestid (5.1)
Teste saab käivitada Firefoxi lisaga Selenium IDE. Raportite genereerimiseks saab kasutada Firefoxi lisa [Test Results](https://addons.mozilla.org/EN-uS/firefox/addon/test-results-selenium-ide/).
Testide sisu:
* Test suite: postimees2_UI_tests
  * testSecurity - kontrollib, et autoriseerimata ei saaks uudist lisada, redigeerida, kustutada ega ei pääseta ligi muudele toimetaja toimingutele
  * testLogin - testib Facebookiga sisselogimist
  * testAddingNews - testib uudise lisamist
  * testModifyNews - testib uudise muutmist
  * testDeleteNews - testib uudise kustutamist
  * testCommentNews - testib uudise kommneerimist
  * testDeleteSubscriber - testib uudiskirjade tellija kustutamist
  * testLogout - testib välja logimist
  * testNewsMap - testib, et uudise detailvaatest oleks kaart

Testide testimine:
* tõmba testide failid alla ([Testid](https://github.com/eloeilonen/postimees2/tree/master/Tests/automaattestid))
* käivita Firefox (soovituslik on teste käivitada Private Browsing aknas, et välita võimalikku konflikti juba käimas oleva Facebooki sessiooniga)
* käivita Selenium IDE
* ava IDE-ga test suite postimees2_UI_tests
* käivita testid 
* peale testida jooksmist genereeri raport ('File'->'Export test suite results...')

### Jõudlustestid (5.2)
Jõudlustestid loodi rakendusega JMeter.

Testi sisu: 20 kasutajat külastab kasvavalt 10 sekundi jooksul [Postimees2 esilehte](http://postimees2-test.tech-thing.org/). 
Alltoodud graafikud on testi jooksutamisest 200 korda järjest.
![Läbilaskevõime ja keskmine reaktsiooniaeg](https://raw.githubusercontent.com/eloeilonen/postimees2/master/Tests/j%C3%B5udlustestid/reports/Tulemused.png)
![Reaktsiooniaeg](https://raw.githubusercontent.com/eloeilonen/postimees2/master/Tests/j%C3%B5udlustestid/reports/Tulemuste%20graafik.png)
Mõõtetulemuste põhjal võid öelda:
* arvestades veebilehe lihtsust on keskmine reaktsiooniaeg liiga kõrge;
* veebilehe läbilaskevõime püsis testide vältel ühtlasena.

## Funktsionaalsused
* Uudise kommenteerimine ja uudise kommentaaride kuvamine
* Uudise asukoha kuvamine kaardil (uudise detailvaates, kasutatud CodeIgniter Google Maps V3 API teeki)
* Uudiskirjade tellimine ('Soovin saada Postimees2 uudiskirju.' checkbox kommenteerimise juures)
* Editor saab näha ja kustutada uudiskirjade saajaid ([Toimetaja esilehel](http://postimees2.dev/postimees2/editor/index)).
* vaadatuimate uudiste kuvamine