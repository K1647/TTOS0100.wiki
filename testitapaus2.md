### Testitapaus ID  : TETA002

  * Testitapauksen suunnittelija: Joona Hautamäki
  * Testitapauksen hyväksyjä: Joona Hautamäki
  * Luontipvm : 29.03.2017

### Päivityshistoria

* versio 0.1 - 29.03.2017 - Joona Hautamäki - testitapaus luotu

### Testitapauksen kuvaus

Suorituksia ei voi merkata ennen kuin opinnäytetyö on ladattu palveluun

### Lähde testille
Testi suunniteltu [OMIQ001](https://github.com/K1647/TTOS0100/wiki/Vaatimusmaarittely#tuotteen-yleisi%C3%A4-toiminnallisia-vaatimuksia):lle
* suorituksia ei voi merkataa ilman opinnäytetyö, jotta ei voi huijata edistymistä

### Alkutilanne (Pre-state): 

* Ei työtä palvelussa
* Tallennettu eri muotoinen tiedosto kuin vaaditaan

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Kirjautuu palveluun | Kirjautuminen onnistuu ja etusivu aukeaa
 2. Merkkaa suorituksia | Ei voi merkata suorituksia, koska työtä ei ole ladattu vielä 
 3. Lataa muun kuin työn sivulle | Tiedosto menee perille ja ilmoitus onnistuneesta latauksesta 
 4. Suorituksien merkkaaminen ja tallentaminen | Ei onnistu koska oikean muotoista tiedosta ei ole sivuilla

### Testin lopputilanne (End-State)

* Kaikki toimii odotetusti eli suoritusten merkkaaminen ei onnistu ilman oikea muotoista tiedostoa

### Testin "tuomio"/tulos (**Pass**/Fail Criteria):

* PASS: Suorituskia ei voi merkata ilman opinnäytetyötä
* FAIL: Suorituksia voi merkata vaikka sivuille ei ole laitettu mitään