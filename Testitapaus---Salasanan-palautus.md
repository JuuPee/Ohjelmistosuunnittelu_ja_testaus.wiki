### Testitapaus : Salasanan palautus

  * Testitapauksen suunnittelija: phakala
  * Testitapauksen hyväksyjä: phakala
  * Luontipvm : 23.3.2016

### Päivityshistoria

* versio 1.0 - 23.3.2016 - phakala - testitapaus hyväksytty
* versio 0.1 - 23.3.2016 - phakala - testitapaus luotu

### Testin kuvaus

Testataan mobiilisovelluksen salasanan palautus-toimintoa.

### Testin tavoite

Tarkistetaan, että mahdollinen unohtunut salasana saadaan palautettua käyttäjän sähköpostiin sovelluksen kirjatumisen yhteydessä.

### Linkit
  
  * Käyttötapaus: [Mobiilisovelluksen käyttöönotto](usecase3)
  * Ominaisuus: [Mobiilisovellus](Ominaisuus1)

### Alkutilanne (Pre-state): 

Palvelu käytössä, tunnukset luotu, sähköpostiosoite tiedossa.

### Testiaskeleet (Test Steps)

 1. Avaa sovellus
 2. Kirjautumisnäkymässä valitse "unohtuiko salasana"
 3. Syötä sähköpostiosoite kenttään ja paina lähetä
 4. Tarkista sähköposti, jossa uusi salasana palveluun
 5. Kirjaudu uudella salasanalla

### Huomioitava testin aikana

 * *Huomioi:* Salasanan lähetyksessä ei kestä liian pitkään (yli 30sek)
 * *Huomioi:* Muistutusikkuna kirjautuessa että vaihtaa salasanan heti

### Testin lopputilanne (End-State)

Uusi salasana saatiin lähetettyä ja kirjautumisen jälkeen vaihdettua

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Salasana saatu, kirjautuminen onnistui
FAIL Salasanaa ei saatu, kirjautuminen epäonnistui