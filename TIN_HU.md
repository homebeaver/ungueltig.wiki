<!--- ### TIN_HU --->

### UNGARN adóazonosító jel
Ungarn stellt sowohl natürlichen als auch juristischen Personen TINs aus. Für natürlichen Personen heißt die TIN „adóazonosító jel“. Die TIN ist auf dem Chip des aktuellen Personalausweises gespeichert.

Eine natürliche Person erhält eine TIN-Karte spätestens, wenn sie ein steuerpflichtiges Einkommen erhält oder staatliche Subventionen beantragt. Die Zahlstelle muss diese Nummer in den Zahlungsunterlagen angeben. 

#### Abkürzungen
- adóazonosító jel : 10 Ziffern
- Adószám : 11-stellige Steuernummer für jur.Personen `xxxxxxxp-y-zz`

#### Aufbau
- `8gebtt999p` : 10 Ziffern. adóazonosító jel beginnend mit const `8`
- `gebtt` : Geburtsdatum, Anzahl der Tage seit dem 1. Januar 1867, bei `36500` haben wir den 8. Dezember 1966
- `999` : Geburtenzähler, um am selben Tag Geborene zu unterscheiden 
- `p` : Die Prüfziffer wird gebildet, indem die ersten Ziffern jeweils mit der entsprechenden Position in der TIN multipliziert werden (erste Ziffer mit 1, zweite mit 2 usw.). Die Summe dieser Produkte wird durch 11 geteilt; der Rest der Division entspricht `p` an der zehnten Stelle [[MOD-11#index]] Variante. Ein Geburtenzähler wird nicht vergeben, wenn der Rest der Division durch 11 gleich 10 ist.
    

#### Beispiele
Die TIN wird nicht auf amtlichen Identitätsnachweisen aufgeführt, sondern auf der ungarischen TIN Karte. Bei Personalausweisen, die nach dem 1.1.2016 ausgestellt wurden, ist die TIN auf dem Chip gespeichert. 
 
- `8234560018` : erfunden, valide
- `840000001¿` : 2te Person am 8. Juli 1976 geboren 

#### Prüfzeichensystem
<!-- in chrom funktioniert der link: -->
Es wird eine Variante des [[MOD 11 #i Verfahrens|MOD-11#index]] verwendet.

#### Quellen
- [Wikipedia (hu) Adóazonosító jel](https://hu.wikipedia.org/wiki/Ad%C3%B3azonos%C3%ADt%C3%B3_jel)
- [Wikipedia (en) National_identification_number](https://en.wikipedia.org/wiki/National_identification_number#Hungary) 
- [Wikipedia (hu) Adószám](https://hu.wikipedia.org/wiki/Ad%C3%B3sz%C3%A1m)
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_HU.pdf|pdf/TIN_-_country_sheet_HU_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)
