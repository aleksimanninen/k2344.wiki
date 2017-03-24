### Testitapaus ID  : TCID1236

  * Testitapauksen suunnittelija: Marko Polo
  * Testitapauksen hyväksyjä: Mikko Polo
  * Luontipvm : 24.3.2017

### Päivityshistoria

* versio 0.1 - 26.0x.20xx - Marko Polo - testitapaus luotu

### Testitapauksen kuvaus

Pyritään testaamaan kuinka salasanan vaihto onnistuu

### Lähde testille

Testi on suunniteltu sitä varten jos käyttäjä unohtaan salasanansa.



### Alkutilanne (Pre-state): 

* Käyttäjällä pitää olla jo tunnus ja salasana

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Käyttäjä menee luo tunnukset sivulle 
 2. Käyttäjä täyttää kysytyt kohdat 
 3. Käyttäjä tallentaa muutokset
 4. Käyttäjä kirjautuu ulos 
 5. Käyttäjä käy sähköpostistaan katsomassa uuden salasanan 
 6. Käyttäjä kirjautuu järjestelmään käyttäen uutta salasanaan

 
### Huomioitava testin aikana

* Käyttäjän täytyy muistaa tallentaa muutoksen tunnusten luonti sivulla

### Testin lopputilanne (End-State)

* Käyttäjä voi kirjautua järjestelmään uudella salasanalla ilman ongelmia

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Jos salasanan muutoksen jälkeen käyttäjä voi kirjautua uudella salasanalla sisään
* FAIL: Jos salasanan vaihto epäonnistuu ja käyttäjä ei voi kirjautua järjestelmään