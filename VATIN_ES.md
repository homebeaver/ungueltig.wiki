<!--- ### VATIN_ES --->

### SPANIEN el número de identificación a efectos del Impuesto sobre el Valor Anadido 
Es gibt mehrere Formate. Die erste Stelle gibt einen Hinweis auf das Format.

#### Abkürzungen
- NIF-IVA
- N.IVA
- DNI : Documento nacional de identidad
- NIE : Número de Identificación de Extranjero (Ausländer-Identifikationsnummer)

#### Freigabe 
- Konstruktionsregeln : NEIN
- Name und Adresse : NEIN 

#### Beispiele
- ES `A60195278` : gültig, LIDL SUPERMERCADOS, S.A.U.
- ES `A13585625` : valide, aber ungültig. Firmensteuernummer, aus pruefziffernberechnung.de
- ES `54362315K` : valide, aber ungültig. Privatperson, gleiche Quelle.
- ES `14567852X` : nicht valide. Privatperson, aus sap.com und
- ES `A58818501` : valide, aber ungültig 
- ES `X2482300W` `B58378431`: gültig aus https://old.formvalidation.io/validators/vat/
- ES `54362315K` `X5253868R` `M1234567L` `J99216582` `B64717838` : valide, aber ungültig (gleiche Quelle), 
- ES `54362315Z` `X2482300A` `J99216583` : nicht valide (gleiche Quelle).
- ES `B28318236` `B63618474` `F20096525` gültig aus https://www.adresslabor.de/en/products/vat-id-no-check.html
- ES `B63879597` `J61863718` sind valide, aber ungültig 
- ES `W8265365J` : gültig aus [stdnum-js](https://github.com/koblas/stdnum-js/blob/main/src/es/cif.spec.ts)
- ES `J99216582` `B86670460` `Q2876031B` `N0112768G` sind valide, aber ungültig 

#### Länge und Formate
- neun, die erste oder die letzte Stelle kann ein Buchstabe sein und gibt einen Hinweis auf das Format.

- erste Stelle numerisch : Privatperson, die VATIN (==TIN) ist mit der Personenkennzahl des Personalausweises ([DNI](http://www.pruefziffernberechnung.de/D/DNI.shtml)) identisch, das Prüfzeichen wird per MOD 23 berechnet.
- erste Stelle einer der Buchstaben `XYZ` : [NIE](https://es.wikipedia.org/wiki/N%C3%BAmero_de_identidad_de_extranjero) (==TIN), das Prüfzeichen wird per MOD 23 berechnet.
- erste Stelle einer der Buchstaben `KLM` :  (==TIN) für Personen unter 14 Jahren ohne DNI (K), im Ausland lebende Spanier (L), Ausländer ohne NIE (M). Prüfzeichen wird ebenfalls per MOD 23 berechnet.

##### Firmensteuernummer
- bei anderen Buchstaben handelt sich um eine Firmensteuernummer (NIF-IVA), das Prüfzeichen wird per LUHN berechnet und kann ein Buchstabe sein:
- $${\color{orange}A \color{grey}1234567 \color{blue}P}$$ : NIF-IVA

Formato | Destinatario
------- | --
`P` + 7 dígitos + dígito control (alfabético) | Corporaciones Locales
`Q` + 7 dígitos + dígito control (alfabético) | Organismos públicos
`R` + 7 dígitos + dígito control (alfabético) | Congregaciones e instituciones religiosas
`S` + 7 dígitos + dígito control (alfabético) | Órganos de la Administración del Estado y de las Comunidades Autónomas
`N` + 7 dígitos + dígito control (alfabético) | Entidades extranjeras
`W` + 7 dígitos + dígito control (alfabético) | Establecimientos permanentes de entidades no residentes en España

##### Steuernummer für Personen
- $${\color{orange}9 \color{grey}1234567 \color{blue}P}$$ : Personenkennzahl (DNI)
- $${\color{orange}K \color{grey}1234567 \color{blue}P}$$ : andere DNI
- $${\color{orange}X \color{grey}1234567 \color{blue}P}$$ : NIE (Ausländer)

#### Prüfzeichensystem
[[MOD 23]] und [[LUHN]]

Das verwendete MOD 23 Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) : Einer Veröffentlichung der Konstruktionsregeln der spanischen Umsatzsteuer-Identifikationsnummer wurde nicht zugestimmt. 
- Der Algorithmus auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZES) ohne Hinweis auf LUHN
- [Formatos válidos para el NIF juntadeandalucia.es](http://www.juntadeandalucia.es/servicios/madeja/contenido/recurso/677)


