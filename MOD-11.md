<!--- ### MOD-11 --->

### MOD 11 Prüfzeichensystem
Der Algorithmus mit der gewichteten Quersumme wird häufig verwendet, obwohl er wie das [[MOD 10]] Verfahren **nicht** zu den standardisierten Verfahren zählt.

Eine **Nummer mit Prüfziffer** ist eine Folge von n Ziffern und einer Prüfziffer 

$${Z_n \ldots Z_4 Z_3 Z_2 Z_1 \color{blue}p}$$

Die Nummer ist korrekt, wenn $${\color{blue}p}$$ der [Modulo](https://de.wikipedia.org/wiki/Division_mit_Rest#Modulo) 11 Wert der gewichteten Quersumme gleicht 

$${ \left( \sum_{i=1}^n G_i \cdot Z_i \right) \space {mod} \space 11 = \color{blue}p }$$

$${ G_i }$$ ist die Gewichtung von $${ Z_i }$$. Für $${\color{blue}p}$$ wird `X` geschrieben, wenn das Modulo Ergebnis gleich `10` ist. Zum 
Beispiel `3-548-36480-X` bei einer ISBN Nummer oder `017-002-01-X` für Salzsäure bei [[ECIndexNumber]].

#### Prüfziffer zur FIN
Bei der Fahrzeug-Identifizierungs-Nummer (FIN) sind auch Alphazeichen zugelassen: `0Ly341Ü59810ΙX` ist eine mögliche FIN. Auch die Prüfziffer des [Führerschein](https://de.wikipedia.org/wiki/F%C3%BChrerscheinnummer)s wird nach dem FIN-Verfahren berechnet.

#### Quersumme 
Ist die Gewichtung konstant $${ G_i = 1}$$, so entspricht die Summe der [Quersumme](https://de.wikipedia.org/wiki/Quersumme) der Nummer.

#### Wert
Ist die Gewichtung $${ G_i = 10 ^ {i-1} }$$, so entspricht die Summe dem Wert der Nummer zur Basis 10. Diese einfache Methode wird für [[Identifikačné číslo pre daň z pridanej hodnoty in der SLOWAKEI|VATIN_SK]] und [[TIN_SK]] verwendet. 

#### i
<a name="index"></a>
Oft wird mit der Position in der Ziffernfolge gewichtet. Also mit $${ G_i = i }$$.

![zehnstellige ISBN](https://upload.wikimedia.org/wikipedia/commons/d/d8/ISBNundEAN.jpg)

Ein prominentes Beispiel für die Anwendung ist die zehnstellige [ISBN-Buchnummer](https://de.wikipedia.org/wiki/Internationale_Standardbuchnummer#ISBN-10).

<!--
Implementierung in `Modulus11iBSNCheckDigit` für [[TIN_NL]] und [[VATIN_NL]], `Modulus11iWeightCheckDigit` mit Unterklassen:

```java 
class Modulus11iBSNCheckDigit extends ModulusCheckDigit { ...

final class VATidSICheckDigit extends Modulus11iWeightCheckDigit { ...

class Modulus11XCheckDigit extends Modulus11iWeightCheckDigit { ...

final class Modulus11FINCheckDigit extends Modulus11XCheckDigit { ...
```

$${ G_i = i }$$ wird auch für ISSN, [[TIN]] und [[VATIN]] in [[PT|VATIN_PT]], [[TIN_PT]] und [[SI|VATIN_SI]], [[TIN_SI]] verwendet.

```
// implementierung:
ModulusCheckDigit
 |  |
 | Modulus11iBSNCheckDigit (position, from right to left)
 |  for TIN_NL,   |
 |  superclass    |
 |  for VATIN_NL  |
 |               Modulus11iLeftCheckDigit (from left to right)
 |                for TIN_HU, superclass for VATIN_LT TIN_LT TIN_EE
 |
Modulus11iWeightCheckDigit (position, from right to left)
 | | for TIN_PT
 | | VAT SI, SK
 | |
 | VATidSICheckDigit
 |
Modulus11XCheckDigit (position, from right to left, with X)
 | for ISBN, ISSN, superclass for Modulus11FINCheckDigit
 |
Modulus11XiLeftCheckDigit (from left to right, with X)
 for EC index numbers
```
-->

<a name="ileft"></a>

#### Gewichtung $${i}$$ von links nach rechts
Dazu muss die **Nummer mit Prüfziffer** anders dargestellt werden. Die Ziffern werden von links nach rechts durchnummeriert

$${Z_1 Z_2 Z_3 Z_4 \ldots Z_n \color{blue}p}$$

Die Formel für Berechnung der Prüfziffer ist dann
 
$${ \left( \sum_{i=1}^n i \cdot Z_i \right) \space {mod} \space 11 = \color{blue}p }$$

#### Übersicht der Anwendungen 
Viele Anwendungen nutzen die index Gewichtungen. Sie unterscheiden sich allerdings in der Weise wie verfahren wird, wenn als Prüfziffer 10 errechnet wird. Ein anderer Verfahrensunterschied ist ist die Prüfziffer selber: 
- es ist entweder der `moduls 11` der gewichteten Summe 
- oder die Differenz zu 11

index  | Prüfziffer 10    | Prüfziffer MOD       | Anwendungen
------ | ---------------- | -------------------- | -------------
[i](#i) | `0`             | `moduls 11`            | [[TIN_NL]] <br> [[VATIN_NL]]
[i](#i) | 0 wird nicht vergeben <br> bei 10 `0` verwendet | `moduls 11` | [[TIN_SI]] <br> [[VATIN_SI]]
[i](#i) | `0`             | (11 - modulusResult) | [[TIN_PT]] <br> [[VATIN_PT]]
[i](#i) | `P` neuberechnen | `moduls 11`           | [[TIN_LT]] <br> [[TIN_EE]] <br> [[VATIN_LT]]
[ileft](#ileft) | nicht vergeben | `moduls 11`     | [[TIN_HU]]   
[i](#i)    | `X`           | (11 - modulusResult) | [[ISBN]]   
[i](#i)    | `X`           | (11 - modulusResult) | [[ISSN]]   
[ileft](#ileft) | `X`     | `moduls 11`            | [[ECIndexNumber]]   

### andere Gewichtungen 

#### 234567
Die Ziffern der Gewichte werden von rechts nach links angegeben: $${ G_1 = 2 , G_2 = 3 , \dots , G_6 = 7}$$ und dann bei Bedarf wiederholt  $${ G_7 = 2 , G_8 = 3 , \dots }$$.

Dieses Verfahren wird in DÄNEMARKs [[momsregistreringsnummer (VATIN)|VATIN_DK]] bzw. [[CPR-nummer (TIN)|TIN_DK]] verwendet. Die letzte Ziffer $${\color{blue}p}$$ wird so gewählt, dass die gewichtete Summe durch 11 teilbar ist.

$${ \left( \sum_{i=1}^n G_i \cdot Z_i  + \color{blue}p \color{black} \space \right) \space {mod} \space 11 = 0}$$

#### 75321

Diese Gewichtungen werden für [[RUMÄNIENs cod de înregistrare în scopuri de TVA|VATIN_RO]] verwendet.

<a name="andere"></a>

#### 657234567

Diese Gewichtungen werden für [[POLENs Numer identyfikacji podatkowej|VATIN_PL]] verwendet.

<!-- 
#### 7,9,10,5,8,4,2
Dieses Gewichtungen werden für [[FINNLANDs Arvonlisâverorekisterointi-numero|VATIN_FI]] verwendet. Nummern mit $${\color{blue}p}$$ = `X` = `10` werden nicht vergeben. ===> [[MOD 11-2]] Variante
-->

#### 2,7,9,1,4,6,3,5,8

Diese Gewichtungen werden für [[RUMÄNIENs Codul de înregistrare fiscală (CIF)|TIN_RO]] verwendet.

#### Varianten

[[EG‐Nummer]], [[TIN_BG]] und [[VATIN_BG]], [[TIN_CZ]] und [[VATIN_CZ]], [[VATIN_LV]] 
