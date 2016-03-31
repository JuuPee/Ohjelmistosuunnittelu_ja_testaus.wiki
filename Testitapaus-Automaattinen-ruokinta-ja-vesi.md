### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: JuuPee
  * Testitapauksen hyväksyjä: JuuPee
  * Luontipvm : 31.3.2016

### Päivityshistoria

* versio 1.0 - 31.3.2016 - JuuPee - testitapaus hyväksytty
* versio 0.1 - 31.3.2016 - JuuPee - testitapaus luotu

### Testin kuvaus

Tarkista että automaattinen ruokinta toimii halutulla tavalla, eli antaa oikeat määrät ruokaa oikeina aikoina.

### Testin tavoite

Tarkistetaan, että automaattinen ruokinta toimii halutusti. Sinkoa on testattava valvotuissa olosuhteissa.

### Linkit

  * Vaatimus: [REQID0001]() Nakkisingon on oltava tarpeeksi voimakas, mutta ei liian voimakas.
  * Käyttötapaus: [Nakkisinko](https://github.com/JuuPee/Ohjelmistosuunnittelu_ja_testaus/wiki/Nakkisinko-(use-case))
  * Ominaisuus: [Ominaisuus - Lisälaitteiden ohjaustoiminto](https://github.com/JuuPee/Ohjelmistosuunnittelu_ja_testaus/wiki/T%C3%A4rkeimm%C3%A4t-ominaisuudet-%22Lis%C3%A4laitteiden-ohjaustoiminto%22)

### Alkutilanne (Pre-state): 

PetCapsulen ruoka- ja vesikupit ovat tyhjät, automaattiin on määritelty annettavat määrät, automaatti on toimintavalmis.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet automaatilla
 1. Asetetaan automaatille aika, jolloin sen kuuluu toimia.
 2. Odotetaan, että automaatti hoitaa hommansa.
 3. Mittaa annetut määrät.
 4. Palauta automaatti alkutilaan/toimintavalmiiksi.

### Huomioitava testin aikana

 * *Huomioi:*  Automaatin antaman ruoan/veden määrä ei saa ylittyä 1 desiä.

### Testin lopputilanne (End-State)

 - Automaatti toimi halutulla tavalla

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Singon nopeus on riittävä 
FAIL Singon nopeutta on säädettävä