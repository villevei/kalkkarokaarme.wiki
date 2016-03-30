# Testitapaus ID : TCID1234

    Testitapauksen suunnittelija: Laura Kesäniemi
    Testitapauksen hyväksyjä: 
    Luontipvm : 30.03.2016



Testin kuvaus

esim 1: Testataan että käyttäjä voi luoda uuden yhteystiedon



esim 1: Tarkistetaan että luodessa uuden yhteystiedon, yhteystieto tallentuu kontakteihin tallenna nappia painamalla


*   Vaatimus: REQID10202 Asiakas voi luoda uuden käyttäjän
*   Käyttötapaus: UC12345
*   Ominaisuus: XXXXX

Alkutilanne (Pre-state):

Asiakkaalla on kontaktilista johon voi luoda uuden yhteystiedon


Testiaskel 	Odotettu tulos
1. Aseta palvelun kuormitus 	

Testiaskel 	Odotettu tulos
1. Aseta kosteuden hälytysraja 50%:iin 	Hälytysraja muuttuu näytöllä
2. Nosta kosteus yli 50%:in 	Järjestelmä lähettää hälytyksen käyttäjälle
3. Laske kosteus alle 50%:in 	Järjesteläm lähettää hälytyksen peruutuksen




Testin lopputilanne (End-State)

esim 1:
Jokainen yhteystiedon lisääminen onnistuu

esim 2:

    Yhteystiedot tallentuu kontaktilistaan

Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Kirjaantumiseen kului aikaa > 3 sekuntia

esim 2:

PASS: hälytysrajan pystyi asettamaan ja hälytys lähetettiin määriteltyyn numeroon rajan ylittyessä

FAIL: hälytystä ei lähetetty