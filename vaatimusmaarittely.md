# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](https://github.com/aleksimanninen/k2344/wiki/vaatimusmaarittely#julkaisun-suunnitelma)
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Tilaaja Eli Karo Saharinen on tehnyt tilauksen, missä hän pyytää suunnittelemaan uuden järjestelmän opinnäytetyön arviointia varten.


### Palvelukuvaus
Asiakas eli tässä tapauksessa Oppilas haluaa mahdollisimman yksinkertaisen ja automatisoidun järjestelmän johon hän voi palauttaa Opinnäytetyöehtotuksen. Ensimmäinen vaihe on että, Oppilas palauttaa työnsä järjestelmään josta se lähtee automaattisesti eteenpäin. Ensiksi Koulutusvastaava käy sen läpi , jonka täytyy hyväksyä työ.
 Seuraavaksi työ menee eteenpäin kahdelle ohjaajalle. Opiskelija käy ohjaajan (1) kanssa korjaus- ja parannusehdotuksia yhdessä läpi. Kunnes saavutetaan paras mahdollinen versio, sitten se lähetetään järjestelmässä ohjaajalle (2) joka lukee sen vielä läpi ja tekee tarvittavat korjauset. Opiskelija korjaa viimeiset virheet ja lähettää version 1.0 arvioitavaksi. Arviointijärjestelmä lähettää kaikki tarvittavat sähköpostit, linkit ja arviointitehtävät eteepäin muille osakkaille.


### Vaatimusmäärittelytyön tilaaja

Karo Saharinen , Narsuman ja Paavo Nelimarkka

### Vaatimusmäärittelyn toimittaja

Aleksi Manninen

## Asiakastarina
[Touchpoint](http://i.imgur.com/wS06jmj.png)


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
[Täältä löytyy profiilikuvaukset](Profiilikuvaukset)


## Sidosryhmäkuva (Stakeholder map)

![](http://i.imgur.com/vl3OVBf.jpg)

## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/LrQRSM4.jpg)

##Touchpoint (Tarttumapinta)
[Touchpoint kuva](http://i.imgur.com/wS06jmj.png)

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)




| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)

| Id | Käyttötapaukset |
|:-:|:-:|
| Käyttötapaus 1 | [Käyttötapaus1](Käyttötapaus-1) |
| Käyttötapaus 2 | [Käyttötapaus2](Käyttötapaus-2) |




## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Opiskelija-tunnuksilla järjestelmään kirjautuminen | Käytettävyys | Ohjelmoija | 
| REQ002 | Opettaja ei voi käyttää palvelua ilman tunnuksia | Tietoturva | Ohjelmoija | 
| REQ003 | Opiskelija voi seurata prosessin etenemistä | Käytettävyys | Ohjelmoija | 
| REQ004 | Opettaja voi seurata prosessin etenemistä | Käytettävyys | Ohjelmoija | 
| REQ005 | Asiakas voi kirjautua ilman tunnuksia | Käytettävyys | Ohjemoija/Ylläpitäjä |
| REQ006 | Kutsulinkit lähtevät automaattisesti opettajille | Käytettävyys | Ohjelmoija | 
| REQ007 | Kutsulinkit lähtevät automaattisesti asiakkaalle | Käytettävyys | Ohjelmoija | 
| REQ008 | Kutsulinkit lähtevät automaatisesti vertaiselle | Käytettävyys | Ohjelmoija | 
| REQ009 | Arvioinnin ollessa valmis tieto kaikille osapuolille | Käytettävyys | Ohjelmoija | 
| REQ010 | Linkit poistuvat käytöstä kun arviointi valmis | Käytettävyys | Ohjelmoija | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Palvelua ei voi käyttää ilman tunnuksia | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Kevyt käyttää | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaste-aika tarpeeksi pieni | Suorituskyky | Kuka vastaa | 


### Luotettavuus?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Tietokanta varmuuskopiotu | Luotettavuus | Ylläpitäjä | 
| REQ00x | Ei mainoksia | Luotettavuus |  | 
| REQ00x | x | Luotettavuus | Kuka vastaa | 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | HTTPS Salaus | Tietoturva | Ohjelmoija | 
| REQ00x | x | Tietoturva | Kuka vastaa | 


### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Päivitettävyys | Käytettävyys | Ohjelmoija | 
| REQ00x | Monialusta-tuki | Käytettävyys | Ohjelmoija | 
| REQ00x | Dynaaminen rakenne | Käytettävyys | Ohjelmoija | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi




[Prototyyppi](https://ninjastorage.blob.core.windows.net/html/39TXJ/index.html#013d6db7-d949-3ba6-1d7a-ea21dc72dbb8)
Avaa uudessa välilehdessä!


## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet




*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

