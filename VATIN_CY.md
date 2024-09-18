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
- $${\color{red}02 \color{grey}345678 \color{blue}P}$$
- neun, die letzte Stelle (Prüfzeichen) muss ein Buchstabe sein
- `C1` : 0, 1, 3, 4, 5 or 9.
- `C1 C2` Can not be 12 (e.g. 12000139V is invalid).

#### Prüfzeichensystem
Das verwendete MOD 26 Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

<code>N(1-8)+C(1)
N(1)={0,1,3,4,5,9} 
N(1,3,5,7){0,1,2,3,4,5,6,7,8,9} → N(1,3,5,7){1,0,5,7,9,13,15,17,19,21}
S=N(1)+N(2)+N(3)+N(4)+N(5)+N(6)+N(7)+N(8)
C(1)=S%26
C{0-25} → C{A-Z} 
</code>

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) Einer Veröffentlichung der Konstruktionsregeln der zypriotischen UmsatzsteuerIdentifikationsnummern wurde nicht zugestimmt.
