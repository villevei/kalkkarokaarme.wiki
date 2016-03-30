**Testitapauksen suunnittelija**: villevei

**Testitapauksen hyväksyjä**: _________

**Luontipvm** : 23.03.2016

## Päivityshistoria

versio 1.1 - xx.03.2016 - villevei - xxxxxx...

versio 1.0 - xx.xx.xxxx -

versio 0.1 - xx.xx.xxxx - 

**Testin kuvaus**

Testataan vaihtaako ohjelma puhelun laadun jokaisella internetin nopeudella sulavasti, ilman että puhelu katkeaa tai ettei se puskuroi liian kauaa. 

## Testin tavoite

Testataan, että vaihtaako sovellus videon laadun alle kolmessa sekunnissa jokaisella internetin nopeudella.

## Linkit

**Vaatimus**: Asiakkaan videopuhelun laadunvaihdon pitää suorittua, ilman että videopuhelu katkeaa/pysähtyy.

**Käyttötapaus**: Videopuhelu? xxx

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