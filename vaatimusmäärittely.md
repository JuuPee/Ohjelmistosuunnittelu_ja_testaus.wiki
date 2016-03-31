## PetCapsule-palvelun vaatimusmäärittely

Dokumentin versionumero 1.0

### Materiaalin luokittelu

Tämä materiaali on C4-ryhmän käytössä oleva PetCapsule-tuotteen vaatimusmäärittely

### Johdatus

Tämä dokumentti on Ohjelmistosuunnittelu- ja testaus -opintojakson harjoitustyönä täytettävä wikisivu PetCapsule-tuotteen vaatimusmäärittelystä. Sivu sisältää asiakaskertomuksia, tutkimusta, mahdollisia uhkia, riskejä sekä aikatauluja ja itse tuotteen tietoja ja kehitystä.

### Oikeudet

Oikeudet omistaa PetCapsule Oy.

### Priorisointi 

Miten taulukoita luetaan

P1 = Erittäin tärkeä, 
P3 = Oleellinen ja
P5 = Triviaali

### Lyhyt tuote/palvelukuvaus

PetCapsule antaa eläinten omistajille mahdollisuuden pitää eläintään silmallä itse poissa kotoa tai esimerkiksi matkoilla ollessaan.

### Tilaaja

Tämän vaatimusmäärittelyn on tilannut PetCapsule Oy.


### Toimittaja

Vaatimusmäärittelyn toimittaa TTV15S4 ryhmä C4.

### Aikataulu

Mitä alustavasti tullaan tekemään ja milloin ?

| Etappi | Alkaa | Loppuu | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Projekti alkaa | 10.1.2016 | 30.5.2016 |  | P3 |
| Sidosryhmä tapaaminen | 13.2.2016 | |  | P4 |
| Esi-katselmointi | 25.2.2016 | |  | P1 |
| Vaatimusmäärittely luovutetaan | 25.6.2016 | |  | P1 |

## Palvelun/ohjelmiston sidosryhmät ja asiakkaat (Service and customers) 

### Sidosryhmät (Stakeholders)




* [Persoona 1](Persoona 1)
* [Persoona 2](Persoona 2)
* [Persoona 3](Persoona 3)
* [Persoona 4](Persoona 4)
* [Persoona 5](Persoona 5)
* [Persoona 6](Persoona 6)
* [Persoona 7](Persoona 7)
* [Persoona 8](Persoona 8)
* [Persoona 9](Persoona 9)

### Sidosryhmäkartta (Stakeholder map)

![](https://www.lucidchart.com/publicSegments/view/436102d2-18b0-4373-b0b5-5ffd3fd7b9b9/image.png)



### Asiakaspolku(Customer Journey Maps)

* [Asiakaspolku](BluePrint)

## Palvelun osa-aluejako (Service Domain areas)

Eri sovellusversiot

  * Mobiilisovellus, Android/iOS

ohjelmiston osa-alueita

  * Hallintapaneeli
  * Tietokanta-palvelut
  * Käyttöliittymät 
  * Autentikointi 


## Tärkeimmät piirteet/ominaisuudet (Features)

### [Videopuhelu](Videopuhelu ominaisuus)

* Mahdollisuus videopuheluun PetCapsule-häkin kanssa.


### [Lisälaitteiden ohjaustoiminto](https://github.com/JuuPee/Ohjelmistosuunnittelu_ja_testaus/wiki/T%C3%A4rkeimm%C3%A4t-ominaisuudet-%22Lis%C3%A4laitteiden-ohjaustoiminto%22) 

  * Häkkiin voi liittää laitteita ja ohjata/käyttää niitä 
  * Vaatimuksena : liitettävien laitteiden asennus onnistuu kotona 
  * Testauksessa huomioitavaa: 

### [Automaattinen ruokinta](https://github.com/JuuPee/Ohjelmistosuunnittelu_ja_testaus/wiki/Automaattinen-ruokinta-ja-vesi-(use-case))

  * Ruokintalaite
  * Vaatimuksena : täsmällisyys(määrät ja aika)
  * Testauksessa huomioitavaa : 

### [Mobiilisovellus](Ominaisuus1) 

  * Videopuhelu, ruokinta, status
  * Kirjautuminen käyttäjätunnuksilla, unohtuneen salasanan palautus, videopuhelu, nakkisinko, statuksen seuranta.


## Käyttötapaukset (Use Cases)

[Käyttötapaukset](Käyttötapaukset)



## Tunnistetut toiminnnalliset vaatimukset (Functional Requirements)


| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001| Palvelun täytyy toimia Android versiosssa 4.x alkaen | Toiminnnallinen | "ASAP"-tuotantotiimi | P1 |
|VAT0002| Palvelun täytyy toimia Windows Phonessa | Toiminnnallinen |  "ASAP"-tuotantotiimi | P5 |
|VAT0003| Palvelun täytyy toimia iPAD 3> | Toiminnnallinen |  "ASAP"-tuotantotiimi | P3 |

## Tunnistetut laadulliset /ei-toiminnalliset vaatimukset (Non-Functional Requirements)

  * [Esimerkkejä tietoturvavaatimuksista](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Palvelun pitää skaalatua hetkellisesti 1000 käyttäjälle | Skaalautuvuus | "ASAP"-tuotantotiimi | P1 |
|VAL0202| Palvelun saatavuus on oltava 99.1 % | Stabiilisuus |  "ASAP"-tuotantotiimi | P5 |
|VAL0203| Käyttäjän tiedot on salattavat | Tietoturva |  "ASAP"-tuotantotiimi | P3 |




### Käytettävyys


## Käyttöliittymä prototyyppi
