<!--- ### TIN_LT --->

### LITAUEN asmens kodas
siehe [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Latvia) und [Asmens kodas(lt)](https://lt.wikipedia.org/wiki/Asmens_kodas)

#### Abkürzungen

#### Aufbau
- `GYYMMDDSSSC` : elf Zeichen
- `G` = floor(year / 100) * 2 – 34 – gender
- `YYMMDD` der Geburtstag 
- `SSS` individuelle Nummer
- `P` Prüfzeichen, nach einem mod-11 Verfahren berechnet

#### Beispiele
Die TIN ist auf amtlichen Identitätsnachweisen (Pass, Perso, Führerschein) angeführt. 
 
![Passport](https://upload.wikimedia.org/wikipedia/commons/8/89/LR_pasas_data_page.jpg)

- `49003111045` : siehe oben (PZ sollte 7 sein)
- `46411231034` : 
- `45911231023` : 
- `33309240064` : wikipedia
- `37107290014` : teppo

#### Prüfzeichensystem
Das verwendete zweistufige MOD-11 Verfahren (wie bei [[VATIN_LT]]) ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
- https://tarkistusmerkit.teppovuori.fi/tarkmerk.htm#f-num
