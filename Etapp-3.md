# Etapp 3
Kolmanda etapi raames esitatavad lahendusvõtted:
* Andmete salvestamine andmebaasi
  * uue uudise lisamine -> http://postimees2-test.tech-thing.org/editor/create
* Andmebaasi andmete esitamine
  * esilehel kuvatakse kõik uudised -> http://postimees2-test.tech-thing.org/
  * JOIN lausega kuvatakse uudise autori andmed uudise detailvaates -> http://postimees2-test.tech-thing.org/news/1
* Agregeeritud andmete esitamine
  * esilehe sektsioonis 'Kommenteeritumad uudised' kuvatakse GROUP BY lausega uudise pealkiri ja uudise kommentaaride arv -> http://postimees2-test.tech-thing.org/
* +20% funktsionaalsust
  * loodud relatsiooniline andmebaas koos testandmetega ([DB script](https://github.com/eloeilonen/postimees2/blob/master/db/tomigrate/dbname.sql-2))
  * uudiste kuvamine esielehel
  * kommenteeritumate uudiste kuvamine esilehel
  * uudise detailvaade koos uudise autoriga
  * toimetaja toimingute vaade
  * uudise lisamine
