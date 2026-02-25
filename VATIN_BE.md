<!--- ### VATIN_BE --->

### BELGIEN le numéro d’identification à la taxe sur la valeur ajoutée (fr_BE)
 
BTW - identificatienummer (nl_BE)

Besonderheiten:
- die Pfüfziffer ist zweistellig
- das "alte" neunstellige Format wird nicht mehr verwendet

#### Abkürzungen

- Nº TVA (taxe sur la valeur ajoutée)
- BTW-nr. (belasting toegevoegde waarde)

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele

- BE `0400037797` : gültig BV I.M.P.F. Knokke-Heist
- BE `0441826783` : gültig AG ROM, Industriestrasse 38, 4700 Eupen
- BE `441826783`  : dto neunstellig, nicht gültig
- BE `0888888895` : gültig 
- BE `0136695962` : valide, aber ungültig 
- BE `0776091951` : valide, aber ungültig 

#### Länge und Formate
- $${\color{grey}02345678 \color{blue}pp}$$
- zehn, nur Ziffern; (alte neunstellige USt-IdNrn. werden durch Voranstellen der Ziffer `0` ergänzt) 
- zweistellige Prüfziffer am Ende

#### Prüfzeichensystem
Das verwendete [[MOD 97|andere-Moduli#mod-97]] Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

$${ 97 - \left( wert \left( Z \right) \space mod_{97} \right) = \color{blue}p_1 p_2 }$$

Beispiel:

$${ 97 - \left( wert \left( 7760919 \right) \space mod_{97} \right) = 97 - 46 = \color{blue}51 }$$

#### Quellen
- [[AT BMF 2020|Quelle#at_bmf-2020]]
- Das Beispiel auf [[pruefziffernberechnung.de|Quelle#pruefziffernberechnung]] basiert auf dem "alten" neunstelligen Format, ist aber korrekt und der Algorithmus funktioniert auch mit dem zehnstelligen Format
- https://finanzen.belgium.be/de/unternehmen/mwst


