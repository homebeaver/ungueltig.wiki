Welcome to the ungueltig wiki!

Es geht um Kodierungen, Validierung, Prüfziffern usw.

Zunehmend werden wir mit Codes konfrontiert. Ausweis-, Steuer- Kreditkartennummern, IBAN. Welche sind gültig? Was bedeuten einige Codierungen?
Kodierungen haben eine begrenzte Gültigkeit. Beispiele: Anfang der 90 Jahre verschwand die 4-stellige Postleitzahl. Sie wurde durch eine 5-stellige ersetzt. Ländercodes sind uns geläufig DE, CH, usw. Welche ISO 3166-1 alpha-2 codes sind gültig? Sind sie eindeutig? Hat jedes Land einen alpha-2 code?

- [wikipedia Identifikatoren](https://de.wikipedia.org/wiki/Identifikator#Beispiele)
- [wikipedia normierte Prüfzeichensysteme ISO/IEC_7064](https://de.wikipedia.org/wiki/ISO/IEC_7064#Normierte_Systeme)
- [wikipedia Luhn ISO/IEC 7812-1](https://de.wikipedia.org/wiki/Luhn-Algorithmus)
- http://www.pruefziffernberechnung.de/ - dort werden 56 Anwendungen aufgeführt
- http://commons.apache.org/proper/commons-validator/
- https://github.com/koblas/stdnum-js - codes by countries, from Albania (Vat Identifier) to ZA (South African Tax Identification Number)
- https://tarkistusmerkit.teppovuori.fi/tarkmerk.htm - finnisch mit vielen Algorithmen

# [[einfache Codes ohne Prüfziffern|einfache-Codes]]

# [[Codes mit Prüfziffern|Prüfziffern]]

## Prüfsummen und Prüfziffer

## Prüfzeichensysteme
### [[MOD 10]]
- [[ESTLAND Käibemaksukohustuslase registreeri-misnumber|VATIN_EE]] ([[VATIN]])
- [[UNGARN közösségi adószám|VATIN_HU]] ([[VATIN]])

### [[MOD 10/LUHN|LUHN]]
- [[FRANKREICH die Codes SIREN und SIRET für Unternehmen|SIRENE]]
- [[ITALIEN il numero di registrazione (Partita IVA)|VATIN_IT]] ([[VATIN]])
- [[SCHWEDEN Registreringsnummer för mervärdesskatt (Momsnummer)|VATIN_SE]] ([[VATIN]])

### [[ISO/IEC_7064]]
Normierung siehe - https://de.wikipedia.org/wiki/ISO/IEC_7064 : es gibt **reine** Systeme mit einen Divisor und **hybride** Systeme.
- https://github.com/DIN-DKE/ISO_7064__danieltwagner_iso7064

Beizeichnung: The first number following “MOD” in the designation is the modulus (Teilungsrest/Divisor) and the second number is the radix (Basiszahl).

<!--- reine Systeme : nur ein Divisor --->
### reines [[MOD 11-2]] System
### reines [[MOD 37-2]] System
### reines [[MOD 97-10]] System
- [[IBAN]]
- [[LEI]]
- [[Leitweg-ID]]
- [[BELGIEN le numéro d’identification à la taxe sur la valeur ajoutée|VATIN_BE]] ([[VATIN]])
### reines [[MOD 661-26]] System
### reines [[MOD 1271-36]] System

<!--- hybride Systeme : zwei verschiedene Divisoren. --->
### hybrides [[MOD 11,10]] System
- [[DEUTSCHLAND Umsatzsteuer-Identifikationsnummer|VATIN_DE]] ([[VATIN]])
- [[DEUTSCHLAND persönliche Steuer-Identifikationsnummer (TIN)|TIN_DE]]
- [[KROATIEN Porez na dodanu vrijednost hrvatskog identifikacijski broj|VATIN_HR]] ([[VATIN]])

### hybrides [[MOD 27,26]] System
### hybrides [[MOD 37,36]] System
