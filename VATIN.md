<!--- ## VATIN --->

## VAT identification number (VATIN)

Es gibt keine einheitliche VATIN in Europa. Jeder Staat hat ein eigenes Format dieser Nummer, ein anders Prüfzifferverfahren und eine eigene Benennung. Einheitlich ist die [Gültigkeitsprüfung](https://ec.europa.eu/taxation_customs/vies/#/vat-validation), die die EU im MwSt-Informationsaustauschsystem ([MIAS](https://de.wikipedia.org/wiki/Mehrwertsteuer-Informationsaustauschsystem)) anbietet. Mit MIAS-[VIES](https://en.wikipedia.org/wiki/VAT_Information_Exchange_System) werden MwSt-Nummern nicht nur validiert, es wird auch deren Gültigkeit festgestellt. MIAS ist eine Suchmaschine, sie ruft MwSt-Registrierungsdaten aus den Datenbanken der EU-Länder ab.
[[image/viesDE999999995.PNG]]
Beispiele: `DE 128514248` ist gültig während `DE 999999995` valide aber nicht gültig ist.

Für einige Länder werden bei gültigen Einträgen der Name und die Adresse des Unternehmens angezeigt. Wenn diese Angaben nicht erscheinen, bedeutet dies, dass der betreffende Staat diese Daten nicht zur Anzeige freigegeben hat.
[[image/viesFRK7399859412.PNG]]
<!--- siehe FAQ Q17 --->

- [VATIN (en wikipedia)](https://en.wikipedia.org/wiki/VAT_identification_number)
- [VIES-faq (ec.europa.eu)](https://ec.europa.eu/taxation_customs/vies/#/faq)
- [Nationale Websites zu Steuerfragen (ec.europa.eu)](https://taxation-customs.ec.europa.eu/national-tax-websites_de)
- [USt-IdNr in den EU-Mitgliedstaaten](https://www.bzst.de/SharedDocs/Downloads/DE/Merkblaetter/ust_idnr_aufbau.pdf)

pro Land Name, Format, Beispiele (mit Adresse?), PZ-Verfahren (öffentlich oder nicht) // TODO https://de.wikipedia.org/wiki/Security_through_obscurity

Land:| Bezeichnung (kurz): | Format: | Details:
-- | --------------------- | -------- | ---
AT | Umsatzsteuer-Identifikationsnummer (UID-Nr)                | U9999999n | [[VATIN_AT]] 
DE | [[Umsatzsteuer-Identifikationsnummer (USt-IdNr)| VATIN_DE]] | 99999999n | [[VATIN_DE]]
FR | le numéro d’identification à la taxe sur la valeur ajoutée | aa999999999
IT | il numero di registrazione IVA (P.IVA)                     | 9999999999n

### DEUTSCHLAND Umsatzsteuer-Identifikationsnummer 
USt-IdNr. DE neun, nur Ziffern 

### FRANKREICH le numéro d’identification à la taxe sur la valeur ajoutée 
keine FR elf, nur Ziffern bzw. die erste und / oder die zweite Stelle kann ein Buchstabe sein

### ITALIEN il numero di registrazione IVA 
P.IVA IT elf, nur Ziffern 

Partita IVA (IVA = Imposta sul Valore Aggiunto) 

Beispiel: `IT 00950501007` - gültig "BANCA D'ITALIA" aus https://github.com/digitalfondue/vatchecker

    x1-7 darf nicht 000000 sein
    y1-3 = 001-100, 120, 121

11 digits (the first 7 digits is a progressive number, the following 3 means the province of residence, the last digit is a check number 
- [Luhn's Algorithm](https://en.wikipedia.org/wiki/Luhn_algorithm) nach [(en wikipedia)](https://en.wikipedia.org/wiki/VAT_identification_number)
