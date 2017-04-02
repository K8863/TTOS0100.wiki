# Vaatimusmäärittely


## Sisällysluettelo

* [Johdatus](#johdatus)
* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-ja-profiilikuvaukset)
* [Asiakaspolku](#asiakaspolku)
* [Yleiset käyttötapaukset](#yleiset-k%C3%A4ytt%C3%B6tapaukset)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset)
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

### Palvelukuvaus

Asiakas haluaa nykyistä paremman työkalun opiskelijoiden opinnäytetöiden arviointiin. Tällä hetkellä manuaalinen ja työläs arviointiprosessi voisi ideaalisesti olla hyvinkin automatisoitu ja yksinkertainen.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen. 

### Vaatimusmäärittelyn toimittaja

Ensimmäisen vuoden ohjelmistotekniikkaopiskelija Niia Neuvonen, K8863.

## Asiakastarina

Opiskelija palauttaa vastavalmistuneen opinnäytetyönsä arviointisovellukseen. Hän saa sähköpostiinsa ilmoituksen, kun arvioijat ovat lukeneet opinnäytetyön. Opiskelija palaa arviointisovellukseen ja lukee arvioijien jättämät kommentit ja parannusehdotukset. Hän tekee työhönsä tarvittavat muutokset ja palauttaa päivitetyn version arviointisovellukseen. Hän saa sähköpostiinsa ilmoituksen, kun valmis opinnäytetyö on arvioitu.

## Sidosryhmät ja profiilikuvaukset

![](https://i.imgur.com/CZrwMCS.png)

* **Opiskelijat**, joilla on opinnäytetyön tekeminen edessä tai vaiheessa. Käyttävät palvelua opinnäytetöiden arvioitavaksi palauttamiseen sekä niiden itse- ja vertaisarviointiin.
    * [Profiilikuvaus 1 - Opiskelija Jarkko](https://github.com/K8863/TTOS0100/wiki/Profiili-1-Opiskelija)
    * [Profiilikuvaus 2 - Vertainen Maikku](https://github.com/K8863/TTOS0100/wiki/Profiili-2-Vertainen)

* **Koulutusvastaava**, joka hyväksyy opinnäytetyön aiheen, määrää työlle ohjaajat ja arvioi työn.
    * [Profiilikuvaus 3 - Koulutusvastaava Taavetti](https://github.com/K8863/TTOS0100/wiki/Profiili-3-Koulutusvastaava)

* **Ohjaajat**, jotka ohjaavat opinnäytetyön etenemistä ja osallistuvat sen arviointiin.
    * [Profiilikuvaus 4 - Ohjaaja 1 Mauri](https://github.com/K8863/TTOS0100/wiki/Profiili-4-Ohjaaja-1)
    * [Profiilikuvaus 5 - Ohjaaja 2 Ari](https://github.com/K8863/TTOS0100/wiki/Profiili-5-Ohjaaja-2)

* **Tilaaja**
    * [Profiilikuvaus 6 - Tilaaja Pertti](https://github.com/K8863/TTOS0100/wiki/Profiili-6-Tilaaja)

## Asiakaspolku

Opiskelija Jarkon asiakaspolku. 

![](http://i.imgur.com/xJkky8n.png)

## Yleiset käyttötapaukset

* [Käyttötapaus 1 - Sisäänkirjautuminen](https://github.com/K8863/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-1-Sis%C3%A4%C3%A4nkirjautuminen) 
* [Käyttötapaus 2 - Arviointi](https://github.com/K8863/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-2-Arviointi)

## Palveluun liittyvät toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TV001 | Palvelu lähettää arvioijille automaattisesti sähköposti-ilmoituksen, kun opinnäytetyö on arvioitavissa | 
| TV002 | Palvelu lähettää osapuolille automaattisesti sähköposti-ilmoituksen, kun opinnäytetyöstä on saatavilla arvioita | 
| TV003 | Palveluun voi kirjautua oppilaitoksen tunnuksilla | 
| TV004 | Käyttäjä kirjataan ulos palvelusta tunnin epäaktiivisuuden jälkeen | 
| TV005 | Arvioita eivät voi lukea ulkopuoliset | 
| TV006 | Opinnäytetyön arvioijia pitää pystyä muuttamaan, jos ne vaihtuvat | 
| TV007 | Opinnäytetyö pitää pystyä lataamaan palveluun | 
| TV008 | Opinnäytetyö pitää olla luettavissa palvelussa | 
| TV009 | Opinnäytetyö pitää pystyä poistamaan järjestelmästä | 
| TV010 | Arviot ovat näkyvillä palvelussa asianomaisille | 

## Palveluun liittyvät ei-toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| ET001 | Toimii yleisimmillä Internet-selaimilla | 
| ET002 | Toimii mobiililaitteilla | 
| ET003 | Palvelu on saatavilla suomeksi, ruotsiksi ja englanniksi | 
| ET004 | Yksinkertainen ja helppokäyttöinen käyttöliittymä | 
| ET005 | Toimii LabraNetin ulkopuolella | 

### Tietoturvavaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TT001 | Käyttää salattua HTTPS-yhteyttä | 
| TT002 | Käyttäjätietoja pystyy muuttamaan ainoastaan oppilaitoksen sisäverkossa | 

### Suorituskykyvaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| SK001 | Ruuhkanhallinta | 
| SK002 | Arvion tallentaminen saa kestää enintään 10 sekuntia | 

## Palvelu MockUp-prototyyppi

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)

## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

## Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 

## Lähteet

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely | https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely | 

