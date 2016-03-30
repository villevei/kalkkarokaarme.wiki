## Testitapaus ID : TCID12345

*   Testitapauksen suunnittelija: Laura Kesäniemi
*   Testitapauksen hyväksyjä:
*   Luontipv: 30.3.2016

## Päivityshistoria

    Versio 1.2 -30.03.2016

## Testin kuvaus

    *  Saada selville toimiiko videopuhelyn yhteyden avaaminen
    * Selvitetään antaako sovellus automaattisesti "redial" valinnan, jos yhteys kaatuu yllättäen

## Testin tavoite

Tarkistetaan, että videopuhelu yhteys toimii puolin ja toisin
Linkit

    Vaatimus: REQID1234 Asiakaan videopuhelun yhdistäminen onnistuu mutkitta, ja mikäli yhteys kaatuu, on tultava automaattisesti redial nappi

## Alkutilanne (Pre-state):

* Palvelu saavutettavissa, asiakas voi yhdistää videopuhelun kohteeseen.
* Testiaskeleet (Test Steps)

???
## Huomioitavaa testin aikana

*     Painamalla nappia soita, videopuhelu yhdistyy
*     Yhteyden kaatuessa, asiakas saa välittömästä redial napin näkyviin

## Testin lopputilanne

    Jokainen soittokerta onnistuu
