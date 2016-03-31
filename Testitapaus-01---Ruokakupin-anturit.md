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

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Avaa ShitAppin valvonta ja täytä ruokakuppi täyteen | ShitAppissä oleva mittari näyttää ruokakupin tilan olevan 100% |
| 2. Lisää ulkoinen tekijä | ShitAppissä oleva mittari näyttää ruokakupin tilan olevan vieläkin 100% |
| 3. Täytä ruokakuppi 50%:iin | ShitAppissä oleva mittari näyttää ruokakupin tilan olevan 50% |
| 4. Lisää ulkoinen tekijä | ShitAppissä oleva mittari näyttää ruokakupin tilan olevan vieläkin 50% |
| 5. Tyhjennä ruokakuppi | ShitAppissä oleva mittari näyttää ruokakupin tilan olevan 0% |
| 6. Lisää ulkoinen tekijä | ShitAppissä oleva mittari näyttää ruokakupin tilan olevan vieläkin 0% |

### Huomioitava testin aikana

1. Käytetään samaa ulkoista tekijää koko testin ajan

### Testin lopputilanne (End-State)

Anturi havaitsee ruokakupin tilan oikein

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Anturit antavat oletetun arvon kaikissa askeleissa
FAIL: Data ei ole oikein