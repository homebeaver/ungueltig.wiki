<!--- ### VATIN_FR --->

### le numéro d’identification à la taxe sur la valeur ajoutée
Die französische VATIN wird aus [[SIREN|SIRENE#siren]] gebildet, die zweistellige Prüfziffer wird vorangestellt.

[sima.cat](http://sima.cat/nif.php) : "There are more than one possible check digit C(1-2) for a given N(1-9), thus, it isn't possible to compute it."

#### Abkürzungen
- ID. TVA

#### Freigabe
- Konstruktionsregeln : NEIN
- Name und Adresse : JA
 
#### Beispiele
- FR `55502090897` : gültig, aus [flexitec.fr](http://www.flexitec.fr/contact/index.html)
- FR `62914691134` : gültig, aus [renoloctp-44.fr](https://www.renoloctp-44.fr/mentions-legales)
- FR `39423495704` : gültig, aus [tibco.fr](https://www.tibco.fr/mentions-legales/)
- FR `56395208796` : gültig, aus [dekra-norisko.fr](https://www.dekra-norisko.fr/mentions-legales,id-39)
- FR `21431506443` : gültig, aus [de-pinho.fr](https://www.de-pinho.fr/mentions-legales/)
- FR `87791184211` : gültig, aus [hoffert-architecture.com](https://hoffert-architecture.com/fr/page/mentions-legales)
- FR `82419238647` : gültig, aus [kisscut-68.fr](https://www.kisscut-68.fr/mentions-legales/)
- FR `58349403683` : gültig, aus [emtez.fr](https://www.emtez.fr/mentions-l%C3%A9gales)
- FR `50818467615` : gültig, aus [123parebrise.fr](https://www.123parebrise.fr/mentions-legales/)
- FR `42916220106` : gültig, aus [sccu-colmar.fr](https://www.sccu-colmar.fr/Mentions-legales.html)
- FR `85343262622` : [lidl.de](https://corporate.lidl.fr/imprint)
- FR `88882736077` : [e.leclerc](https://www.e.leclerc/e/mentions-legales)
- FR `40303265045` : gültig : Name SA SODIMAS; Adresse 11 RUE AMPERE, 26600 PONT DE L ISERE / Quelle: [anghelvalentin](https://github.com/anghelvalentin/CountryValidator/blob/master/CountryValidator.Tests/CountriesValidators/FranceValidatorTests.cs)
- FR `23334175221` : gültig : Name SAS UNITED PARCEL SERVICE FRANCE SAS / Quelle: dto 
- FR `K7399859412` : gültig : Name [ALTEA EXPERTISE COMPTABLE](https://www.altea-expertise-comptable.fr/mentionslegales) / Quelle: dto und [koblas/stdnum-js](https://github.com/koblas/stdnum-js/blob/main/src/fr/tva.spec.ts)
- FR `00300076965` : valide, aber ungültig aus [sap.com](https://help.sap.com/docs/SUPPORT_CONTENT/crm/3354674613.html)
- FR `83404833048` : valide, aber ungültig weil nicht mehr aktiv (Établissement fermé depuis le 31/12/2021 au répertoire Sirene), aus [en.wikipedia](https://en.wikipedia.org/wiki/VAT_identification_number)

Das Beispiel `2H123456789` aus [sima.cat](http://sima.cat/nif.php) ist ungültig, weil `123456789` keine valide SIREN ist.

#### Sonderfall Monaco
Monaco ist kein EU-Mitglied: der Zwergstaat unterhält enge Beziehungen zu Frankreich. Monaco hat ein eigenes Firmenregister und ein eigenes Steuersystem, das sich von dem Frankreichs unterscheidet. Dies schließt auch die Umsatzsteuer ein. Es gibt Sonderregelungen, die es Unternehmen in Monaco ermöglichen, eine französische VATIN-Nummer zu erhalten. Solche VATINs beinhalten keine gültige aber valide [[SIREN|SIRENE]]. Sie beginnt mit einer `0`.
- FR `37000005990` : gültig [mathez-monaco.com](https://www.mathez-monaco.com/fr/legal/), `000005990` ist keine valide SIREN! (`000005991` wäre es)
- FR `64000059252` : [mc3r.mc](https://mc3r.mc/mentions-legales/), dto
- FR `03000116300` : [ibcmonaco.com](https://ibcmonaco.com/en/legal-information/), dto

#### Länge und Formate
- elf, nur Ziffern bzw. die erste und / oder die zweite Stelle kann ein Buchstabe sein (Prüfziffer)
- es können nicht beide Stellen Buchstaben sein
- $${\color{blue}pp \color{grey}123456789}$$ : old-style
- $${\color{blue}Pp \color{grey}123456789}$$ : new-style or
- $${\color{blue}pP \color{grey}123456789}$$

#### Prüfzeichensystem

Das verwendete MOD 97 Verfahren ist **kein** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen

- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) Einer Veröffentlichung der Konstruktionsregeln der Umsatzsteuer Identifikationsnummern wurde nicht zugestimmt.
- Algorithmus auf [sap.com](https://help.sap.com/docs/SUPPORT_CONTENT/crm/3354674613.html)



