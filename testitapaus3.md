### Testitapaus ID  : TETA003

  * Testitapauksen suunnittelija: Joona Hautamäki
  * Testitapauksen hyväksyjä: Joona Hautamäki
  * Luontipvm : 29.03.2017

### Päivityshistoria

* versio 0.1 - 29.03.2017 - Joona Hautamäki - testitapaus luotu

### Testitapauksen kuvaus

Palveluun ei voi ladata muuta kuin erikseen ilmoitettuja tiedostoja

### Lähde testille
Testi suunniteltu [OMIQ002](https://github.com/K1647/TTOS0100/wiki/Vaatimusmaarittely#tuotteen-yleisi%C3%A4-toiminnallisia-vaatimuksia):lle
* palveluun ei voi ladata kuin tietyn muotoisia tiedostoja, jotta ei voi huijata edistymistä

### Alkutilanne (Pre-state): 

* Ei työtä palvelussa

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Kirjautuu palveluun | Kirjautuminen onnistuu ja etusivu aukeaa
 2. Merkkaa suorituksia | Ei voi merkata suorituksia, koska työtä ei ole ladattu vielä 
 3. Lataa muun kuin työn sivulle | Tiedosto ei mene perille ja ilmoitus epäonnistuneesta latauksesta 
 4. Lataa hyväksytyn tiedoston | Tiedosto menee perille ja ilmoitus onnistuneesta latauksesta

### Testin lopputilanne (End-State)

* Kaikki toimii odotetusti eli vain oikea muotoisia tiedostoja voidaan ladata sivulle

### Testin "tuomio"/tulos (**Pass**/Fail Criteria):

* PASS: Sivuille ei voi ladata muuta kuin erikseen kerrottuja tiedostoja
* FAIL: Sivuille voi ladata muuta kuin erikseen kerrottuja tiedostoja