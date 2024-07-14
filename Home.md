Welcome to the ungueltig wiki!

Es geht um Kodierungen, Validierung, Prüfziffern usw.

- [wikipedia Identifikatoren](https://de.wikipedia.org/wiki/Identifikator#Beispiele)
- https://de.wikipedia.org/wiki/ISO/IEC_7064
- http://www.pruefziffernberechnung.de/ - dort werden 56 Verfahren aufgeführt
- http://commons.apache.org/proper/commons-validator/
- https://github.com/koblas/stdnum-js - codes by countries, from Albania (Vat Identifier) to ZA (South African Tax Identification Number)

Zunehmend werden wir mit Codes konfrontiert. Welche sind gültig? Was bedeuten sie?
Kodierungen haben eine begrenzte Gültigkeit. Beispiele: Anfang der 90 Jahre verschwand die 4-stellige Postleitzahl. Sie wurde durch eine 5-stellige ersetzt. Ländercodes sind uns geläufig DE, CH, usw. Welche ISO 3166-1 alpha-2 codes sind gültig? Sind sie eindeutig? Hat jedes Land einen alpha-2 code?

# [[einfache Codes ohne Prüfziffern|einfache-Codes]]

# [[Codes mit Prüfziffern|Prüfziffern]]

Alle Verfahren sind weder für die automatische Fehlerkorrektur noch zur Abwehr gezielter Fälschungen geeignet.

## Bankleitzahlen und IBAN

Im Zahlungsverkehr ist eine Validierung unerlässlich. Mit der Globalisierung wurde die IBAN eingeführt, die inzwischen ein europäischer Exportschlager geworden ist. In fast 80 Ländern gibt es sie:

- [IBAN](https://de.wikipedia.org/wiki/Internationale_Bankkontonummer#Pr%C3%BCfsumme)

### Umsatzsteuer-Identifikationsnummer

Die [USt-IdNr](https://de.wikipedia.org/wiki/Umsatzsteuer-Identifikationsnummer) ist eine eigenständige Nummer, die Unternehmen in Deutschland zusätzlich zur Steuernummer vom [BZSt](https://www.bzst.de/DE/Unternehmen/Identifikationsnummern/Umsatzsteuer-Identifikationsnummer/Vergabe_USt_IdNr/vergabe_ust_idnr_node.html) erteilt wird. Die Identifikationsnummer dient zur Abwicklung des Waren- und Dienstleistungsverkehrs innerhalb der EU. 

## Algorithmus Kategorie: MOD 10

### CAS-Nummer

- [CAS(Chemical Abstracts Service)-Registernummer (de.wikipedia)](https://de.wikipedia.org/wiki/CAS-Nummer)
- https://commonchemistry.cas.org/api-overview
- Beispiel: https://commonchemistry.cas.org/detail?cas_rn=58-08-2
- https://commonchemistry.cas.org/api/search?q=water

## Algorithmus Kategorie: MOD 11

### EG-Nummer (EC number)

- [EG-Stoff-Inventar des Europäischen Chemikalienrechts](https://de.wikipedia.org/wiki/EG-Nummer)

### EG-Index-Nummer

- [EG-Index-Nummer für Gefahrstoffe](https://de.wikipedia.org/wiki/EG-Index-Nummer)

## Algorithmus Kategorie: MOD 10 (Luhn)

### SIRENE

https://api.insee.fr/catalogue/site/themes/wso2/subthemes/insee/pages/sign-up.jag

URL d’accès au service avec recherche de la totalité des périodes historiques :
https://api.insee.fr/entreprises/sirene/V3/siren/{siren}
https://api.insee.fr/entreprises/sirene/V3/siren/123456782

URL d’accès au service avec le paramètre date qui renvoie uniquement la période comprenant cette date :
https://api.insee.fr/entreprises/sirene/V3/siren/{siren}?date={date}


## Algorithmus Kategorie: MOD 97-10

### IBAN

[Bankendaten](https://github.com/homebeaver/bankdata/blob/main/README-de.md)

### LEI

### Leitweg-ID
- 