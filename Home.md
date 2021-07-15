Welcome to the ungueltig wiki!

Es geht um Kodierungen, Validierung, Prüfziffern usw.

- https://de.wikipedia.org/wiki/ISO/IEC_7064
- http://www.pruefziffernberechnung.de/ - dort werden 56 Verfahren aufgeführt
- http://commons.apache.org/proper/commons-validator/
- https://github.com/koblas/stdnum-js - codes by countries, from Albania (Vat Identifier) to ZA (South African Tax Identification Number)

Zunehmend werden wir mit Codes konfrontiert. Welche sind gültig? Was bedeuten sie?
Kodierungen haben eine begrenzte Gültigkeit. Beispiele: Anfang der 90 Jahre verschwand die 4-stellige Postleitzahl. Sie wurde durch eine 5-stellige ersetzt. Ländercodes sind uns geläufig DE, CH, usw. Welche ISO 3166-1 alpha-2 codes sind gültig? Sind sie eindeutig? Hat jedes Land einen alpha-2 code?

# einfache Codes ohne Prüfziffern

## ISO 3166-1 alpha-2 [country codes](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Decoding_table)

Bei 26 Buchstaben gibt es 676 potenzielle Codes. Derzeit gibt es lt. UNO 193 Staaten. Also sind nicht alle Codes vergeben. Aber es sind mehr Codes als 193 vergeben. Manche Fragen/Antworten sind politisch: welcher Code soll für Grossbritanien verwendet werden? UK oder GB? Beide existieren. Jersey und Guernsey haben eigene Codes, Isle of Man auch. Was ist mit Schottland und Nordirland? Sehr politisch! Zum Glück sind die Codes SC und NI bereits vergeben. Zurück zum Kontinent. Kosovo hat nocht keinen Code, obwohl in der IBAN bereits XK verwendet wird. DD für DDR ist nicht mehr gültig und könnte neu vergeben werden. Wie GE für Georgien, GE stand mal für pazifische Gilbert and Ellice Islands aus denen Tuvalu und Kiribati hervorging.

## Sprachen

Bei Sprachen wird es komplexer. Die ISO Norm 693 verwendet auch alpha-2 codes, aber kleingeschrieben. Beim Einrichten vom PC oder Telefon geben wir als Sprache *DE_de* ein. In Österreich AT_de, in der Schweiz CH_de oder CH_fr oder CH_it. Was ist eigentlich mit rhätoromanisch? CH_rm ! Es gibt viel mehr Sprachen als Länder. Daher gibt es [ISO 693-2 und 693-3](https://de.wikipedia.org/wiki/ISO_639) als 3-stelligen Code. Mit der Eindeitigkeit wird es auch schwieriger, denn es gibt *ger* und *deu*, das je nach Kontext korrekt ist.