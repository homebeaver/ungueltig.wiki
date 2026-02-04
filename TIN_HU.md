<!--- ### TIN_HU --->

### UNGARN adóazonosító jel
Ungarn stellt sowohl natürlichen als auch juristischen Personen TINs aus. Diese Länderseite enthält Angaben zu TINs, die natürlichen Personen ausgestellt werden („adóazonosító jel“). Diese TINs werden nicht auf amtlichen Identitätsnachweisen aufgeführt. Die TIN ist auf dem Chip des aktuellen Personalausweises gespeichert.

Eine natürliche Person erhält eine TIN-Karte spätestens, wenn sie ein steuerpflichtiges Einkommen erhält oder staatliche Subventionen beantragt. Die Zahlstelle muss diese Nummer in den Zahlungsunterlagen angeben. 

#### Abkürzungen
- adóazonosító jel : 10 Ziffern
- Adószám : 11-stellige Steuernummer

#### Aufbau
- `8gebtt999p` : 10 Ziffern. adóazonosító jel beginnend mit const `8`
- `gebtt` : Geburtsdatum, Anzahl der Tage seit dem 1. Januar 1867
- `999` : Geburtenzähler, um zwischen den am selben Tag geborenen zu 
- `p` : Die zehnte Ziffer der Steueridentifikationsnummer muss so sein, dass jede der ersten Ziffern mit der Seriennummer multipliziert wird, die die Anzahl der Einträge innerhalb der Kennung enthält. (Die erste Ziffer wird mit einer multipliziert, eine zweite Ziffer multipliziert mit zwei und so weiter.) Die Summe der so erhaltenen Zeiten wird durch 11 geteilt, und der Rest der Teilung muss der zehnten Ziffer entsprechen. Die Zahl der Geburten nach den Nummern 7 bis 9 wird nicht ausgegeben, wenn der Rest der 11. Teilung zehn beträgt. 

Die Prüfziffer wird gebildet, indem die ersten Ziffern jeweils mit der entsprechenden Ziffer der TIN multipliziert werden (erste Ziffer mit 1, zweite mit 2 usw.). Die Summe dieser Produkte wird durch 11 geteilt; der Rest der Division entspricht der zehnten Stelle. 
Ein Geburtenzähler kann nicht vergeben werden, wenn der Rest der Division durch 11 gleich 10 ist.
    
- `xxxxxxxp-y-zz` : Adószám : 11-stellige Steuernummer
- `1234567p` : Codenummer, die den Steuerzahler eindeutig identifiziert

#### Beispiele
Die TIN wird nicht auf amtlichen Identitätsnachweisen aufgeführt, sondern auf der ungarischen TIN Karte. Bei Personalausweisen, die nach dem 1.1.2016 ausgestellt wurden, ist die TIN auf dem Chip gespeichert. 
 
- `123456783` : gültig ΚΟΛΛΑΡΟΣ ΑΝΤΩΝΙΟΣ ΕΥΑΓΓΕΛΟΣ. Quelle: pruefziffernberechnung.de
- `040127797` : valide, Quelle: SAP 
- `023456780` : valide, aus https://old.formvalidation.io/validators/vat/

#### Prüfzeichensystem
Es wird eine Variante des [[MOD 11]] Verfahrens verwendet.

#### Quellen
- [Wikipedia (hu) Adóazonosító jel](https://hu.wikipedia.org/wiki/Ad%C3%B3azonos%C3%ADt%C3%B3_jel)
- [Wikipedia (en) National_identification_number](https://en.wikipedia.org/wiki/National_identification_number#Hungary) 
- [Wikipedia (hu) Adószám](https://hu.wikipedia.org/wiki/Ad%C3%B3sz%C3%A1m)
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_HU.pdf|pdf/TIN_-_country_sheet_HU_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
