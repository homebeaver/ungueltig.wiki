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

Die verwendete Variante des [[MOD 97-10]] Verfahrens ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen

- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Das Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZBE) basiert auf dem "alten" neunstelligen Format, ist aber korrekt und der Algorithmus funktioniert auch mit dem zehnstelligen Format
- https://finanzen.belgium.be/de/unternehmen/mwst


