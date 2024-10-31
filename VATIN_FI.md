<!--- ### VATIN_FI --->

### FINNLAND Arvonlisâverorekisterointi-numero
 
einfache Implementierung TODO - Mod11_2

#### Abkürzungen

- ALV-NRO

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele

- FI `13669598` : valide, aber ungültig, aus [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZFI)
- FI `01745928` : valide, aber ungültig
- FI `09853608` : valide: Huvipaja Oy, 45610 KORIA - aus BMF_UID_Konstruktionsregeln
- FI `20774740` : valide: Stereoscape Oy, HELSINKI - aus koblas/stdnum-j

#### Länge und Formate

- acht, nur Ziffern

#### Prüfzeichensystem

Das verwendete MOD 11 Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen

- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Der Algorithmus auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZFI)



