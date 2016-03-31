### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: JuuPee
  * Testitapauksen hyväksyjä: JuuPee
  * Luontipvm : 24.3.2016

### Päivityshistoria

* versio 1.0 - 24.3.2016 - JuuPee - testitapaus hyväksytty
* versio 0.1 - 24.3.2016 - JuuPee - testitapaus luotu

### Testin kuvaus

Tarkista että sinko ampuu tarkasti.

### Testin tavoite

Tarkistetaan, että sinko toimii suunnitellusti. Sinkoa on testattava valvotuissa olosuhteissa.

### Linkit

  * Vaatimus: Nakkisingon on oltava tarpeeksi tarkka.
  * Käyttötapaus: [Nakkisinko](https://github.com/JuuPee/Ohjelmistosuunnittelu_ja_testaus/wiki/Nakkisinko-(use-case))
  * Ominaisuus: [Ominaisuus - Lisälaitteiden ohjaustoiminto](https://github.com/JuuPee/Ohjelmistosuunnittelu_ja_testaus/wiki/T%C3%A4rkeimm%C3%A4t-ominaisuudet-%22Lis%C3%A4laitteiden-ohjaustoiminto%22)

### Alkutilanne (Pre-state): 

Sinko on käytettävissä, tarkkuuden mittarit ovat paikoillaan ja toiminnassa, sinko on laukaisuvalmis.

### Testiaskeleet (Test Steps)

## Toista seuraavat testiaskeleet singon voimakkuusasteilla 50% ja 100%
| Askel | Toiminta | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| 1. | Aseta singolle kohde |  | |
| 2. | Mittaa tarkkuus | |  |  |
| 3. | Palauta sinko alkutilaan/ammuntavalmiiksi | |  ||
 |:----:|:----:|
 | 1. |  Aseta singolle kohde | 
 | 2. | Mittaa tarkkuus |
 | 3. | Palauta sinko alkutilaan/ammuntavalmiiksi |

### Huomioitava testin aikana

 * *Huomioi:*  Singon on osuttava määritettyyn maalin 10 metrin päästä
 * *Huomioi:*  Virhe epätarkkuudessa saa olla enintään 0,5 metriä


### Testin lopputilanne (End-State)

 - Jokainen ammunta onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Singon tarkkuus on riittävä 
FAIL Singon tarkkuutta on säädettävä