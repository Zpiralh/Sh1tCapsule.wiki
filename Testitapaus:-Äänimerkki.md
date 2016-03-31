### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Elias Virtanen
  * Testitapauksen hyväksyjä: Elias Virtanen
  * Luontipvm : 31.03.2016


### Testin kuvaus

Testataan kuuluuko äänimerkki.

### Testin tavoite

Äänimerkin täytyy kuulua 3 sekunnin sisällä siitä kun namu on tullut ruokakippoon.

### Linkit

  * Vaatimus: [REQID10202]()   
  * Käyttötapaus: [Aanimerkki](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCase-Aanimerkki-namuja-antaessa)
  * Ominaisuus: [Äänimerkki](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-05:-%C3%84%C3%A4nimerkki)

### Alkutilanne (Pre-state): 

Namut on laitettu koneeseen ja valmistaudutaan antamaan namu

### Testiaskeleet (Test Steps)

esim 1:
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Käynnistä ShitApp | ShitApp käynnistyy |
| 2. Anna namu eläimelle | Namu tulee ruokakippoon, Äänimerkki kuuluu heti kun namu tulee kippoon |

### Huomioitava testin aikana

Namuja täytyy olla koneessa, jotta äänisaadaan kuulumaan

### Testin lopputilanne (End-State)

Äänimerkki toimi halutulla tavalla

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Ääni kuului heti kun namu putosi ruokakippoon.
