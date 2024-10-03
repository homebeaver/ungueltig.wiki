<!--- ### VATIN_SE --->

### SCHWEDEN Registreringsnummer för mervärdesskatt (Momsnummer) 
Die letzten zwei Stellen werden für die [[LUHN]]-Validierung weggelassen.

#### Abkürzungen

- MomsNr.

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele
- SE `1366959755` `23` : nur erster Teil valide, suffix muss `01` sein, ungültig. Quelle pruefziffernberechnung.de 
- SE `556188840401` : gültig OLLE SVENSSONS PARTIAFFÄR AKTIEBOLAG. Quelle bmf.gv.at
- SE `123456789701` : valide, aber ungültig. Quelle [formvalidation.io](https://old.formvalidation.io/validators/vat/)
- SE `556052851401` : gültig Scandinavian Eyewear AB, JÖNKÖPING. Quelle [adresslabor.de](https://www.adresslabor.de/en/products/vat-id-no-check.html)
- SE `556680144401` : gültig XLN Audio AB, STOCKHOLM
- SE `556510247101` : gültig amo kraftkabel AB, ALSTERMO

#### Länge und Formate

- zwölf, nur Ziffern, die beiden letzten Stellen hinter der Prüfziffer bestehen immer aus den Ziffern `01`

#### Prüfzeichensystem

Das verwendete [[LUHN]] Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZSE) 



