<!--- ## VATIN --->

## VAT identification number (VATIN)

Es gibt keine einheitliche VATIN in Europa. Jeder Staat hat ein eigenes Format dieser Nummer, ein anders Prüfzifferverfahren und eine eigene Benennung. Einheitlich ist die [Gültigkeitsprüfung](https://ec.europa.eu/taxation_customs/vies/#/vat-validation), die die EU im MwSt-Informationsaustauschsystem ([MIAS](https://de.wikipedia.org/wiki/Mehrwertsteuer-Informationsaustauschsystem)) anbietet. Mit MIAS-[VIES](https://en.wikipedia.org/wiki/VAT_Information_Exchange_System) werden MwSt-Nummern auf deren Gültigkeit geprüft. MIAS ist eine Suchmaschine, sie ruft MwSt-Registrierungsdaten aus den Datenbanken der EU-Länder ab.
[[image/viesDE999999995.PNG]]
Beispiele: `DE 128514248` ist gültig während `DE 999999995` valide aber nicht gültig ist.

Für einige Länder werden bei gültigen Einträgen der Name und die Adresse des Unternehmens angezeigt. Wenn diese Angaben nicht erscheinen, bedeutet dies, dass der betreffende Staat diese Daten nicht zur Anzeige freigegeben hat.
[[image/viesFRK7399859412.PNG]]
<!--- siehe FAQ Q17 --->

Diese links liefern Informationen zur VATIN:
- [VATIN (en wikipedia)](https://en.wikipedia.org/wiki/VAT_identification_number) mit Hinweisen zur Algorithmen (auch nicht EU-Länder)
- [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml) - mit Algorithmen 
- http://sima.cat/nif.php - mit Algorithmen
- [sap.com](https://help.sap.com/docs/SUPPORT_CONTENT/crm/3354676284.html)
- [VIES-faq (ec.europa.eu)](https://ec.europa.eu/taxation_customs/vies/#/faq) [VIES-monitoring](https://ec.europa.eu/taxation_customs/vies/#/self-monitoring)
- [Nationale Websites zu Steuerfragen (ec.europa.eu)](https://taxation-customs.ec.europa.eu/national-tax-websites_de)
- [USt-IdNr in den EU-Mitgliedstaaten PDF von bzst.de](https://www.bzst.de/SharedDocs/Downloads/DE/Merkblaetter/ust_idnr_aufbau.pdf)
- lookuptax.com [check-vat-number](https://lookuptax.com/docs/check-vat-number-free-links-to-official-national-database-search-VAT-number) und [github](https://github.com/lookuptax/lookup-guide/blob/main/docs/check-vat-number.md)
<!---
- Beispiele: https://old.formvalidation.io/validators/vat/ hinter formvalidation steckt https://github.com/ongudidan/classicads
- validatoren in Ruby: https://github.com/yolk/valvat/
--->

Viele Länder (ES, FR, GR, ...) machen keine Angaben, wie deren VATIN aufgebaut ist [„Sicherheit durch Unklarheit“](https://de.wikipedia.org/wiki/Security_through_obscurity). Die EU-Vorgabe war ja auch sehr vage: Länderprefix und bis 12 Zeichen mit einem [Prüfziffernverfahren](https://de.wikipedia.org/wiki/Pr%C3%BCfziffer) versehen. Die folgende Tabelle verschafft einen Überblick.

$${\color{blue}p \space P}$$ : Prüfziffer numerisch, alpha <br>
$${\color{black}U}$$ : Konstanter Wert <br>
$${\color{grey}0123 \space ABC}$$ : Ziffern oder Buchstaben <br>
$${\color{red}01 \space ab}$$ : eingeschränkter Zeichenvorrat <br>
$${\color{orange}901231}$$ : spezielle Codierung, z.B. Datum 90-12-31

Details | Bezeichnung (kurz) | Format | [Prüfzeichensystem](https://de.wikipedia.org/wiki/ISO/IEC_7064)
------- | ------------------ | ------ | ---
[[VATIN_AT]] | Umsatzsteuer-Identifikationsnummer (UID-Nr)                | $${\color{black}U \color{grey}9999999 \color{blue}p}$$ | MOD 10 Variante
[[VATIN_BE]] | Numéro T.V.A. BTW-nummer (Nº TVA BTW-nr.)                  | $${\color{grey}02345678 \color{blue}pp}$$              | [[MOD 97-10]] Variante
[[VATIN_BG]] | Dank dobawena stoinost (DDS)                               | $${\color{grey}12345678 \color{blue}p}$$ <br> $${\color{orange}901231  \color{grey}01 \color{orange}2 \color{blue}p}$$  | MOD 11 <br> MOD 10
[[VATIN_CY]] | Arithmos Egrafis FPA (ΦΠΑ)                                 | $${\color{red}02 \color{grey}345678 \color{blue}P}$$   | MOD 26
[[VATIN_CZ]] | danove identifikacni cislo (DIC)                           | $${\color{red}8 \color{grey}234567 \color{blue}p}$$ <br> $${\color{black}6 \color{grey}4090392 \color{blue}p}$$ <br> $${\color{orange}901231 \color{grey}012 \color{blue}p}$$ | MOD 11
[[VATIN_DE]] | Umsatzsteuer-Identifikationsnummer (USt-IdNr)              | $${\color{grey}12345678 \color{blue}p}$$               | [[MOD 11,10]]
[[VATIN_DK]] | momsregistreringsnummer (SE-nr.)                           | $${\color{grey}12345678}$$                             | [[MOD 11]] 
[[VATIN_EE]] | Käibemaksukohustuslase registreeri-misnumber (KMKR-number) | $${\color{grey}12345678 \color{blue}p}$$               | [[ MOD-10#371]]
[[VATIN_EL]] | Arithmos Forologikou Mitroou FPA (A.Φ.M.)                  | $${\color{grey}12345678 \color{blue}p}$$               | [[MOD 11-2]] Variante
[[VATIN_ES]] | el número de identificación a efectos del Impuesto sobre el Valor Anadido (N.IVA) | $${\color{orange}X \color{grey}1234567 \color{blue}P}$$ | [[LUHN]] + MOD 23
[[VATIN_FI]] | Arvonlisâverorekisterointi-numero (ALV-NRO)                | $${\color{grey}1234567 \color{blue}p}$$                | [[MOD 11-2]] Variante
[[VATIN_FR]] | le numéro d’identification à la taxe sur la valeur ajoutée | $${\color{blue}pp \color{grey}123456789}$$ <br> $${\color{blue}Pp \color{grey}123456789}$$ <br> $${\color{blue}pP \color{grey}123456789}$$ | MOD 97
[[VATIN_HR]] | Porez na dodanu vrijednost hrvatskog identifikacijski broj (PDV ID) | $${\color{grey}1234567890 \color{blue}p}$$    | [[MOD 11,10]]
[[VATIN_HU]] | közösségi adószám (ÁFA)                                    | $${\color{grey}1234567 \color{blue}p}$$                | [[MOD-10#9731]]
[[VATIN_IE]] | value added tax identification number (VAT No)             | $${\color{grey}1234567 \color{blue}P}$$ <br> $${\color{grey}1234567 \color{blue}P \color{red}A}$$ | MOD 23
[[VATIN_IT]] | il numero di registrazione IVA (P.IVA)                     | $${\color{grey}1234567890 \color{blue}p}$$             | [[LUHN]]
[[VATIN_LT]] | Pridetines vertes mokescio moketojo kodas (PVM MK)         | $${\color{grey}12345678 \color{blue}p}$$ <br> $${\color{grey}12345678901 \color{blue}p}$$ | MOD 11
[[VATIN_LU]] | le numéro d’identification à la taxe sur la valeur ajoutée | $${\color{grey}123456 \color{blue}pp}$$                | MOD 89
[[VATIN_LV]] | pievienotāsvērtības nodokļa reģistrācijas numurs (PVN)     | $${\color{red}4 \color{grey}234567890 \color{blue}p}$$ <br> $${\color{red}31 \color{orange}1299 \color{red}1 \color{grey}890 \color{blue}p}$$ <br> $${\color{red}32 \color{grey}34567890 \color{blue}p}$$ | MOD 11
[[VATIN_MT]] | value added tax identification number (VAT No)             | $${\color{grey}123456 \color{blue}pp}$$                   | MOD 37
[[VATIN_NL]] | BTW-identificatienummer (OB-Nummer)                        | $${\color{grey}12345678 \color{blue}p \color{black}B \color{lightgrey}12}$$ <br> $${\color{grey}123456789 \color{black}B \color{blue}pp }$$ | [[MOD 11#i]] <br> [[MOD 97-10]]
[[VATIN_PL]] | Numer identyfikacji podatkowej (NIP)                       | $${\color{orange}123 \color{grey}456789 \color{blue}p}$$  | [[MOD 11]]
[[VATIN_PT]] | o número de identificacao para efeitos do imposto sobre o valor acrescentado (NIPC) | $${\color{grey}12345678 \color{blue}p}$$ | [[MOD 11#i]]
[[VATIN_RO]] | cod de înregistrare în scopuri de TVA (TVA)                | $${\color{red}1 \color{grey}(23456789) \color{blue}p}$$   | [[MOD 11]]
[[VATIN_SE]] | Registreringsnummer för mervärdesskatt (MomsNr.)           | $${\color{grey}123456789 \color{blue}p \color{black}01}$$ | [[LUHN]]
[[VATIN_SI]] | davčna številka (DDV)                                      | $${\color{red}1 \color{grey}234567 \color{blue}p}$$       | [[MOD 11#i]]
[[VATIN_SK]] | Identifikačné číslo pre daň z pridanej hodnoty (IČ DPH)    | $${\color{grey}1234567890}$$                              | [[MOD 11]]
[[VATIN_GB]] | value added tax registration number (VAT Reg.No.)          | $${\color{grey}1234567 \color{blue}pp \color{lightgrey}001}$$ <br> $${\color{orange}8888 \color{grey}123 \color{blue}pp}$$     | MOD 97, 9755

### [[BELGIEN le numéro d’identification à la taxe sur la valeur ajoutée|VATIN_BE]]
### [[DEUTSCHLAND Umsatzsteuer-Identifikationsnummer|VATIN_DE]] 

### [[ESTLAND Käibemaksukohustuslase registreeri-misnumber|VATIN_EE]]
### [[FINNLAND Arvonlisâverorekisterointi-numero|VATIN_FI]]
### [[FRANKREICH le numéro d’identification à la taxe sur la valeur ajoutée|VATIN_FR]] 

### [[GRIECHENLAND Arithmos Forologikou Mitroou FPA|VATIN_EL]]
### [[ITALIEN il numero di registrazione IVA|VATIN_IT]] 
### [[LETTLAND pievienotāsvērtības nodokļa reģistrācijas numurs|VATIN_LV]]

### [[NORDIRLAND value added tax registration number|VATIN_GB]]

### [[ÖSTERREICH Umsatzsteueridentifikationsnummer|VATIN_AT]]
### [[POLEN Numer identyfikacji podatkowej|VATIN_PL]] 

