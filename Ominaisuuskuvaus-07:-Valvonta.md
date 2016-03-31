# Ominaisuuskuvaus 07: ShitCapsulen valvonta

* Ominaisuuden vastuuhenkilö: Jaakko Tammela
* Status: Hyväksytty

### Kuvaus

ShitCapsule tarjoaa ShitAppin kautta häkin helppokäyttöisiä valvontatyökaluja. Tärkeisiin paikkoihin asennetut anturit antavat tietoa käyttäjälle. Antureita on mm. ruokakupissa, juomapullossa, heinälaatikossa ja wc-laatikossa. Antureiden avulla mitataan mitä eläin on tehnyt, tehdään arvio että onko kaikki kunnossa ja siirretään data ShitAppiin.

### Käyttötapaukset (Use Cases)

[Use Case 1: ValvonnanAvaaminen](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCaseValvonnanAvaaminen)

[Use Case 2: ValvonnanToiminta](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCaseValvonnanToiminta)

[Use Case 3: ValvonnanTaustatoiminta](https://github.com/Zpiralh/Sh1tCapsule/wiki/UseCaseValvonnanTaustatoiminta)


### Alustavat käyttäjätarinat (User Storys)

* _Käyttäjänä haluan, että voin nähdä lemmikkini syövän ja juovan hyvin, koska tiedän kun olen poissa kotoa, että kaikki on hyvin_

### Käyttöliittymänäkymä/mock

![](http://i.imgur.com/7nWPSbV.png?1)
[FluidUI-linkki](https://www.fluidui.com/editor/live/preview/p_2KqrdiLh0M228xAlwLdlkZqoeOPTTKPE.1458224471594)

### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Valvonta-valikkoon pitää päästä ShitAppistä käsin
* Antureiden tulee olla asennettu oikein ja hyvässä kunnossa

### Ominaisuuteen liittyvät rajaukset

* Antureiden antama data ei saa olla kuin muutaman pisteen heitto molempiin suuntiin
* Datan keräämissä, prosessoimisessa ja näyttämisessä ei saa kestää 10 sekuntia enempää

### Testauksessa huomioitavaa:

* Kuinka alhaiseksi voidaan saada antureiden ja ShitAppin välinen viive
* Kuinka ulkoiset tekijät vaikuttavat anturien antamaan dataan. Esim. vaikuttaako kanin ruokakuppiin raahaama herkkutanko anturin antamaan ruokalukemaan

### Aikataulu/Roadmap
