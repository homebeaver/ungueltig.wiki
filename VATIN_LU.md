<!--- ### VATIN_LU --->

### LUXEMBURG le numéro d’identification à la taxe sur la valeur ajoutée
Die zweistellige Prüfziffer berechnet sich einfach als Modulo 89 der ersten 6 Ziffern. Ich konnte bisher nicht herausfinden, ob `00` als Prüfziffer erlaubt ist.

#### Abkürzungen
- No. TVA

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele
- LU `25180625` : gültig aus [snct.lu/Impressum](https://www.snct.lu/)
- LU `15027442` : gültig HITEC LUXEMBOURG SA, L-8212 MAMER
- LU `16063074` : gültig ERNST & YOUNG S.A.
- LU `15894580` : L'ALLIANCE REVISION SARL
- LU `13669580` : valide, aber ungültig. Aus sap-docu und [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZLU)
- LU `10000356` : valide, aber ungültig. Aus BMF_UID_Konstruktionsregeln.

#### Länge und Formate

- acht, nur Ziffern; die zwei letzten sind Prüfzeichen

#### Prüfzeichensystem
Das verwendete MOD 89 Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZLU) 


