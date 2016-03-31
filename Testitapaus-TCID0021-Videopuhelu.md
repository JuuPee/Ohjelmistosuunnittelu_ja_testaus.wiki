### Testitapaus ID  : TCID0021

  * Testitapauksen suunnittelija: Jaakko Pöyhönen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Jaakko Pöyhönen - testitapaus luotu

### Testin kuvaus

* Testataan ettei sovelluksen etusivulta(sovellukseen kirjautuneena) videopuhelun aloittaminen vaadi yli kolmea painallusta.

### Testin tavoite

* Testataan että videopuhelun aloittaminen on tarpeeksi yksinkertaista. Testaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [Videopuhelu ominaisuus](Videopuhelu ominaisuus) Sovelluksen etusivulta(sovellukseen kirjautuneena) videopuhelun aloitus vaatii enintään kolme painallusta.
  * Käyttötapaus: [Videopuhelun aloitus](Videopuhelun aloitus)
  * Ominaisuus: [Videopuhelu ominaisuus](Videopuhelu ominaisuus)

### Alkutilanne (Pre-state): 

* Mobiilisovelluksen etusivulla, kirjauduttu sisään.

### Testiaskeleet (Test Steps)

 1. Painetaan Soita videopuhelu -painiketta.
 2. Valitaan lemmikki (lemmikkien selaus pyyhkäisemällä).
 3. Painetaan Soita -painiketta.

### Huomioitava testin aikana

 * *Huomioi:* Käyttäjällä voi olla useita lemmikkejä.


### Testin lopputilanne (End-State)

 - Jokainen videopuhelun aloitus onnistui.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS Videopuhelun aloittamiseen meni =< 3 painallusta
* FAIL Videopuhelun aloittamiseen meni  > 3 painallusta