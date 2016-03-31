### Testitapaus ID  : TCID0008

  * Testitapauksen suunnittelija: seeeya
  * Testitapauksen hyväksyjä: seeeya
  * Luontipvm : 31.3.2016

### Päivityshistoria

* versio 1.0 - 31.3.2016 - seeeya - testitapaus hyväksytty
* versio 0.1 - 31.3.2016 - seeeya - testitapaus luotu

### Testin kuvaus
Testataan vedenvaihto ominaisuuden toimivuutta.

### Testin tavoite
Testataan veden vaihtoon liittyviä 

### Linkit

  * Vaatimus:[PRQ0003](https://github.com/Zpiralh/Sh1tCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-vaatimukset-functional-requirements) [PRQ0004](https://github.com/Zpiralh/Sh1tCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-vaatimukset-functional-requirements)
  * Käyttötapaus: [Vedenvaihtaja](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCASE-Vedenvaihtaja)
  * Ominaisuus: [Vedenvaihtaja](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-02:-Juomakupin-veden-vaihtaja)

### Alkutilanne (Pre-state): 

Ollaan kirjauduttu sisään ShitAppiin.
Vanha vesi saadaan johdettua viemäriin (suoraan, sankoa tai vastaavaa käyttäen)

### Testiaskeleet (Test Steps)
| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Veden tila | Vesisäiliö on tyhjä |
| 2. Vaihda vesi | Vettä ei vaihdeta koska ei ole säiliössä vettä |
| 3. Täytetään vesisäiliö | Vesisäiliö on nyt täynnä|
| 4. Vaihda vesi | Vanha vesi valuu poistoputkesta ulos, uusi vesi tulee juomakuppiin |
| 5. Veden tila | Vesisäiliössä on vettä |




### Huomioitava testin aikana

Voi aiheuttaa sotkua jos käytetään esimerkiksi sankoa ottamassa vanhaa vettä vastaan



### Testin lopputilanne (End-State)

Vedenvaihtaja toimii kuten pitääkin

### Testin "tuomio"/tulos (Pass/Fail Criteria):
|Tuomio| Tulos|
| ---------- | -------------- |
|PASS | Vedenvaihtaja toimii kuten kuuluukin|
|FAIL | Vettä ei ole käytettävissä|


