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


<a name="index"></a>

#### i
Oft wird mit der Position in der Ziffernfolge gewichtet. Also mit $${ G_i = i }$$. Implementierung: [Modulus11iWeightCheckDigit](https://homebeaver.github.io/standard-validator/apidocs/org/apache/commons/validator/routines/checkdigit/Modulus11iWeightCheckDigit.html)

![zehnstellige ISBN](https://upload.wikimedia.org/wikipedia/commons/d/d8/ISBNundEAN.jpg)

Ein prominentes Beispiel für die Anwendung ist die zehnstellige [ISBN-Buchnummer](https://de.wikipedia.org/wiki/Internationale_Standardbuchnummer#ISBN-10). Implementierung: [Modulus11XCheckDigit](https://homebeaver.github.io/standard-validator/apidocs/org/apache/commons/validator/routines/checkdigit/Modulus11XCheckDigit.html)

[[image/Modulus11iWeightCheckDigit.png]]

#### 234567
Die Gewichte lassen sich ermitteln: $${ G_i = i + 1 }$$:

$${ G_1 = 2 , G_2 = 3 , \dots , G_6 = 7}$$ und dann bei Bedarf wiederholt  $${ G_7 = 2 , G_8 = 3 , \dots }$$.

Dieses Verfahren wird in [[ISLAND|TIN_IS]], [[NORWEGEN|TIN_NO]] und in DÄNEMARKs [[momsregistreringsnummer (VATIN)|VATIN_DK]] bzw. [[CPR-nummer (TIN)|TIN_DK]] verwendet. Die letzte Ziffer $${\color{blue}p}$$ wird so gewählt, dass die gewichtete Summe durch 11 teilbar ist.

$${ \left( \sum_{i=1}^n G_i \cdot Z_i  + \color{blue}p \color{black} \space \right) \space {mod} \space 11 = 0}$$


<a name="ileft"></a>

#### Gewichtung $${i}$$ von links nach rechts
Dazu muss die **Nummer mit Prüfziffer** anders dargestellt werden. Die Ziffern werden von links nach rechts durchnummeriert

$${Z_1 Z_2 Z_3 Z_4 \ldots Z_n \color{blue}p}$$

Die Formel für Berechnung der Prüfziffer ist dann
 
$${ \left( \sum_{i=1}^n i \cdot Z_i \right) \space {mod} \space 11 = \color{blue}p }$$

#### Übersicht der Anwendungen 
Viele Anwendungen nutzen die index Gewichtungen. Sie unterscheiden sich allerdings in der Weise wie verfahren wird, wenn als Prüfziffer 10 errechnet wird. Ein anderer Verfahrensunterschied ist
 die Prüfziffer selber: 
- es ist entweder der `modulus_11` der gewichteten Summe 
- oder die Differenz zu 11

index  | Prüfziffer 10    | Prüfziffer MOD       | Anwendungen
------ | ---------------- | -------------------- | -------------
[i](#i) | `0`             | `modulus_11`            | [[TIN_NL]] <br> [[VATIN_NL]]
[234567](#234567) | keine PZ | `modulus_11`            | [[TIN_DK]] <br> [[VATIN_DK]]
[234567](#234567) | `0`   | (11 - modulus_11)     | [[TIN_IS]], [[TIN_NO]]
[i](#i) | 0 wird nicht vergeben <br> bei 10 `0` verwendet | `modulus_11` | [[TIN_SI]] <br> [[VATIN_SI]]
[i](#i) | `0`             | (11 - modulus_11)     | [[TIN_PT]] <br> [[VATIN_PT]]
[i](#i) | `P` neuberechnen | `modulus_11`          | [[TIN_LT]] <br> [[TIN_EE]] <br> [[VATIN_LT]]
[ileft](#ileft) | nicht vergeben | `modulus_11`    | [[TIN_HU]]   
[i](#i)    | `X`           | (11 - modulus_11)   | [[ISBN]], [[ISSN]]   
[ileft](#ileft) | `X`     | `modulus_11`           | [[ECIndexNumber]]   

### andere Gewichtungen 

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

#### 8,6,4,2,3,5,9,7 
Diese Gewichtungen werden für den [S10 UPU Post Standard](https://de.wikipedia.org/wiki/S10_%28UPU_Standard%29) verwendet. Siehe
[[Identification of postal items - S10-12.pdf|pdf/S10-12.pdf]]
#### Varianten

[[EG‐Nummer]], [[TIN_BG]] und [[VATIN_BG]], [[TIN_CZ]] und [[VATIN_CZ]], [[VATIN_LV]] 
