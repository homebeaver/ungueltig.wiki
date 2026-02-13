<!--- ### MOD-26_CY --->

### MOD 26 Prüfzeichensystem (Zypern)
Das System mit einem alpha Prüfzeichen wird in Zypern für die Steuernummer (TIN) und [VATIN](./VATIN_CY#prüfzeichensystem) verwendet.

- `C1` : 0, 1, 3, 4, 5 or 9.
- `C1 C2` Can not be 12 (e.g. 12000139V is invalid).

$${Z_1 Z_2 Z_3 Z_4 Z_5 Z_6 Z_7 Z_8 \color{blue}P}$$

$${Z_1 \epsilon {0, 1, 3, 4, 5, 9} }$$

Die Nummer ist korrekt, wenn der [Modulo](https://de.wikipedia.org/wiki/Division_mit_Rest#Modulo) 511 Wert von $${Z}$$ gleich $${\color{blue}P}$$ ist.

$${Z \mod 511 = \color{blue}P}$$
