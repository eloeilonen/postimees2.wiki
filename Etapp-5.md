# Etapp 5
Viienda etapi raames esitatavad lahendusvõtted:
* Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele - [Uudise lisamise lehele](http://postimees2-test.tech-thing.org/editor/create) väljale 'Kuupäev' lisatud jQuery UI Datepicker uudise kuupäeva määramiseks.
* AJAX kasutamine + Andmete surumine - andmete surumine realiseeritud kasutades jQuery't ja JSON'i (getJSON() meetodit). Loodud meetod ajaxCall(), mis kutsutakse välja lehe laadimisel ning peale seda setInterval() meetodi abil iga minuti tagant. Meetod saab vastuseks kõik baasis olevad uudised JSON formaadis, kontrollib uudise ID alusel, kes mõni uudis puudub lehelt ning lisab puuduvad uudised. 

Juhised AJAX-ga seotud lahenduse kontrollimiseks:
* ava kaks brauseri akent
* esimeses aknas navigeeri [Postimees 2 esilehele](http://postimees2-test.tech-thing.org/)
* teises aknas navigeeri [uudise lisamise lehele](http://postimees2-test.tech-thing.org/editor/create) ja lisa uus uudis (NB! kõik väljad on kohutstulik täita, pilt = image location url)
* jälgi Postimees 2 esilehte teises aknas
* Tulemus: minuti jooksul ilmub äsja lisatud uudis esilehel nähtavale. JSON-i saab näha [siin](http://postimees2-test.tech-thing.org/news/json).