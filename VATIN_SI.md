<!--- ### VATIN_SI --->

### SLOWENIEN davčna številka SI 
... text ...

#### Abkürzungen
- DDV Davek na dodano vrednost

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele
- SI `15012557` : valide, aber ungültig. Quelle bmf.gv.at
- SI `59082437` : valide, aber ungültig. Quelle pruefziffernberechnung.de
- SI `50223054` : gültig POSTOJNSKA JAMA, D.D. POSTOJNA. Quelle [formvalidation.io](https://old.formvalidation.io/validators/vat/)
- SI `45063575` `56494416` : valide, aber ungültig. Quelle [adresslabor.de](https://www.adresslabor.de/en/products/vat-id-no-check.html)
- SI `21649405` : gültig STANOVANJSKO PODJETJE KONJICE D.O.O.

#### Länge und Formate
- acht, nur Ziffern. Zufallszahl im Bereich von 1000000 bis 9999999 + Prüfziffer

#### Prüfzeichensystem
Das verwendete [[MOD 11 Verfahren|MOD-11#i]] mit $${ G_i = i }$$ ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Die Prüfziffer 0 wird nicht vergeben. Bei 10 wird nicht X, sondern 0 verwendet.

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZSI)



