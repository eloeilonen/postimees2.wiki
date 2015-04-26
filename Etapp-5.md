# Etapp 5
Viienda etapi raames esitatavad lahendusvõtted:
* Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele - [Uudise lisamise lehele](http://postimees2-test.tech-thing.org/editor/create) väljale 'Kuupäev' lisatud jQuery UI Datepicker uudise kuupäeva määramiseks.
* AJAX kasutamine + Andmete surumine - andmete surumine realiseeritud kasutades jQuery't ja JSON'i (getJSON() meetodit). Loodud meetod ajaxCall(), mis kutsutakse välja lehe laadimisel ning peale seda setInterval() meetodi abil iga minuti tagant. Meetod saab vastuseks kõik baasis olevad uudised JSON formaadis, kontrollib uudise ID alusel, kes mõni uudis puudub lehelt ning lisab puuduvad uudised. 
* AJAX viited (bookmarks) - AJAX-i viidete kasutati HTML5 History API-t. Täpsemalt lisati ajaxCall() meetodisse history.pushState() meetod, mis kutsutakse välja iga kord, kui AJAX-ga lehe sisu uuendatakse.

Juhised AJAX-ga seotud lahenduste kontrollimiseks (JSON data push + bookmarks):
* ava kaks brauseri akent
* esimeses aknas navigeeri [Postimees 2 esilehele](http://postimees2-test.tech-thing.org/)
* teises aknas navigeeri [uudise lisamise lehele](http://postimees2-test.tech-thing.org/editor/create) ja lisa uus uudis (NB! kõik väljad on kohutstulik täita, pilt = image location url)
* jälgi Postimees 2 esilehte teises aknas
* Tulemus: minuti jooksul ilmub äsja lisatud uudis esilehel nähtavale. JSON-i saab näha [siin](http://postimees2-test.tech-thing.org/news/json). Pane tähele, et muutus ka lehe URL (#uudise_ID, mis on lisatud uudise ID)
* Bookmark'i URL
* Lisa uus uudis
* Ava lisatud bookmark uues tabis/aknas
* Tulemus: Postimees 2 esileht avatakse bookmaskitud uudise kohal.

Rohkem lahendusvõtteid realiseerida ei õnnestunud.

Lisatud funktsionaalsus:
* [Login](http://postimees2-test.tech-thing.org/login) leht - saab teositada sisselogimise toimingu (näiteks kasutaja1:parool1). Eduka sisselogimise järel (kui baasis on sellise kasutaja ja parooliga kirje)navigeeritakse kasutaja [toimetaja toimingute lehele](http://postimees2-test.tech-thing.org/editor/index). Ebaõnnestunud valdeerimise järel kuvatakse vastav veateade.
* [Uudise lisamise](http://postimees2-test.tech-thing.org/editor/create) saab 'Teema' valida dropdown menüüst. Lisatud ka väljade tühjendamine ja pildi lisamise väli - lisada saab lingi pildile, upload võimalust pole).

Lisatud mitte-funktsionaalsed osad:
* kujudus Bootstrap raamistikuga