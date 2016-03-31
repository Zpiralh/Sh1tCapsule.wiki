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
  * Käyttötapaus: [UC12345](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCase-Namujenanto)
  * Ominaisuus: [XXXXX](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-10)

### Alkutilanne (Pre-state): 

Palvelu on toiminnassa ja sitä aletaan rasittamaan

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%

| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aseta palvelun kuormitus | Kuormitus muuttuu asetetuksi |
| 2. Mittaa namunantoon kuluva aika | Aikaa kuluu luultavasti 30%= 3s 50%= 5s 80%= 8s |




### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim 1:
 - Jokainen kirjaantuminen onnistui

esim 2:
 - Järjestelmässä ei ole päällä kosteushälytystä

### Testin "tuomio"/tulos (Pass/Fail Criteria):

esim 1:

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia

FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia

esim 2:

PASS: hälytysrajan pystyi asettamaan ja hälytys lähetettiin määriteltyyn numeroon rajan ylittyessä

FAIL: hälytystä ei lähetetty
