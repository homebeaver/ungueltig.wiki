<!--- ### VATIN_ES --->

### SPANIEN el número de identificación a efectos del Impuesto sobre el Valor Anadido 
Ist die erste Stelle nach dem Länderkürzel ein Buchstabe, handelt sich um eine Firmensteuernummer, andernfalls um die einer Privatperson. Da bei Letzteren die Steuernummer mit der Personenkennzahl des Personalausweises ([DNI](http://www.pruefziffernberechnung.de/D/DNI.shtml)) identisch ist, erfolgt die Berechnung nach dem dort beschriebenen Muster.

#### Abkürzungen
- NIF-IVA
- N.IVA
- DNI : Documento nacional de identidad

#### Freigabe 
- Konstruktionsregeln : NEIN
- Name und Adresse : NEIN

#### Beispiele
- ES `A13585625` : valide, aber ungültig. Firmensteuernummer, aus pruefziffernberechnung.de
- ES `14567852X` : valide, aber ungültig. Privatperson, aus sap.com und
- ES `A58818501` : valide, aber ungültig 
- ES `X2482300W` `B58378431`: gültig aus https://old.formvalidation.io/validators/vat/
- ES `54362315K` `X5253868R` `M1234567L` `J99216582` `B64717838` `54362315Z` `X2482300A` `J99216583` : valide, aber ungültig (gleiche Quelle)
- ES `B28318236` `B63618474` `F20096525` gültig 
- ES B63879597, ES J-61863718 sind ungültig 

#### Länge und Formate
- neun, die erste und die letzte Stelle bzw. die erste oder die letzte Stelle kann ein Buchstabe sein 

#### Prüfzeichensystem
MOD 23 für Personenkennzahl, NIF-IVA.
LUHN sonst, aber wie kommt es zu `X2482300W`?

Das verwendete MOD 23 Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) : Einer Veröffentlichung der Konstruktionsregeln der spanischen Umsatzsteuer-Identifikationsnummer wurde nicht zugestimmt. 
- Der Algorithmus auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZAT) ist komplett falsch (Quersumme fehlerhaft) 


