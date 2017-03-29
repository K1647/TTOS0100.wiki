### Testitapaus ID  : TETA005

  * Testitapauksen suunnittelija: Joona Hautamäki
  * Testitapauksen hyväksyjä: Joona Hautamäki
  * Luontipvm : 29.03.2017

### Päivityshistoria

* versio 0.1 - 29.03.2017 - Joona Hautamäki - testitapaus luotu

### Testitapauksen kuvaus

Aikatauluun vain ohjaaja pääsee lisäämään/muokkaamaan päivämääriä.

### Lähde testille
Testi suunniteltu [KAYQ001](https://github.com/K1647/TTOS0100/wiki/Vaatimusmaarittely#tuotteen-yleisi%C3%A4-toiminnallisia-vaatimuksia):lle
* Vain ohjaaja voi lisätä/muokata aikataulua, lisätä/muokata päivämääriä

### Alkutilanne (Pre-state): 

* Ohjaaja ja opiskelija sopineet seuraavista päivämääristä

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Ohjaaja kirjautuu palveluun | Kirjautuminen onnistuu ja etusivu aukeaa
 2. Avaa aikataulu-sivun | Ohjaaja pääsee onnistuneesti sivulle
 3. Ohjaaja lisää sovitut päivämäärät | Päivämäärät tallentuu palveluun
 4. Ohjaaja muokkaa väärin ilmoittamaa päivämäärää | Muokkaus tallentuu
 5. Palvelusta ilmoitus opiskelijalle lisäyksistä | Ilmoitus menee perille
 6. Ohjaaja kirjautuu ulos | Ulos kirjautuminen onnistuu
 7. Opiskelija kirjautuu palveluun | Kirjautuminen onnistuu ja etusivu aukeaa
 8. Avaa aikataulu-sivun | Opiskelija pääsee onnistuneesti sivulle
 9. Opiskelija muokkaa/lisää päivämääriä | Muokkaus/lisääminen ei onnistu koska ei ole ohjaaja
 10. Opiskelija kirjautuu ulos | Ulos kirjautuminen onnistuu

### Testin lopputilanne (End-State)

* Kaikki toimii odotetusti eli vain ohjaaja pystyy lisäämään/muokkaamaan päivämääriä.
* Opiskelija vain näkee asetetut/muokatut päivämäärät ja saa ilmoituksen niiden tapahtumista

### Testin "tuomio"/tulos (**Pass**/Fail Criteria):

* PASS: Vain ohjaaja voi tehdä aikatauluun muutoksia
* FAIL: Opiskelija voi tehdä aikatauluun muutoksia