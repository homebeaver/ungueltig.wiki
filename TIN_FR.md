<!--- ### TIN_FR --->

### FRANKREICH numéro d’identification fiscale (NIF)
Die französischen Steuerbehörden erteilen allen natürlichen Personen, die zur Abgabe einer Steuererklärung verpflichtet sind, eine Steuer-Identifikationsnummer (numéro d’identification fiscale – NIF). Ursprünglich hieß die Nummer SPI.

Für juristische Personen ist die entsprechende Kennung die 9-stellige [[SIREN-Nummer|SIRENE#siren]].

Die NIF sollte nicht mit der Nummer der Sozialversicherung (NIRPP oder NIR) verwechselt werden.

#### Abkürzungen
- NIF : numéro d’identification fiscale
- SPI : simplification des procédures d'imposition
- NIRPP : numéro d'inscription au répertoire des personnes physiques

#### Aufbau
- `99 99 999 999 ppp` : die erste Ziffer ist eine „0“, „1“, „2“ oder eine „3“. Für die EDV-Verarbeitung muss die Nummer als Block von 13 Ziffern ohne Leerschritte werden, die numerischen Prüfzeichen sind 3-stellig.

#### Beispiele
- `30 23 217 600 053` : gültig, 
3023217600 mod 511 = 53
- `0000000001001` : gültig, die kleinst mögliche mit $${ \left( 0000000001 \right) \space {mod} \space 511 = \color{blue}001 }$$
- `3999999999331` : gültig, die größt mögliche mit $${ \left( \color{red}3 \color{grey}999999999 \right) \space {mod} \space 511 = \color{blue}331 }$$

#### Prüfzeichensystem
Das verwendete, einfache [[MOD-511]] Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

- Concaténer C1, C2, C3, C4, C5, C6, C7, C8, C9, C10 ;
- Obtenir le résultat **modulo 511** du résultat précédent
- Vérifier le nombre = Reste. Si reste <100, C11 = 0. Si reste <10, C11 = 0 et C12 = 0

#### Quellen
- [Wikipedia INSEE (en)](https://en.wikipedia.org/wiki/INSEE_code) 
- [Wikipedia (fr)](https://fr.wikipedia.org/wiki/Num%C3%A9ro_d%27immatriculation_fiscale)
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_FR.pdf|pdf/TIN_-_country_sheet_FR_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
