### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Elias Virtanen
  * Testitapauksen hyväksyjä: Elias Virtanen
  * Luontipvm : 31.03.2016

### Testin kuvaus

Kone ei hajoa vaikka sinne kaataa vääränlaisia namuja.

### Testin tavoite

Kone varoittaa että sisällä on vääränlaisia namuja.
Kone ei sano mitään jos siellä on oikeanlaisia namuja.

### Linkit

  * Vaatimus: [REQID10202]()   
  * Käyttötapaus: [Namujentaytto](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCase-Namujentaytto)
  * Ominaisuus: [Namujentäyttö](https://github.com/Zpiralh/Sh1tCapsule/wiki/Ominaisuuskuvaus-06:-T%C3%A4ytt%C3%B6ominaisuus)

### Alkutilanne (Pre-state): 

Oikeat ja väärät namut on ostettu

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Kaada vääränlaiset namut koneeseen | Kone varoittaa virheestä |
| 2. Kaada oikeat namut koneeseen | Kone on hiljaa |

### Huomioitava testin aikana

Älä runno namuja koneeseen vaan kaada rauhallisesti.

Muista pitää koneessa äänet päällä.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kone varoitti onnistuneesti

