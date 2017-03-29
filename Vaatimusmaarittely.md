* [Linkki etusivulle](Home)

# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/K1647/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/K1647/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/K1647/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/K1647/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp](https://github.com/K1647/TTOS0100/wiki/Vaatimusm%C3%A4%C3%A4rittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Karo tilasi opiskelijoilta palvelun, joka helpottaisi ja sähköistäisi opinnäytetyön arvioinnin. Karo on itse toteuttanut sivut, missä arviointia on helpompi katselmoida, mutta ei kunnollista käyttöliittymää.


### Palvelukuvaus

Opiskelija Meikäläinen on syöttänyt palveluun tilaajan antaman opinnäytetyön aiheen ja koulutusvastaava käy sen sielä, joko hyväksymässä tai muokkaamassa opinnäytetyön aihetta. Oppari eli opinnäytetyö etenee tästä eteenpäin ohjaaajille, ketkä valvovat ja ohjaavat opiskelijan etenemistä versioon 1.0. Kun oppari on valmis tulee arviointi osuus, missä tekijä antaa itsearvion, tekijän määrittelemä henkilö antaa vertaisarvion, opparin tilaaja antaa arvion ja molemmat ohjaajat antavat arvionsa. Arviot tallentaan, mistä ohjaajat sitten antavat palautetta tekijälle. Tämän jälkeen valmis oppari julkaistaan, ilmoitetaan tilaajalle loppuarviot ja opiskelija Meikäläinen saa tutkinnon AMK:sta. 

## Asiakastarina

### 1. Ohjaajan asiakastarina

Ohjaaja saa ilmoituksen, jossain sähköisessäpalvelussa koulutusvastaavalta, missä KV kertoo määrittämänsä opparin aiheen, tekijän, tilaajan ja ohjaajat. Ohjaaja merkkaa arviointijärjestelmään seuraavat tapaamisajat tekijän kanssa, jotta tekijä pääsee alkuun opparin kanssa. Tekijä ilmoittaa sovittuihin aikoihin palvelussa opparin etenemisestä tallentamalla sen sivuille mistä ohjaaja pääsee visuaalisesti näkemään sen etenemisen ja pystyy sen mukaan sopimaan seuraavia tapaamisia.

Kun tekijä ja ohjaaja ovat samaa mieltä siitä, että oppari valmiina arvioitavaksi, tekijä ilmoittaa ohjaajalle vertaisen kuka arvio työn ja ohjaaja lisää tämän järjestelmään. Ilmoitus valmiista työstä lähtee arvioitaville. Kun kaikki arviot on annettu, tulee ohjaajien vuoro antaa loppupalaute arvioiden ja omien mielipiteiden mukaan. Kun loppupalaute on käyty läpi, ohjaajat kuittaavat ja julkaisevat opparin. 

## Profiilit

* [Tilaaja](Tilaaja)
* [Hyvä ja paha oppilas](Hyvä-ja-paha-oppilas)
* [Paha peikko](Paha-peikko)
* [Ohjaajat](Ohjaaja-1-ja-2)
* [Koulutusvastaava](Koulutusvastaava)
* [Vertainen](Vertainen)

## Sidosryhmäkuva

![](https://i.gyazo.com/ef20e992199178c8be614af5a74d070d.png)

## Asiakaspolku 
### Kokonaiskuva
![](https://i.imgur.com/eqamAD0.png)
### Yksilöpolku
[Opiskelija](Yksilopolku-Opiskelija)

## Käyttötapauksia
### [Käyttötapaus 1: Työn etenimen arviointiin](Kayttotapaus1)
### [Käyttötapaus 2: Palveluun kirjautuminen](Kayttotapaus2)

## Palvelu MockUp-prototyyppi

![](https://i.gyazo.com/1229e7194ef60356edb7f11ae50d3a9e.png)

### [Linkki prototyyppiin](https://www.fluidui.com/editor/live/preview/p_6if1XfAtkRTW2SsFKhClgMOSf9t0TJu1.1487320029565)

## Touchpoint
![](https://i.gyazo.com/bd8bed0ddb28a567a977932d301688a2.png)  

## Tärkeimmät tunnistetut ominaisuudet (Features)
 * [Ominaisuus 1](Ominaisuus1)
 * [Ominaisuus 2](Ominaisuus2)
 * [Ominaisuus 3](Ominaisuus3)

## Testitapaukset

| Id | Selitys |
|:-:|:-:|
| [TETA001](https://github.com/K1647/TTOS0100/wiki/testitapaus1) | Edistymis testi |
| [TETA002](https://github.com/K1647/TTOS0100/wiki/testitapaus2) | Edistymis testi 2 |
| [TETA003](https://github.com/K1647/TTOS0100/wiki/testitapaus3) | Väärä tiedosto testi |
| [TETA004](https://github.com/K1647/TTOS0100/wiki/testitapaus4) | Valmis status testi |
| [TETA005](https://github.com/K1647/TTOS0100/wiki/testitapaus5) | Aikataulu testi |

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements) 

### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 


