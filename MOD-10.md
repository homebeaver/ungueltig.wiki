<!--- ### MOD 10 --->

### MOD 10 Prüfzeichensystem
Der bekannteste Vertreter dieses Systems ist der [[LUHN]]-Algorithmus.

Allgemein kann man die Algorithmen dieses Systems so beschreiben.

Eine **Nummer mit Prüfziffer** ist eine Folge von n Ziffern und einer Prüfziffer 

$${Z_n \ldots Z_4 Z_3 Z_2 Z_1 \color{blue}p}$$

Die Nummer ist korrekt, wenn der [Modulo](https://de.wikipedia.org/wiki/Division_mit_Rest#Modulo) 10 Wert der gewichteten Quersumme $${\color{blue}p}$$


$${ \left( \sum_{i=1}^n G_i \cdot Z_i \right) \space {mod} \space 10 = \color{blue}p }$$

Dabei ist $${ G_i }$$ die Gewichtung von $${ Z_i }$$.

#### Quersumme 

Im diesem einfachen Fall ist die Gewichtung konstant $${ G_i = 1}$$ und die Summe ist die [Quersumme](https://de.wikipedia.org/wiki/Quersumme) der Nummer.

#### einfacher Fall

Eine andere einfache Variante mit $${ G_i = i }$$ wird für [[CAS-Nummer]]n (für chemische Stoffe) verwendet.

#### trivialer Fall

Ist $${ G_i = 10^{i-1}}$$, so ist die Nummer der Wert der Ziffernfolge und $${ {Z} \space {mod} \space 10 = \color{blue}p }$$. Für numerische Zeichenfilgen ist $${ \color{blue}p = Z_1 }$$


#### LUHN 

Beim erwähnten [[LUHN]]-Algorithmus alterniert die Gewichtung. Für ungerade $${ i }$$ ist $${ G_i = 1}$$, bei Geraden ist $${ G_i = 2}$$.