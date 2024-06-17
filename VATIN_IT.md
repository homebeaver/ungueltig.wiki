<!--- ### VATIN_IT --->

### ITALIEN il numero di registrazione IVA 

#### Abkürzung 

P.IVA : Partita IVA (IVA = Imposta sul Valore Aggiunto) 

#### Beispiele

`IT 00950501007` - gültig "BANCA D'ITALIA" aus https://github.com/digitalfondue/vatchecker

#### Länge, Format, Algorithmus 

elf, nur Ziffern

    x1-7 darf nicht 000000 sein
    y1-3 = 001-100, 120, 121

11 digits (the first 7 digits is a progressive number, the following 3 means the province of residence, the last digit is a check number 
- [Luhn's Algorithm](https://en.wikipedia.org/wiki/Luhn_algorithm) nach [(en wikipedia)](https://en.wikipedia.org/wiki/VAT_identification_number)