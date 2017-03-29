### Testitapaus ID  : TETA001

  * Testitapauksen suunnittelija: Joona Hautamäki
  * Testitapauksen hyväksyjä: Joona Hautamäki
  * Luontipvm : 29.03.2017

### Päivityshistoria

* versio 0.1 - 29.03.2017 - Joona Hautamäki - testitapaus luotu

### Testitapauksen kuvaus

Suoritettujen kohtien raksittaminen ja sen ilmentyminen palvelussa muille

### Lähde testille
Testi suunniteltu [ominaisuus 1:lle](https://github.com/K1647/TTOS0100/wiki/Ominaisuus1)
* kohtia voi raksittaa, jotta voidaan seurata edistymistä

### Alkutilanne (Pre-state): 

* Käyttäjätunnukset palveluun
* Jokin versio opinnäytetyöstä

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Kirjautuu palveluun | Kirjautuminen onnistuu ja etusivu aukeaa 
 2. Lataa opinnäytetyön sivulle | Tiedosta menee perille ja ilmoitus onnistuneesta latauksesta 
 3. Suoritettujen kohtien raksittaminen ja tallentaminen | Raksitetut kohdat tallentuu ja tieto menee ohjaajalle
 4. Tieto ohjaajalle | Raksitetut tiedot näkyy ohjaajan sivuilla 

### Testin lopputilanne (End-State)

* Kaikki toimii odotetusti eli kohtien raksittaminen, tallentaminen ja sen ilmentyminen ohjaajalle

### Testin "tuomio"/tulos (**Pass**/Fail Criteria):

* PASS: Tapahtumat tallentuu ja näkyy kaikille osapuolille
* FAIL: Tieto ei tallenu tai näy ohjaajalle taikka opiskelijalle