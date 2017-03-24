### Testitapaus ID  : TCID1238

  * Testitapauksen suunnittelija: Marko Polo
  * Testitapauksen hyväksyjä: Mikko Polo
  * Luontipvm : 26.0x.20xx

### Päivityshistoria

* versio 0.1 - 26.0x.20xx - MarkoPolo - testitapaus luotu

### Testitapauksen kuvaus

Testataan näyttääkö järjestelmä muiden antamat palautteet.

### Lähde testille

Testi on suunniteltu arviointi sivun tarkastelua varten


### Alkutilanne (Pre-state): 

* Muiden käyttäjien on täytynyt käydä antamassa muiden jo arvioita sivulle.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Käyttäjä kirjautuu järjestelmään. 
 2. Käyttäjä käy tarkastelemassa tuloksia. 
 3. Käyttäjä näkee muiden antamat arviot/tulokset. 
 4. Käyttäjä muokkaa omaa arviotaan ja tallentaa muutokset. 
 5. Käyttäjä 2 kirjautuu järjestelmään ja näkee tehdyt muutokset. 
 
 
### Huomioitava testin aikana

* Käyttäjän täytyy muistaan tallentaa tekemänsä muutokset järjestelmään

### Testin lopputilanne (End-State)

Käyttäjä voi muokata antamaansa palautetta ja tarkastella muiden antamia tuloksia

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Jos käyttäjä näkee muiden antamat arviot ja voi muokata omiaan
* FAIL: Jos käyttäjä ei näe muiden antamia arivoita ja ei voi muokata omiaan