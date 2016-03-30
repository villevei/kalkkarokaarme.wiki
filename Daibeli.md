**Testitapauksen suunnittelija**: villevei

**Testitapauksen hyväksyjä**: _________

**Luontipvm** : 23.03.2016

## Päivityshistoria

versio 1.1 - xx.03.2016 - villevei - xxxxxx...

versio 1.0 - xx.xx.xxxx -

versio 0.1 - xx.xx.xxxx - 

Testin kuvaus

esim: Tarkista että kirjautumiseen kuluva aika ei ylitä 3 sekunnin rajaa alle palvelun ollessa kuormitettu alle 80 %

## Testin tavoite

Testataan, että toimiiko videopuhelun laadun vaihtaminen videopuhelun aikaan.

## Linkit

**Vaatimus**: Asiakkaan videopuhelun laadunvaihdon pitää suorittua, ilman että videopuhelu katkeaa/pysähtyy.

**Käyttötapaus**: ebin xxxxxx

**Ominaisuus**: Videopuhelu xxxLINKKIxxx

**Alkutilanne (Pre-state)**:

Kirjautumistunnus luotu, sovellukseen kirjauduttu, yhteys on luotu häkin ja käyttäjän välille

## Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet 1MB, 10MB sekä 100MB nopeudella.

Aloita puhelu (aloittaa 240p laadulla)
Vaihda 360p
Vaihda 720p

**Huomioitava testin aikana**

Huomioi: Pysähtyykö/pikselöityykö kuva videon laadunvaihdon aikana.

Huomioi: Pysähtyykö/muuttuuko ääni videon laadunvaihdon aikana.

Huomioi: Vaihtuuko kuva välittömästä valinnan jälkeen.

**Testin lopputilanne (End-State):**

Jokainen laadunvaihto onnistui.

**Testin "tuomio"/tulos (Pass/Fail Criteria):**

Vaihtaessa laatua 240p -> 720p  1MB nopeudella, video jäätyi muutamaksi sekunniksi, mutta vaihtoi sen jälkeen oikeaan laatuun.