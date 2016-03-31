### Testitapaus ID  : TCID0007

  * Testitapauksen suunnittelija: seeeya
  * Testitapauksen hyväksyjä: seeeya
  * Luontipvm : 31.3.2016

### Päivityshistoria

* versio 1.0 - 31.3.2016 - seeeya - testitapaus hyväksytty
* versio 0.1 - 31.3.2016 - seeeya - testitapaus luotu

### Testin kuvaus
Testataan ilmanraikastimen toimivuutta.

### Testin tavoite
Testataan että saadaanko ilmanraikastimeen yhteys ja saadaanko aktivoitua ilmanraikastaminen

### Linkit

  * Vaatimus:[PRQ0001](https://github.com/Zpiralh/Sh1tCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-vaatimukset-functional-requirements) [PRQ0002](https://github.com/Zpiralh/Sh1tCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-vaatimukset-functional-requirements)
  * Käyttötapaus: [Ilmanraikastin](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCase-Ilmanraikastus)
  * Ominaisuus: [Ilmanraikastin](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-01:-Ilmanraikastin)

### Alkutilanne (Pre-state): 

 Ollaan kirjauduttu sisään ShitAppiin ja Ilmanraikastin on asennettu pakkausselosteen mukaisesti.

### Testiaskeleet (Test Steps)
| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aktivoi Ilmanraikastin | Ilmanraikastin käynnistyy |
| 2. Sulje Ilmanraikastin | Ilmanraikastin sulkeutuu |
| 3. Käynnistä Ilmanraikastus | Ilmanraikastin ei ole aktiivinen joten ei tapahdu mitään|
| 4. Aktivoi Ilmanraikastin | Ilmanraikastin käynnistyy |
| 5. Käynnistä Ilmanraikastus | Ilmanraikastin suihkuttaa Ilmanraikastajaa ShitCapsuleen|
| 6. Sulje Ilmanraikastin | Ilmanraikastin sulkeutuu |



### Huomioitava testin aikana

Useasti toistettuna voi aiheuttaa hajuhaittoja



### Testin lopputilanne (End-State)

Ilmanraikastin toimii kuten pitää

### Testin "tuomio"/tulos (Pass/Fail Criteria):
|Tuomio| Tulos|
| ---------- | -------------- |
|PASS | Ilmanraikastin toimii kuten pitää ja Ilmaa ei voi raikastaa ilman että Ilmanraikastin on aktiivisena|
|FAIL | Ilmanraikastin raikasti ilmaa vaikka Ilmanraikastin ei ollut aktivoituna|


