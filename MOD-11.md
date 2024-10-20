<!--- ### MOD 11 --->

### MOD 11 Prüfzeichensystem
Der Algorithmus mit der gewichteten Quersumme wird häufig verwendet, obwohl er wie das [[MOD 10]] Verfahren **nicht** zu den standardisierten Verfahren zählt.

Eine **Nummer mit Prüfziffer** ist eine Folge von n Ziffern und einer Prüfziffer 

$${Z_n \ldots Z_4 Z_3 Z_2 Z_1 \color{blue}p}$$

Die Nummer ist korrekt, wenn der [Modulo](https://de.wikipedia.org/wiki/Division_mit_Rest#Modulo) 11 Wert gleich der gewichteten Quersumme $${\color{blue}p}$$

$${ \left( \sum_{i=1}^n G_i \cdot Z_i \right) \space {mod} \space 11 = \color{blue}p }$$

Für $${\color{blue}p}$$ wird `X` geschrieben, wenn das Modulo Ergebnis `10` ist. $${ G_i }$$ die Gewichtung von $${ Z_i }$$.

#### Quersumme 

Ist die Gewichtung konstant $${ G_i = 1}$$, so entspricht die Summe der [Quersumme](https://de.wikipedia.org/wiki/Quersumme) der Nummer.

#### einfacher Fall
Oft wird mit Position in der Ziffernfolge gewichtet. Also mit $${ G_i = i }$$ 

Verwendet in NL, PT, ... .

#### trivialer Fall

Ist $${ G_i = 10^{i-1}}$$, so ist die Nummer der Wert der Ziffernfolge und $${ {Z} \space {mod} \space 10 = \color{blue}p }$$. Für numerische Zeichenfolgen ist der Fall uninteressant, denn $${ \color{blue}p \color{black} = Z_1 }$$.

#### andere Gewichtungen 
#### 371

Die Ziffern der Gewichte werden von rechts nach links angegeben: $${ G_1 = 3 , G_2 = 7 , G_3 = 1}$$. Für die anderen Ziffern werden die Gewichte wiederholt $${ G_4 = 3 , G_5 = 7 , G_6 = 1}$$ usw.

Dieses Verfahren wird in [[xxx Käibemaksukohustuslase registreeri-misnumber|VATIN_EE]] verwendet.

#### 9731

Dieses Verfahren wird für [[xxx közösségi adószám|VATIN_HU]] verwendet.

#### Erweiterung auf Buchstaben 
Neben Ziffern kann man auch Buchstaben zulassen.
Ein **Code mit Prüfziffer** ist dann eine Folge von n Ziffern oder Buchstaben und einer Prüfziffer 

$${C_n \ldots C_4 C_3 C_2 C_1 \color{blue}p}$$

Ist $${C_i}$$ ein Buchstabe, so wird bei der Summenbildung `10` für `A`, `11` für `B`, usw. eingesetzt.
