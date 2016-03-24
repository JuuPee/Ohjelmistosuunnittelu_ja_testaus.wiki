### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: JuuPee
  * Testitapauksen hyväksyjä: JuuPee
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 1.0 - 24.3.2016 - JuuPee - testitapaus hyväksytty
* versio 0.1 - 24.3.2016 - JuuPee - testitapaus luotu

### Testin kuvaus

Tarkista että sinko ei ammu liian kovaa, mutta samalla tarkasti.

### Testin tavoite

Tarkistetaan, että sinko toimii suunnitellusti. Sinkoa on testattava valvotuissa olosuhteissa.

### Linkit

  * Vaatimus: [REQID0001]() Nakkisingon on oltava tarpeeksi tarkka.
  * Vaatimus: [REQID0002]() Nakkisingon on oltava tarpeeksi voimakas, mutta ei liian voimakas.
  * Käyttötapaus: [Nakkisinko(use-case)](https://github.com/JuuPee/Ohjelmistosuunnittelu_ja_testaus/wiki/Nakkisinko-(use-case))
  * Ominaisuus: [Ominaisuus - Lisälaitteiden ohjaustoiminto]([https://github.com/JuuPee/Ohjelmistosuunnittelu_ja_testaus/wiki/T%C3%A4rkeimm%C3%A4t-ominaisuudet-%22Lis%C3%A4laitteiden-ohjaustoiminto%22)

### Alkutilanne (Pre-state): 

Sinko on käytettävissä, nopeuden ja tarkkuuden mittarit ovat paikoillaan ja toiminnassa, sinko on laukaisuvalmis.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet singon voimakkuusasteilla 50% ja 100%
 1. Aseta singon voimakkuus
 2. Mittaa mopeus ja tarkkuus
 3. Palauta sinko alkutilaan/ammuntavalmiiksi

### Huomioitava testin aikana

esim
 * *Huomioi:*  Singon ammuksen nopeus ei saa ylittää 100 km/h
 * *Huomioi:*  Singon on osuttava määritettyyn maalin 10 metrin päästä


### Testin lopputilanne (End-State)

 - Jokainen ammunta onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Singon nopeus ja tarkkuus ovat riittävät 
FAIL Singon nopeutta ja tarkkuutta on säädettävä