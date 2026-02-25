<!--- ### andere-Moduli --->

### MOD XYZ Prüfzeichensystem
Neben den [[MOD 10]] und [[MOD 11]] Verfahren gibt es andere Moduli $${ XYZ }$$, die für die Berechnung der Prüfziffern verwendet werden.

Zur Erinnerung: eine **Nummer mit Prüfziffer** ist eine Folge von n Ziffern und einer Prüfziffer 

$${Z_n \ldots Z_4 Z_3 Z_2 Z_1 \color{blue}p}$$

Die Prüfziffer kann aus mehreren Zeichen bestehen. Die Nummer ist korrekt, wenn $${\color{blue}p}$$ der [Modulo](https://de.wikipedia.org/wiki/Division_mit_Rest#Modulo) XYZ Wert der gewichteten Quersumme gleicht 

$${ \left( \sum_{i=1}^n G_i \cdot Z_i \right) \space {mod} \space 11 = \color{blue}p }$$

$${ G_i }$$ ist die Gewichtung von $${ Z_i }$$. Für $${\color{blue}p}$$ wird `X` geschrieben, wenn das Modulo Ergebnis gleich `10` ist. Zum 
Beispiel `3-548-36480-X` bei einer ISBN Nummer oder `017-002-01-X` für Salzsäure bei [[ECIndexNumber]].

#### Wert
Ist die Gewichtung $${ G_i = 10 ^ {i-1} }$$, so entspricht die Summe dem Wert der Nummer zur Basis 10. Diese einfache Methode wird für [[Identifikačné číslo pre daň z pridanej hodnoty in der SLOWAKEI|VATIN_SK]] und [[TIN_SK]] verwendet. 