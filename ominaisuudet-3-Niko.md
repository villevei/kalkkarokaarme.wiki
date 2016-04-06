# Ominaisuus Rekisteröityminen

* Ominaisuuden vastuuhenkilö: Niko Tamminen
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Sovellukseen rekisteröityminen. Jossa kysytään etu- ja sukunimi, sähköposti, puhelinnumero, kotiosoite etc..


### Käyttötapaukset (Use Cases)


* [Use Case 1](https://www.lucidchart.com/invitations/accept/a22750ba-034d-48b8-938c-794153c3da57)
* [Use Case 1](https://www.lucidchart.com/invitations/accept/a22750ba-034d-48b8-938c-794153c3da57)

### Testitapaukset

* [Testitapaus](https://github.com/villevei/kalkkarokaarme/wiki/Testitapaus-Niko)



### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan helpon kirjautumis pohjan.
* Käyttäjänä haluan että voin kirjautua sisään myös facebookilla
* Käyttäjänä haluan yksinkertaisen käyttöliittymän
* Käyttäjänä haluan että rekisteröityminen onnistuisi suomenkielellä
* Käyttäjänä haluan että tietoni ovat turvassa

### Käyttöliittymänäkymä/mock

![](http://i.imgur.com/GWCOXjE.png?1)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Selkeät kentät mihin laittaa mitäkin tietoa
* Jokaisen täytettävän kentän oikeaan yläkulmaan kysymysmerkki iconi josta tulee selitys mitä kyseiseen kenttään laitetaan
* Salasana kysytään käyttäjältä kaksi kertaa rekisteröitymis vaiheessa


### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Tiedot täytyy tallentaa käyttäen TCP protokolla turvallisuuden parantamiseksi
* Servereitten täytyy kestää n. 100 rekisteröitymistä samaan aikaan
* Servereitten täytyy selvitä n. 10 000 käyttäjästä samanaikaisesti sovelluksessa

### Ominaisuuteen liittyvät rajaukset

* Tietojen täytyy tallentua tietokantaan
* Jos salasana ei ole sama molemmissa salasana kentissä tulee siitä ilmoitus
*


### Testauksessa huomioitavaa:

* Yksinkertainen käyttöliittymä
* 


### Aikataulu/Roadmap

