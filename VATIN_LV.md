<!--- ### VATIN_LV --->

### LETTLAND pievienotāsvērtības nodokļa reģistrācijas numurs
Es gibt zwei Formate
- beginnend mit n>3: juristische Personen / Legal persons
- beginnend mit n<4: Natural person (NMIN), in VIES immer ungültig

Nationale [DB-Abfrage](https://www6.vid.gov.lv/PVN) für beide Formate.

#### Abkürzungen

- PVN reģistrācijas numurs
- NMIN nodokļu maksātāja identifikācijas numurs / Taxable Identification Number

#### Freigabe 
- Konstruktionsregeln : NEIN
- Name und Adresse : JA

#### Beispiele
- LV `54103040601` : gültig "ŽAGARKALNS" SIA
- LV `40003567907` : gültig Pasažieru vilciens, [vivi.lv](https://www.vivi.lv/en/)
- LV `40003009497` : valide, aber ungültig, da inaktiv (PROFESIONĀLĀS KARJERAS IZVĒLES CENTRS). Quelle: SAP 
- LV `90000069281` : gültig Valsts ieņēmumu dienests, Rīga, aus [vid.gov.lv](https://www.vid.gov.lv/en/search?q=re%C4%A3istr%C4%81cijas%20numurs)
- LV `40203551190` : gültig, aus https://company.lursoft.lv/en/marani-resto/
- LV `40103161235` : gültig "C.P.S. BALTIC", Rīga
- LV `40103151608` : gültig "LEM MODA", Rīga
- LV `40003022654` : gültig "LIDO", Rīga
- LV `07091910933` : Natural person (inaktiv) PUMPURA REGĪNA 

#### Länge und Formate

- elf, nur Ziffern

##### Firmensteuernummer
beginnend mit $${\color{orange}x_1 > 3}$$: juristische Person $${\color{orange}x_1 \color{grey}234567890 \color{blue}p}$$

##### Steuernummer für Personen
beginnend mit $${\color{orange}x_1 <= 3}$$: natürliche Person $${\color{orange}311299 \color{grey}7890 \color{blue}p}$$.
In den ersten 6 Ziffern ist das Geburtsdatum DDMMYY codiert.

#### Prüfzeichensystem
Das verwendete MOD 11 Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [sap.com](https://help.sap.com/docs/SUPPORT_CONTENT/crm/3354674497.html)