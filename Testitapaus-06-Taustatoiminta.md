### Testitapaus ID  : TCID0006

  * Testitapauksen suunnittelija: Jaakko Tammela
  * Testitapauksen hyväksyjä: Jaakko Tammela
  * Luontipvm : 31.03.2016

### Päivityshistoria

* versio 1.0 - 31.03.2016 - Jaakko Tammela - testitapaus hyväksytty
* versio 0.1 - 31.03.2016 - Jaakko Tammela- testitapaus luotu

### Testin kuvaus

Tarkistetaan toimiiko ShitAppin taustatoiminta vaatimusten mukaan.

### Testin tavoite

Saada selville pystyykö ShitApp tarvittaessa ilmoittamaan käyttäjälle mahdollisista ruoka- tai vesipuutteista, huolimatta siitä että onko ShitApp aktiivisena. 

### Linkit

  * Vaatimus: []()    
  * Käyttötapaus: [UseCase ValvonnanTaustatoiminta](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCaseValvonnanTaustatoiminta)
  * Ominaisuus: [Ominaisuus 07](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-07:-Valvonta)

### Alkutilanne (Pre-state): 

ShitCapsule ja ShitApp asennettu oikein, ruokakuppi täytetty ja anturi testattu olevan toimiva.

### Testiaskeleet (Test Steps)

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Avaa älypuhelin ja täytä ruokakuppi täyteen | - |
| 3. Tyhjennä ruokakuppi 50%:iin | ShitApp antaa pienen teksti-ilmoituksen, jossa se kertoo ruokakupin olevan puoliksi täynnä |
| 4. Tyhjennä ruokakuppi 15%:iin | ShitApp antaa ääni-ilmoituksen, jossa se kertoo ruokakupin olevan pian tyhjä |
| 5. Tyhjennä ruokakuppi | ShitApp antaa ääni-ilmoituksen, jossa se kertoo ruokakupin olevan aivan tyhjä |

### Huomioitava testin aikana

1. Testataan eri Android- ja iOS-versioiden kanssa

### Testin lopputilanne (End-State)

ShitApp ilmoittaa oikein joka kerta

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Ilmoitukset tulevat oikein ja riippuen ruuan määrästä joko teksti- tai äänimuodossa

FAIL: Ilmoitukset eivät tule oikein