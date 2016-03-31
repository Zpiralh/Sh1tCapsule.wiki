### Testitapaus ID  : TCID0002

  * Testitapauksen suunnittelija: seeeya
  * Testitapauksen hyväksyjä: seeeya
  * Luontipvm : 31.3.2016

### Päivityshistoria

* versio 1.0 - 31.3.2016 - seeeya - testitapaus hyväksytty
* versio 0.1 - 31.3.2016 - seeeya - testitapaus luotu

### Testin kuvaus
Testataan tuulettimen kierrosnopeuksien säätämistä.

### Testin tavoite
Saada tuulettimen kierrosnopeudet sellaiseksi että tuuletin ei aiheuta kovin kovaa meteliä ja ei ole vaaraksi eläimelle.

### Linkit

  * Vaatimus: [PRQ0005](https://github.com/Zpiralh/Sh1tCapsule/wiki/Vaatimusm%C3%A4%C3%A4rittely#yleiset-vaatimukset-functional-requirements)
  * Käyttötapaus: [Tuuletin](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCase-Tuuletin)
  * Ominaisuus: [Tuuletin](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-03:-Tuuletin)

### Alkutilanne (Pre-state): 

 Ollaan kirjauduttu sisään ShitAppiin ja tuuletinta ei ole aktivoitu

### Testiaskeleet (Test Steps)
| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Aktivoi tuulettimen | Tuuletin käynnistyy |
| 2. Aseta tuulettimen nopeus 20% | Tuulettimen nopeutta säädetty 20% |
| 3. Aseta tuulettimen nopeus 120% | Tuulettimen nopeus ei muutu|
| 4. Aseta tuulettimen nopeus 10% | Tuulettimen nopeutta säädetty 10% |
| 5. Aseta tuulettimen nopeus -10% | Ei salli tuulettimen nopeutta. Ei toteudu |


### Huomioitava testin aikana

ShitCapsulen lämpötila voi laskea erittäin paljon.



### Testin lopputilanne (End-State)

Tuulettimen kierrosnopeuden hallinta toimii odotetun mukaisesti

### Testin "tuomio"/tulos (Pass/Fail Criteria):
|Tuomio| Tulos|
| ---------- | -------------- |
|PASS | Tuulettimen kierrosnopeuksia voidaan hallita sallituissa rajoissa|
|FAIL | Tuulettimen kierrosnopeuden säätö ei onnistu|


