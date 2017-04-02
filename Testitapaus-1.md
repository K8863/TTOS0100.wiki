# Palveluun kirjautuminen

## Tunnus: TC001

* Suunnittelija: Niia Neuvonen
* Hyväksyjä: Niia Neuvonen
* Päivämäärä: 2.4.2017

### Kuvaus ja tavoite

* Tarkistetaan, että palveluun voidaan kirjautua sisään
* Tarkistetaan, ettei palveluun voida kirjautua virheellisillä tunnuksilla

### Lähteet testille

* [Käyttötapaus 1 - Sisäänkirjautuminen](https://github.com/K8863/TTOS0100/wiki/K%C3%A4ytt%C3%B6tapaus-1-Sis%C3%A4%C3%A4nkirjautuminen)
* [Ominaisuus 1 - Sisäänkirjautuminen](https://github.com/K8863/TTOS0100/wiki/Ominaisuus-1)
* Vaatimus: TV003 - Palveluun voi kirjautua oppilaitoksen tunnuksilla

## Testi

### Alkutilanne

* Palvelun kirjautumissivu on saatavilla

### Testiaskeleet

| Askel | Odotettu tulos |
|:-:|:-:|
| Syötetään käyttäjätunnus | |
| Painetaan "Kirjaudu sisään" -painiketta | Palvelu pyytää salasanaa |
| Syötetään salasana | |
| Painetaan "Kirjaudu sisään" -painiketta | Palveluun kirjautuminen onnistuu ja pääsivu avautuu |

### Lopputilanne

* Palveluun on kirjauduttu oikealla käyttäjätunnuksella ja salasanalla

### Onnistumiskriteerit

* PASS: palveluun on kirjauduttu sisään
* PASS: palvelu ei sallinut sisäänkirjautumista virheellisillä tunnuksilla