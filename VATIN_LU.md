<!--- ### VATIN_LU --->

### LUXEMBURG le numéro d’identification à la taxe sur la valeur ajoutée
Die zweistellige Prüfziffer berechnet sich einfach als Modulo 89 der ersten 6 Ziffern. Prüfziffer `00` ist erlaubt.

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
- LU `14729500` : ATA, SA

#### Länge und Formate
- acht, nur Ziffern; die zwei letzten sind Prüfzeichen

#### Prüfzeichensystem
Das verwendete [[Wert mit Modulus 89|andere-Moduli#mod-89]] Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

$${ wert \left( Z \right) \space mod_{89} = \color{blue}p_1 p_2 }$$

Beispiel: 

$${ wert \left( 147295 \right) \space mod_{89} = \color{blue}00 }$$


#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/bmfgvat/finanzonline/fuer-softwarehersteller/sonstige-erklaerungen/Zusammenfassende-Meldung/BMF_UID_Konstruktionsregeln_Stand_November-2020.pdf) enthält Infos auch für andere Länder
- Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZLU) 


