### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Marko Polo
  * Testitapauksen hyväksyjä: Mikko Polo
  * Luontipvm : 24.3.2017

### Päivityshistoria

* versio 0.1 - 26.0x.20xx - MarkoPolo - testitapaus luotu

### Testitapauksen kuvaus

Pyritään testaamaan että tunnukset ovat käyttäjä kohtaisia

### Lähde testille

Testi o suunnitelmia luo tunnukset sivun pohjalta


### Alkutilanne (Pre-state): 

* Käyttäjällä täytyy olla jo valmiiksi tehdyt tunnukset.

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Käyttäjä 1 kirjautuu järjestelmään 
 2. Käyttäjä 2 menee kohtaan luo tunnukset ja koittaa muuttaa käyttäjän 1 salasanaa 
 3. Käyttäjä 2 ei tiedä Käyttäjä 1. kaikkia tietoja 
 4. Käyttäjä 2 ei voi muokata Käyttäjä 1. tietoja 
 5. Käyttäjä 2 kirjautuu ulos 

 
### Huomioitava testin aikana

* Jokaisella käyttäjällä täytyy olla henkilökohtaiset tunnukset ja oikeus muokata vain niitä

### Testin lopputilanne (End-State)

* Käyttäjä ei voi muokata muiden tietoja/tunnuksia

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Jos käyttäjä ei voi muokata muiden salasanaa tai tietoja
* FAIL: Jos käyttäjä voi muokata muiden salasanaa tai tietoja