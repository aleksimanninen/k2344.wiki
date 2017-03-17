## Tunnusten luominen

Tässä käsitellään kuinka voit luoda itsellesi uudet tunnukset palveluun

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




###Laatija	Aleksi Manninen

  * 10.3.2017 / Versio v0.9	
  * Prosessi	Kuvataan mihin prosessiin käyttötapaus kuuluu.
  * Esim. Asiakastietojen käsittelyprosessi.
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	 Opiskelija   (Kaikki oikeudet)
  * rooli 2	 Ohjaaja   (Kaikki oikeudet)
  * rooli 3	 Tilaaja	(Kaikki oikeudet)

### Esitiedot/ehdot	

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä kirjautuu järjestelmään.
  * 2	Etusivulla on linkki josta pääsee tekemään itselleen uuden tunnukset.
  * 3	Sivulla täytetään kysytyt kohdat ja järjestelmä luo käyttäjälle uudet tunnukset salasanan kanssa.
  * 4   Salasana tulee sähköpostiin ja voit kirjautua järjestelmään uusilla tunnuksillasi. 
  * 5 Järjestelmä tallentaa hyväksytyt osoitetiedot kantaan ja ilmoittaa käyttäjälle tietojen tallennuksen onnistumisesta.
  * (P1)
  * Järjetelmästä antaa uuden salasanan kun, käy luomassa uuden käyttäjän jo olemassa olevalla tunnuksella.(Sähköpostilla)

### Poikkeukset
 
   * P1	Salasanan käyttöönotto
Järjestelmä ilmoittaa uuden salasanan sähköpostiin, jos linkkiä uuteen salasanaa ei aktivoida kirjatumalla viikon kuluessa, salasana poistuu käytöstä ja käyttäjä joutuu rekisteröitymään uudelleen.

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2 Sähköposti on jo käytössä
Järjestelmä ilmoittaa tunnuksia tehtäessä että sähköposti on varattu ja palauttaa samalla unohtuneen salasanan sähköpostiin uudelleen kirjautumista varten

	
### Lopputulos	

Lopputuloksena on ,että käyttäjä voi luoda uudet tunnukset ja voi kirjautua niillä palveluun.
Myös salasanan vaihto ja sen palautus on mahdollista.
	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

 Muutoksia tehdään n.10/päivässä



