# Testitapaus  - Kirjautuminen
Testitapaus ID : TCID1238
* Testitapauksen suunnittelija: phakala
* Testitapauksen hyväksyjä: phakala
* Luontipvm : 24.3.2015

#### Päivityshistoria

versio 1.0 - 23.3.2016 - phakala - testitapaus hyväksytty
versio 0.1 - 23.3.2016 - phakala - testitapaus luotu

### Testin kuvaus

Tarkistetaan että kirjautuminen ei vie yli 5s ja Facebook-kirjautuminen onnistuu.

### Testin tavoite

Testataan että sovelluksella ei mene kirjautumiseen liian pitkää aikaa ja että Facebook-tunnuksilla pääsee sovellukseen.

### Linkit

* Käyttötapaus: [usecase2](usecase2)
* Ominaisuus: [Ominaisuus1](Ominaisuus1)

### Alkutilanne (Pre-state):

Palvelu saavutettavissa, Pet Capsule-tunnukset luotu ja Facebook-tunnukset linkattu tunnuksiin, ajanottovalmius.

### Testiaskeleet (Test Steps)

* Avaa sovellus
* Kirjaudu Facebook-tunnuksilla, syötä tunnukset/salasana
* Mittaa kirjaantumiseen kuluva aika
* Kirjaudu ulos palvelusta

### Huomioitava testin aikana


* Huomioi: Kirjautuessa käyttäjän nimi tulee näkyviin päävalikkonäkymään.
* Huomioi: Kirjautuminen ei onnistu jos Facebook-tiliä ei ole linkitetty Pet Capsule-tunnuksiin

### Testin lopputilanne (End-State)

Kirjautuminen onnistui.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Onnistuneeseen kirjaantumiseen kului aikaa =< 5 sekuntia FAIL Onnistuneeseen kirjaantumiseen kului aikaa > 3 sekuntia