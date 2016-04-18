# Ominaisuus Tutorial

* Ominaisuuden vastuuhenkilö: Niko Tamminen
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Asiakas luo tunnukset sovellukseen, jonka jälkeen näytölle tulee ehdotus tutoriaalista (joka siis selittää kaikki sovelluksen ominaisuudet käyttäjälle ja selittää miten ne toimivat) ja jos asiakas haluaa tutoriaalin tulee hänelle näkyviin lista kaikista ominaisuuksista, josta hän voi sitten valita mistä ominaisuusista hänelle näytetään tutorial.


### Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](https://www.lucidchart.com/invitations/accept/208e7182-051d-4f03-ba3c-b7a2a750949d)
* [Use Case 1](https://www.lucidchart.com/invitations/accept/208e7182-051d-4f03-ba3c-b7a2a750949d)


### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan tietoa sovelluksen ominaisuuksista aloittaessani sovelluksen käytön
* Käyttäjänä haluan yksinkertaisen tutorialin
* Käyttäjänä haluan että voin valita mistä ominaisuuksista haluan tietää lisää
* Ylläpitäjänä haluaisin että voin tehdä helposti muutoksia tutorialiin asiakaspalautteen myötä
* Käyttäjänä haluan että mitään tutorial sivuja ei ole pakko katsoa vaan ne voisi skipata
#3

### Käyttöliittymänäkymä/mock

![](https://openclipart.org/image/300px/svg_to_png/178764/1370010418.png&disposition=attachment)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Asiakas saa itse valita mistä ominaisuuksista haluaa lisätietoa
* Jokaisella tutorialin välilehdellä oltava exit painike, josta pääsee pois tutoriaalista

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Tutoriaalin täytyy toimia n. 1000 samanaikaisella käyttäjällä
* Tutorial ikkunoitten täytyy vaihtua 0.5s painalluksesta
* Tutorial ikkunan täytyy skaalautua älypuhelimesta -> tablettiin asti

### Ominaisuuteen liittyvät rajaukset

* Tutorial ikkunan on tultava näkyviin kaikille!
* Tutorial on suomeksi ja englanniksi


### Testauksessa huomioitavaa:

* Asiakkaiden palaute
* Tarviiko tutoriaalin muille kielille


### Aikataulu/Roadmap