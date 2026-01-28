<!--- ### VATIN_LV --->

### LETTLAND pievienotāsvērtības nodokļa reģistrācijas numurs
Es gibt zwei Formate
- beginnend mit n>3: juristische Personen / Legal entity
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
- LV `23028318902` : gültige TIN nach [eu check-tin](https://ec.europa.eu/taxation_customs/tin/#/check-tin)

#### Länge und Formate

- elf, nur Ziffern. Die Elfte ist Prüfziffer.

##### Firmensteuernummer
Beginnend mit $${\color{red}x_1 > 3}$$: juristische Person $${\color{red}x_1 \color{grey}234567890 \color{blue}p}$$

##### Steuernummer für Personen ([[TIN_LV]])
Beginnend mit $${\color{red}0 < x_1 x_2 <= 31}$$: natürliche Person mit Geburtsdatum $${\color{red}31 \color{orange}1299 \color{red}1 \color{grey}890 \color{blue}p}$$. In den ersten 6 Ziffern ist das Datum DDMMYY codiert (z.B. 31.12.1999). $${\color{red}x_7 <= 2}$$ zeigt das Jahrhundert:
- `0` - 18YY
- `1` - 19YY
- `2` - 20YY
<!--
The personal identity number shall be an eleven-digit number. The first six digits of the personal identity number indicate the date of birth of a person (ddmmyy - date, month, year), but the seventh digit indicates the century where the digit "0" is the 19th century, the digit "1" - the 20th century, the digit "2" - the 21st century. Quelle: https://likumi.lv/doc.php?id=187420
-->
Beginnend mit $${\color{red}x_1 x_2 = 32}$$: natürliche Person ohne kodiertem Geburtsdatum $${\color{red}32 \color{grey}34567890 \color{blue}p}$$. Die Ziffern haben keine Bedeutung.

#### Prüfzeichensystem
Das verwendete [[MOD 11 Verfahren|MOD 11#Varianten]] ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [sap.com](https://help.sap.com/docs/SUPPORT_CONTENT/crm/3354674497.html)