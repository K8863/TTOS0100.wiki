# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-ja-profiilikuvaukset)
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

### Palvelukuvaus

Asiakas haluaa nykyistä paremman työkalun opiskelijoiden opinnäytetöiden arviointiin. Tällä hetkellä manuaalinen ja työläs arviointiprosessi voisi ideaalisesti olla hyvinkin automatisoitu ja yksinkertainen.

### Vaatimusmäärittelytyön tilaaja

Jyväskylän ammattikorkeakoulun ICT-instituutin kyberturvallisuuslinjan koulutusvastaava Karo Saharinen. 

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
    * [Profiilikuvaus 4 - Ohjaaja Murray](https://github.com/K8863/TTOS0100/wiki/Profiili-4-Ohjaaja)

* **Tilaaja**
    * [Profiilikuvaus 5 - Tilaaja Pertti](https://github.com/K8863/TTOS0100/wiki/Profiili-5-Tilaaja)

## Asiakaspolku (Customer Journey)

Opiskelija saa tilaajalta opinnäytetyöaiheen. Opiskelija hyväksyttää aiheen koulutusvastaavalla, joka määrää työlle kaksi ohjaajaa.

Työn valmistuttua opiskelija palauttaa sen arviointipalveluun. Tilaaja, koulutusvastaava, molemmat ohjaajat sekä vertaisarvioija saavat ilmoituksen sähköpostiin ja käyvät arvioimassa työn.

Opiskelija saa sähköpostiin ilmoituksen ja käy lukemassa arvioinnit. Hän tekee työhönsä tarvittavat korjaukset arvioijien kommenttien ja parannusehdotusten pohjalta, ja palauttaa työn päivitetyn version arviointipalveluun.

Tämä kierros käydään läpi niin monta kertaa, kunnes opinnäytetyössä ei ole enää korjattavaa. Työn lopullinen versio arvioidaan ja arviointityökalu laskee sille painotetun keskiarvon. 

Kuva.


## Tuotteen yleisiä vaatimuksia ja rajoituksia

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| GENREQ001 | Vaatimus? | 
| GENREQ002 | Vaatimus? | 
| GENREQ003 | Vaatimus? |
| GENREQ004 | Vaatimus? | 
| GENREQ005 | Vaatimus? | 

## Yleiset käyttötapaukset (General Use Cases)

Palvelun kannalta tärkeät käyttötapaukset yhteiskuvassa (Use Case Diagram)

## Palveluun liittyvät toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TV001 | Vaatimus? | 
| TV002 | Vaatimus? | 
| TV003 | Vaatimus? | 
| TV004 | Vaatimus? | 
| TV005 | Vaatimus? | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| ET001 | Toimii yleisimmillä Internet-selaimilla | 
| ET002 | Toimii mobiililaitteilla | 
| ET003 | HTTPS | 

### Suorituskykyvaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Vaatimus? | 
| REQ00x | Vaatimus? | 
| REQ00x | Vaatimus? | 

### Luotettavuusvaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Vaatimus? | 
| REQ00x | Vaatimus? | 
| REQ00x | Vaatimus? | 

### Tietoturvavaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TT001 | Yhteyden tulee olla salattu | 
| TT002 | Vaatimus? | 
| TT003 | Vaatimus? | 

### Käytettävyysvaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Vaatimus? | 
| REQ00x | Vaatimus? | 
| REQ00x | Vaatimus? | 
| REQ00x | Vaatimus? | 
| REQ00x | Vaatimus? | 


## Palvelu MockUp-prototyyppi


qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)

## Tärkeimmät tunnistetut ominaisuudet (Features)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)

# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)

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

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

