Welcome to the ungueltig wiki!

Es geht um Kodierungen, Validierung, Prüfziffern usw.

Zunehmend werden wir mit Codes konfrontiert. Ausweis-, Steuer- Kreditkartennummern, IBAN. Welche sind gültig? Was bedeuten einige Codierungen?
Kodierungen haben eine begrenzte Gültigkeit. Beispiele: Anfang der 90 Jahre verschwand die 4-stellige Postleitzahl. Sie wurde durch eine 5-stellige ersetzt. [[Ländercode]]s sind uns geläufig DE, CH, usw. Welche ISO 3166-1 alpha-2 codes sind gültig? Sind sie eindeutig? Hat jedes Land einen alpha-2 code?

- [wikipedia Identifikatoren](https://de.wikipedia.org/wiki/Identifikator#Beispiele)
- [wikipedia ISO/IEC_7064 Norm](https://de.wikipedia.org/wiki/ISO/IEC_7064#Normierte_Systeme)
- [wikipedia Luhn ISO/IEC 7812-1](https://de.wikipedia.org/wiki/Luhn-Algorithmus)
<!-- [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/) - mit 56 Anwendungen -->
- [apache commons-validator](http://commons.apache.org/proper/commons-validator/)
- [koblas stdnum-js](https://github.com/koblas/stdnum-js) - codes by countries, from Albania (Vat Identifier) to ZA (South African Tax Identification Number)
- [teppovuori.fi](https://tarkistusmerkit.teppovuori.fi/tarkmerk.htm) - finnisch mit vielen Algorithmen

# [[einfache Codes ohne Prüfziffern|einfache-Codes]]
## [[Ländercode]]s 
## [[Sprachcode]]s
## [[Währungen]]

# [[Codes mit Prüfziffern|Prüfziffern]]

## Prüfsummen und Prüfziffer

## Prüfzeichensysteme
### [[MOD 10]]
- [[ESTLAND Käibemaksukohustuslase registreeri-misnumber|VATIN_EE]] ([[VATIN]])
- [[UNGARN közösségi adószám|VATIN_HU]] ([[VATIN]])

### [[MOD 10/LUHN|LUHN]]
- [[CAS Nummer]], Identifikator für Chemikalien
- [[FRANKREICH die Codes SIREN und SIRET für Unternehmen|SIRENE]]
- [[ÖSTERREICH Steuer-Identifikationsnummer (Abgabenkontonummer)|TIN_AT]] ([[TIN]])
- [[ITALIEN il numero di registrazione (Partita IVA)|VATIN_IT]] ([[VATIN]])
- [[SCHWEDEN Registreringsnummer för mervärdesskatt (Momsnummer)|VATIN_SE]] ([[VATIN]])

### [[MOD 11]]
- [[EC index number|ECIndexNumber]] für Gefahrenstoffe 
- [[EG-Nummer / EC number|EG-Nummer]] im Chemikalienrecht

### [[ISO/IEC_7064]] Norm
In der Norm werden fünf **reine** Systeme (pure) mit einen Divisor und drei **hybride** Systeme formal beschrieben.

<!--- reine Systeme : nur ein Divisor --->
### reines [[MOD 11-2]] System
### reines [[MOD 37-2]] System
### reines [[MOD 97-10]] System
verwendet in [[Leitweg ID]], LEI und [[IBAN]]
### reines [[MOD 661-26]] System
### reines [[MOD 1271-36]] System

<!--- hybride Systeme : zwei verschiedene Divisoren. --->
### hybrides [[MOD 11,10]] System
- [[DEUTSCHLAND Umsatzsteuer-Identifikationsnummer|VATIN_DE]] ([[VATIN]])
- [[DEUTSCHLAND persönliche Steuer-Identifikationsnummer (TIN)|TIN_DE]]
- [[KROATIEN Porez na dodanu vrijednost hrvatskog identifikacijski broj|VATIN_HR]] ([[VATIN]])
- [[KROATIEN Osobni identifikacijski broj (OIB)|TIN_HR]]

### hybrides [[MOD 27,26]] System
### hybrides [[MOD 37,36]] System
