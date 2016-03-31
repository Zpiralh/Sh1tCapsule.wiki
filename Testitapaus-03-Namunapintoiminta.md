### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Elias Virtanen
  * Testitapauksen hyväksyjä: Elias Virtanen
  * Luontipvm : 31.03.2016


### Testin kuvaus

Testataan että namunappi reagoi tarpeeksi nopesti kun sitä painetaan.


### Testin tavoite

Namun täytyy tulla koneesta alle 10 sekunissa vaikka palvelu olisikin rasituksen alla..


### Linkit

  * Vaatimus: [REQID10202]() Namun anto saa kestää korkeintaan 10 sekuntia  
  * Käyttötapaus: [Namunanto](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCase-Namujenanto)
  * Ominaisuus: [Namunanto](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-04:-Namunappi)

### Alkutilanne (Pre-state): 

Palvelu on toiminnassa ja sitä aletaan rasittamaan

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palvelun kuormitus | Kuormitus muuttuu asetetuksi |
| 2. Mittaa namunantoon kuluva aika | Aikaa kuluu luultavasti 30%= 3s 50%= 5s 80%= 8s |


### Huomioitava testin aikana

Koneessa täytyy olla namuja.

### Testin lopputilanne (End-State)

Namut tulivat odotettuun aikaan.

### Testin "tuomio"/tulos (Pass/Fail Criteria):


PASS Testi toimi odotetulla tavalla
