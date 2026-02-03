<!--- ### TIN_PT --->

### PORTUGAL Número de identificação fiscal (NIF)
NIFs werden von der portugiesischen Steuerverwaltung zugewiesen. 

#### Abkürzungen
- NIF : Número de identificação fiscal / TIN

#### Aufbau
- `12345678p` : neun Ziffern 

Die ersten drei Ziffern haben eine Bedeutung:
- 1-3 : natürliche Person
- 45 : nicht ansässig
- 5 : juristische Person
- ... siehe pt wikipedia

#### Beispiele
Die TIN ist auf den eigens von der portugiesischen Steuerverwaltung ausgestellten TIN-Karten und auf der Bürgerkarte, bei der es sich um den amtlichen Personalausweis handelt, angeführt. 

- `502757191` : valide, als VATIN ungültig. Quelle bmf.gv.at
- `136695973` : valide, als VATIN ungültig. Quelle pruefziffernberechnung.de
- `501964843` : valide, als VATIN ungültig. Quelle https://old.formvalidation.io/validators/vat/
- `504308548` : valide, als VATIN ungültig. Quelle https://www.adresslabor.de/en/products/vat-id-no-check.html
- PT `510728189` : gültige VATIN. CLARANET II SOLUTIONS S.A., PORTO
- PT `501728210` : gültige VATIN. SAMORINOX MONTAGENS METALOMECANICAS LDA, SAMORA CORREIA
- PT `503067490` : gültige VATIN. LIVRARIA CAPA RICA LDA, COSTA DA CAPARICA

#### Prüfzeichensystem
Das verwendete [[MOD 11 Verfahren|MOD-11#i]] mit $${ G_i = i }$$ ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Die Prüfziffer ist die Differenz des Restes zu 11. Bei 10 wird 0 verwendet.

#### Quellen
- [different identification numbers Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Portugal) 
- [Wikipedia (pt)](https://pt.wikipedia.org/wiki/N%C3%BAmero_de_identifica%C3%A7%C3%A3o_fiscal))
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_PT.pdf|pdf/TIN_-_country_sheet_PT_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
