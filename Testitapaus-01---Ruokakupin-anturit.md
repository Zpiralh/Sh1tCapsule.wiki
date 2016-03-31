### Testitapaus ID  : TCID0001

  * Testitapauksen suunnittelija: Jaakko Tammela
  * Testitapauksen hyväksyjä: Jaakko Tammela
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 1.0 - 24.03.2016 - Jaakko Tammela - testitapaus hyväksytty
* versio 0.1 - 24.03.2016 - Jaakko Tammela- testitapaus luotu

### Testin kuvaus

Tarkistetaan miten ulkoiset tekijät vaikuttavat ruokakupin anturin toimintaan.

### Testin tavoite

Saada selville miten paljon ulkoiset tekijät vaikuttavat anturien antamaan dataan. Testataan lisäämällä Capsulesta löytyviä eri esineitä ruokakuppiin ja katsotaan miten tämä vaikuttaa appissä olevaan dataan.

### Linkit

  * Vaatimus: []()    
  * Käyttötapaus: [UseCase ValvonnanToiminta](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCaseValvonnanToiminta)
  * Ominaisuus: [Ominaisuus 07](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-07:-Valvonta)

### Alkutilanne (Pre-state): 

ShitCapsule ja ShitApp asennettu oikein, ruokakuppi täytetty ja anturi testattu olevan toimiva.

### Testiaskeleet (Test Steps)

Toistetaan seuraavat testiaskeleet seuraavilla arvoilla 100%, 50% ja 0%
 1. Täytä ruokakuppi yllä olevien arvojen perusteella
 2. Lisää ulkoinen tekijä
 3. Tarkista annettu data ShitAppistä

### Huomioitava testin aikana

1. 
2. 

### Testin lopputilanne (End-State)



### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Anturit antavat oletetun arvon kaikissa askeleissa
FAIL: Data ei ole oikein