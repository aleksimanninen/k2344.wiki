### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Marko Polo
  * Testitapauksen hyväksyjä: Mikko Polo
  * Luontipvm : 24.3.2017

### Päivityshistoria

* versio 0.1 - 26.0x.20xx - Marko Polo - testitapaus luotu

### Testitapauksen kuvaus

Pyritään testaamaan kuinka arviointi järjestelmä tallentaa jo annetut arvioinnit.

### Lähde testille

Käyttäjä käy antamassa palveluun oman arvionsa opinnäytetyöstä

* vaatimus,ominaisuus,

### Alkutilanne (Pre-state): 

* Valmiina täytyy olla tietokanta johon järjestelmä tallentaa annetut arvioinnit.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Käyttäjä kirjautuu sisään
 2. Käyttäjä antaan oman arvionsa järjestelmään ja tallentaa sen
 3. Käyttäjä kirjautuu ulos.
 4. Toinen käyttäjä kirjautuu sisään 
 5. Toinen käyttäjä näkee jo annetun palautteen järjestelmässä.
 6. Näin kaikki voivat tarkastella muiden antamia palauttteita ja ne pysyvät tallesssa 

 
### Huomioitava testin aikana

* Käyttäjän täytyy tallentaa palaute sen antamisen jälkeen, jotta se tallentuun

### Testin lopputilanne (End-State)

* Käyttäjä näkee että palaute on tallentunut järjestelmään ja se on tarkasteltavissa

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Muut käyttäjät näkevät muiden antamat palautteet
* FAIL: Jos muut käyttäjät eivät näe annettua palautetta