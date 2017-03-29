### Testitapaus ID  : TETA004

  * Testitapauksen suunnittelija: Joona Hautamäki
  * Testitapauksen hyväksyjä: Joona Hautamäki
  * Luontipvm : 29.03.2017

### Päivityshistoria

* versio 0.1 - 29.03.2017 - Joona Hautamäki - testitapaus luotu

### Testitapauksen kuvaus

Arvioita ei voi merkata ennen kuin työ on merkattu täysin valmiiksi

### Lähde testille
Testi suunniteltu [OMIQ003](https://github.com/K1647/TTOS0100/wiki/Vaatimusmaarittely#tuotteen-yleisi%C3%A4-toiminnallisia-vaatimuksia):lle
* arvioita ei voi merkata ilman työn valmis statusta, jotta ei voi huijata työn edistymistä

### Alkutilanne (Pre-state): 

* Työ puoliksi valmiina palvelussa
* Valmis työ arvioitu mutta testin takia odottaa ulkona palvelustaa

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Kirjautuu palveluun | Kirjautuminen onnistuu ja etusivu aukeaa
 2. Lataa puoli valmiin työn | Ohjaaja tarkastaa työn ilmoittaa keskeneräiseksi 
 3. Opiskelija kokeilee arvioida työtään | Ei onnistu koska työn statuksena (kesken)
 4. Lataa valmiin työn | Ohjaaja tarkastaa työn ilmoittaa valmiiksi
 5. Opiskelija kokeilee arvioida työtään | Onnistuu koska työ valmis

### Testin lopputilanne (End-State)

* Kaikki toimii odotetusti eli arvioiden merkkaaminen ei onnistunut ilman valmis statusta
### Testin "tuomio"/tulos (**Pass**/Fail Criteria):

* PASS: Arvioita ei voi merkata ilman valmis statusta
* FAIL: Arvioita voi merkata vaikka työ kesken