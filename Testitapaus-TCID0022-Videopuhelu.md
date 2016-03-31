### Testitapaus ID  : TCID0022

  * Testitapauksen suunnittelija: Jaakko Pöyhönen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Jaakko Pöyhönen - testitapaus luotu

### Testin kuvaus

* Testataan ettei videopuhelun latautuminen kestä yli 10 s.

### Testin tavoite

* Testataan että videopuhelun aloittaminen on tarpeeksi nopeaa.

### Linkit

  * Vaatimus: [Videopuhelu ominaisuus](Videopuhelu ominaisuus) Videopuhelun latautuminen saa kestää enintään 10 s.
  * Käyttötapaus: [Videopuhelun aloitus](Videopuhelun aloitus)
  * Ominaisuus: [Videopuhelu ominaisuus](Videopuhelu ominaisuus)

### Alkutilanne (Pre-state): 

* Kirjauduttu sisään mobiilisovellukseen, Soita videopuhelu -valikossa, ajanmittaus mahdollista.

### Testiaskeleet (Test Steps)

 1. Valitaan lemmikki (lemmikkien selaus pyyhkäisemällä).
 2. Painetaan Soita -painiketta.
 3. Painetaan Lopeta -painiketta.

### Huomioitava testin aikana

 * *Huomioi:* Videopuhelu näkymä ilmestyy välittömästi.
 * *Huomioi:* Lataus animaatio videokuvan latautuessa.

### Testin lopputilanne (End-State)

 - Jokainen videopuhelun aloitus onnistui.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS Videopuhelun latautumiseen meni =< 10 sekuntia
* FAIL Videopuhelun latautumiseen meni  > 10 sekuntia