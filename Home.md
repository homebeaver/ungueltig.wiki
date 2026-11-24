Welcome to the **ungültig** wiki!

Es geht um Kodierungen, Validierung, Prüfziffern usw.

Zunehmend werden wir mit Codes konfrontiert. [[Ausweis|ICAO9303]]-, Steuer- und [[Kreditkartennummern|CreditCard]], [[IBAN]]. Welche sind gültig? Was bedeuten einige Codes?
Kodierungen haben eine begrenzte Gültigkeit. Beispiele: Anfang der 90 Jahre verschwand die 4-stellige Postleitzahl. Sie wurde durch eine 5-stellige ersetzt. Danach haben wir die [[Bankleitzahl|ABA RTN]] verabschiedet. [[Ländercode]]s sind uns geläufig DE, CH, usw. Welche ISO 3166-1 alpha-2 Codes sind gültig? Sind sie eindeutig? Hat jedes Land einen alpha-2 Code?

- [wikipedia Identifikatoren](https://de.wikipedia.org/wiki/Identifikator#Beispiele)
- [wikipedia ISO/IEC_7064 Norm](https://de.wikipedia.org/wiki/ISO/IEC_7064#Normierte_Systeme)
- [wikipedia Luhn ISO/IEC 7812-1](https://de.wikipedia.org/wiki/Luhn-Algorithmus)
- [wikipedia MRTD Reisedokumente ISO/IEC 7501](https://de.wikipedia.org/wiki/Machine_Readable_Travel_Documents)
- Projekt [[standard-validator]] mit Artifact [standard-validator.jar](https://mvnrepository.com/artifact/io.github.homebeaver/standard-validator)

# [[einfache Codes ohne Prüfziffern|einfache-Codes]]
## [[Ländercode]]s 
## [[Sprachcode]]s
## [[Währungen]]

# [[Codes mit Prüfziffern|Prüfziffern]]

## Prüfsummen und Prüfziffer
### [[Kalenderdatum]]

## Prüfzeichensysteme
### [[MOD 10]]
- [[IMO-Schiffsnummer]]n
- US-Bankleitzahlen [[ABA RTN]]
- [[Paketnummern|Paketeverfolgung]]
- [[ESTLAND Käibemaksukohustuslase registreeri-misnumber|VATIN_EE]] ([[VATIN]])
- [[UNGARN közösségi adószám|VATIN_HU]] ([[VATIN]])
### [[MOD 10/731|MOD 10#731]]
- [[ICAO Reisedokumente|ICAO9303]]
### [[MOD 10/LUHN|LUHN]]
- [[Kreditkarten|CreditCard]]-Nummern 
- [[Bahncard]] der DB
- [[CAS Nummer]], Identifikator für Chemikalien
- [[FRANKREICH die Codes SIREN und SIRET für Unternehmen|SIRENE]]
- [[ÖSTERREICH Steuer-Identifikationsnummer (Abgabenkontonummer)|TIN_AT]] ([[TIN]]), [[Vorteilscard|Bahncard]] der ÖBB
- [[ITALIEN il numero di registrazione (Partita IVA)|VATIN_IT]] ([[VATIN]])
- [[SCHWEDEN Registreringsnummer för mervärdesskatt (Momsnummer)|VATIN_SE]] ([[VATIN]])
- [[KANADA Social Insurance Number|SIN]]

### [[MOD 11]]
- [[EC index number|ECIndexNumber]] für Gefahrenstoffe 
- [[EG‐Nummer]] im Chemikalienrecht
- [Führerschein](https://de.wikipedia.org/wiki/F%C3%BChrerscheinnummer)e

<!-- [[image/Einschreiben.jpg]] -->
<img src="image/Einschreiben.jpg" width="300" />

- [Post- (UPU Standard)](https://de.wikipedia.org/wiki/S10_%28UPU_Standard%29) und [[Paketsendungen|Paketeverfolgung]]

### [[andere Moduli]]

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
