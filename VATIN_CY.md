<!--- ### VATIN_CY --->

### ZYPERN Arithmos Egrafis FPA 
Algorithmus unter [stdnum-js](https://github.com/koblas/stdnum-js/blob/main/src/cy/vat.ts)

#### Abkürzungen
- ΦΠΑ 

#### Freigabe 
- Konstruktionsregeln : NEIN
- Name und Adresse : JA

#### Beispiele
- CY `30010823A` : [LIDL Cyprus](https://www.lidl.com.cy/c/en-CY/information/s10020625?hidebanner=true)
- CY `10259033P` : valide, aber ungültig. Aus [formvalidation.io](https://old.formvalidation.io/validators/vat/)
- CY `10259033P` : valide, aber ungültig. Aus stdnum-js

#### Länge und Formate
- neun, die letzte Stelle muss ein Buchstabe sein
- C1 : 0, 1, 3, 4, 5 or 9.
- C1 C2 Can not be 12 (e.g. 12000139V is invalid).

#### Prüfzeichensystem
Das verwendete MOD ?? Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) Einer Veröffentlichung der Konstruktionsregeln der zypriotischen UmsatzsteuerIdentifikationsnummern wurde nicht zugestimmt.
