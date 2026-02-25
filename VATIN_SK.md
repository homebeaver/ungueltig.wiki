<!--- ### VATIN_SK --->

### SLOWAKEI Identifikačné číslo pre daň z pridanej hodnoty

Es gibt keine Prüfziffer. Die DPH muss durch 11 teilbar sein.

#### Abkürzungen
- IČ DPH

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele
- SK `2120567108` : valide [Markon s.r.o. Bratislava](https://www.markon.sk/kontakt)
- SK `2021896096` : valide [SEDLÁČEK, advokátska kancelária s.r.o](http://aksedlacek.sk/kontakt)
- SK `4030000007` : valide, aber ungültig. Aus bmf.gv.at
- SK `2022749619` : valide, aber ungültig. Aus [formvalidation.io](https://old.formvalidation.io/validators/vat/)

#### Länge und Formate
- zehn, nur Ziffer, ohne Prüfziffer 

#### Prüfzeichensystem
Das verwendete einfache [[MOD 11#wert]] Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Der Wert der Nummer muss ohne Rest durch `11` teilbar sein. Die Prüfziffer `0` kann daher entfallen.

$${ wert \left( Z \right) \space mod_{11} = \color{blue}0 }$$

Beispiel: 

$${ wert \left( 2022749619 \right) \space mod_{11} = \color{blue}0 }$$


#### Quellen
- [[AT BMF 2020|Quelle#at_bmf-2020]]
