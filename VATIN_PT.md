<!--- ### VATIN_PT --->

### PORTUGAL o número de identificacao para efeitos do imposto sobre o valor acrescentado 
Mit TIN identisch.

#### Abkürzungen
- NIF Número de identificação fiscal / TIN
- NIPC Número de Identificação de Pessoa Colectiva

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele
- PT `502757191` : valide, aber ungültig. Quelle bmf.gv.at
- PT `136695973` : valide, aber ungültig. Quelle pruefziffernberechnung.de
- PT `501964843` : valide, aber ungültig. Quelle https://old.formvalidation.io/validators/vat/
- PT `504308548` : valide, aber ungültig. Quelle https://www.adresslabor.de/en/products/vat-id-no-check.html
- PT `510728189` : gültig CLARANET II SOLUTIONS S.A., PORTO
- PT `501728210` : gültig SAMORINOX MONTAGENS METALOMECANICAS LDA, SAMORA CORREIA
- PT `503067490` : gültig LIVRARIA CAPA RICA LDA, COSTA DA CAPARICA

#### Länge und Formate
- neun, nur Ziffern, Prüfziffer hinten

#### Prüfzeichensystem
Das verwendete [[MOD 11 Verfahren|MOD-11#i]] mit $${ G_i = i }$$ ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064). Die Prüfziffer ist die Differenz des Restes zu 11. Bei 10 wird 0 verwendet.

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- Beispiel auf [pruefziffernberechnung.de](http://www.pruefziffernberechnung.de/U/USt-IdNr.shtml#PZPT)
- [pt.wikipedia](https://pt.wikipedia.org/wiki/N%C3%BAmero_de_identifica%C3%A7%C3%A3o_fiscal) mit Algorithemen



