### Testitapaus ID  : TCID1235

  * Testitapauksen suunnittelija: Marko Polo
  * Testitapauksen hyväksyjä: Mikko Polo
  * Luontipvm : 24.3.2017

### Päivityshistoria

* versio 0.1 - 26.0x.20xx - Marko Polo - testitapaus luotu

### Testitapauksen kuvaus

Pyritään tarkastamaan onko palautetta mahdollista muokata

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* Ominaisuus 1 pohjalta, eli arviointi

### Alkutilanne (Pre-state): 

* Palaute täytyy olla jo annettu, jotta sitä voidaan yrittää muokata

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Käyttäjä kirjautuu palveluun
 2. Käyttäjä menee arvio sivulle. 
 3. Käyttäjä muokkaa jo antamaansa arviota , esim numero tai kommentteja. 
 4. Käyttäjä tallentaan muokkaamansa arvion.
 5. Käyttäjä kirjautuu ulos ja sen jälkeen takaisin sisään
 6. Käyttäjä menee arvio sivulle uudellee ja katsoo onko muutos tallentunut. 
 7. Käyttäjä huomaa että arvioinnin muokkaus on onnistunut ja kirjautuu pihalle 
  
 
### Huomioitava testin aikana

* Palautteen tallentaminen täytyy onnistua jotta muokkaus toimii.

### Testin lopputilanne (End-State)
* Käyttäjä voi muokata antamaansa arviota jälkikäteen

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Jos palautteen muokkaus onnistuu ja muut käyttäjät näkevät muokkauksen
* FAIL: Jos palauteen muokkaus epäonnistu