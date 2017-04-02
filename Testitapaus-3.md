# Opinnäytetyön arviointi

## Tunnus: TC003

* Suunnittelija: Niia Neuvonen
* Hyväksyjä: Niia Neuvonen
* Päivämäärä: 2.4.2017

### Kuvaus ja tavoite

* Tarkistetaan, että opinnäytetyö voidaan arvioida

### Lähteet testille

* [Käyttötapaus 2 - Arviointi](https://github.com/K8863/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-2-Arviointi)
* [Ominaisuus 2 - Opinnäytetyön arviointi](https://github.com/K8863/TTOS0100/wiki/Ominaisuus-2)
* Vaatimukset:
    * TV001 - Palvelu lähettää arvioijille automaattisesti sähköposti-ilmoituksen, kun opinnäytetyö on arvioitavissa
    * TV008 - Opinnäytetyö pitää olla luettavissa palvelussa
    * SK002 - Arvion tallentaminen saa kestää enintään 10 sekuntia

## Testi

### Alkutilanne

* Opiskelija on lisännyt opinnäytetyön palveluun
* Arvioija on saanut siitä sähköposti-ilmoituksen
* Palveluun on kirjauduttu arvioijan tunnuksilla
* Opinnäytetyö löytyy palvelusta

### Testiaskeleet

| Askel | Odotettu tulos |
|:-:|:-:|
| Valitaan haluttu opinnäytetyö etusivulta | Opinnäytetyön arviointisivu aukeaa |
| Annetaan työn eri osa-alueille numeroarvosanat |  |
| Tallennetaan arviointi | Arviointi tallentuu palveluun, palataan etusivulle |

### Lopputilanne

* Arviointi on tallennettu palveluun
* Opiskelijalle lähetetään ilmoitus sähköpostilla

### Onnistumiskriteerit

* PASS: arviointi tallennettiin palveluun
* PASS: tallentaminen kesti enintään 10 sekuntia
* PASS: opiskelija sai siitä tiedon sähköpostilla