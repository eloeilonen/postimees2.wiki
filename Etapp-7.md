# Etapp 7
## Lahendusvõtted
* Võrguühenduseta kasutatav vähemalt osa funktsionaalsust (2.3) - võrguühenduseta saab näha uudise esilehte ning lugeda seal olevaid uudiseid.
  * Testimiseks:
    * mine http://postimees2-test.tech-thing.org/
    * katkesta võrguühendus
    * uuenda lehte
    * Tulemus: lugeda saab esilehete ja ka seal olevaid uudiseid ning nende kommentaare

## Funktsionaalsused
* Uudise kommenteerimine ja uudise kommentaaride kuvamine
* Uudise asukoha kuvamine kaardil (uudise detailvaates, kasutatud CodeIgniter Google Maps V3 API teeki)
* Uudiskirjade tellimine ('Soovin saada Postimees2 uudiskirju.' checkbox kommenteerimise juures)
* Editor saab näha ja kustutada uudiskirjade saajaid ([Toimetaja esilehel](http://postimees2.dev/postimees2/editor/index)).