## Testitapaus ID : TCID12345

*   Testitapauksen suunnittelija: Laura Kesäniemi
*   Testitapauksen hyväksyjä:
*   Luontipv: 30.3.2016

## Päivityshistoria

    Versio 1.2 -30.03.2016

## Testin kuvaus

    * Selvitetään tuleeko redial nappula viiveettä asiaalle, kun yhteys kaatuu.

## Testin tavoite

Luodaan tilanne, jossa yhteys kaatuu jolloinka tavoitteena on saada viiveettömästä redial nappula näytölle.

    Vaatimus: REQID1234 mikäli yhteys kaatuu, on tultava automaattisesti redial nappi

## Alkutilanne (Pre-state):

* Palvelu saavutettavissa, asiakkaalle tulee redial näppäin yhteyden kaatuessa.
## Testiaskeleet

* Otetaan videopuheluyhteys määränpäähän
* Kesken videopuhelun, laitetaan wifi pois päältä, jolloinka nettiyhteys kaatuu mikä saa videopuheluyhteyden äkillisesti poikki
* Testataan tuleeko asiakkaalle samantien redial nappula näytölle ja lähteekö videopuhelu yhdistämään nappia painamalla




## Testin lopputilanne

    Joka kerta kun yhteys kaatuu, redial näppäin on käytettävissä ja toimii
