<!--- ### VATIN_GB --->

### GB und NORDIRLAND value added tax registration number 
Für den EU-Binnenmarkt spielen die GB-VATINs keine Rolle mehr. Aber die aus Nordirland. Denn seit dem Brexit gibt es keine wirtschaftliche EU-Grenze zwischen Nordirland und Irland. Nordirland wird als Teil der EU behandelt, dh. jedes Unternehmen benötigt eine Umsatzsteuer-Identifikationsnummer, um am freien Warenaustausch mit der EU teilzunehmen. Die VATIN-Nummer beginnt mit dem Ländercode. Nordirland hat aber Keinen, daher wird XI verwendet. Die nordirische **VAT Reg.No** ist genauso aufgebaut wie die GB-VATINs.

Zum Validieren kann der [UK check-vat Service](https://www.tax.service.gov.uk/check-vat-number/enter-vat-details) verwendet werden, da jede XI-nr auch eine GB-nr ist.

In den Jahren 2009, 2010 drohten den Briten die Nummern auszugehen. Man hat daher den Prüfziffer Algorithmus erweitert um die "9755"-Variante. Seit dem gibt es zu 7-stelligen zwei Prüfziffern, die eine valide VATIN ergeben.
<!--
VAT (United Kingdom (and Isle of Man) VAT registration number). The VAT number can either be a 9-digit standard number, a 12-digit standard number followed by a 3-digit branch identifier, a 5-digit number for government departments (first two digits are GD) or a 5-digit number for health authorities (first two digits are HA). The 9-digit variants use a weighted checksum.
-->

#### Abkürzungen
- VAT Reg.No.

#### Freigabe 
- Konstruktionsregeln : JA
- Name und Adresse : JA

#### Beispiele
Mitgliedstaat / Nordirland | XI
---- | ----
MwSt-Nummer | `110305878`
Name | [BULLSEYE COUNTRY SPORT LTD](https://www.bullseyecountrysport.co.uk/contact-us-2-w.asp)
Adresse | 20 DROMORE ROAD, CALEDON, BT68 4XS

- XI `110305878` : gültig [bullseyecountrysport](https://www.bullseyecountrysport.co.uk/contact-us-2-w.asp)
- XI `366303068` : gültig [donnellygroup.co.uk](https://www.donnellygroup.co.uk/) Company Info Reg. Company Number: NI 643, VAT Reg. No. GB366303068, GB366303013 ist HUITAIHK TECHNOLOGY LIMITED, ABERDEEN

- XI `174918964` : valide, aber ungültig da nicht in Nordirland 
- GB `174918964` : gültig, valid UK VAT number: RESPOND HEALTHCARE LIMITED, CARDIFF 

- GB `613451470` : gültig, UNIVERSITY OF LEEDS. Aus [adresslabor.de](https://www.adresslabor.de/en/products/vat-id-no-check.html)

- GB `107328000` : gültig, IBM UNITED KINGDOM LIMITED
- GB `107328000001` Nr mit Niederlassung : gültig, IBM UK RENTALS LTD
- GB `107328000002` Nr mit Niederlassung : gültig, IBM UNITED KINGDOM HOLDINGS LTD

- GB `766800804` : gültig, IDOX SOFTWARE LTD
- GB `980780684` : ungültig. Aus [formvalidation.io](https://old.formvalidation.io/validators/vat/) und [koblas/stdnum-js](https://github.com/koblas/stdnum-js/blob/main/src/gb/vat.spec.ts)
- GB `340804329` : gültig, SUNS LIFESTYLE LIMITED

- GB `888801276` : == `GD012` gültig, CENTRE FOR MANAGEMENT & POLICY STUDIES CIVIL SERVICE COLLEGE
- GB `888850259` : == `HA502` gültig, DEFENCE ELECTRONICS AND COMPONENTS AGENCY
- GB `888851256` : == `HA512` gültig, HIGH SPEED TWO (HS2) LIMITED

- XI/GB `434031494` : valide, aber nicht gültig (aus AT-Doku)

VAT Mod 97   :  GB 562235945 nicht gültig

VAT Mod 9755 :  GB 562235987 nicht gültig

#### Länge und Formate
- neun oder zwölf, nur Ziffern 
- $${\color{grey}1234567 \color{blue}pp \color{lightgrey}001}$$ : hinter den Prüfziffern steht eine dreistellige Nummer der Niederlassung, die für die Validierung nicht benötigt wird 

- $${\color{orange}8888 \color{grey}123 \color{blue}pp}$$ für Verwaltungen und Gesundheitswesen: statt fünfstellig mit ersten zwei Stellen `GD` oder `HA`;
 
Das ist doch widersprüchlich, was das bzst.de da schreibt! en-wiki: The current modulus-97 series ran out during 2010, so a parallel series of numbers was introduced from November 2009 for new registrations, restarting at 100 nnnn nn and following the same format but with the last two digits derived from an alternative algorithm known as "9755"

In der AT-Doku steht noch das GB-Format. MOD97!

Format 1 : This format applies to Government departments and Health authorities. Also GD123 oder HA567. Wo bleibt die PZ? Das klärt en-wiki:
The GD and HA formats may also be formatted as GB888 8xxx yy for EU compatibility, where xxx is the 3-digit number from the short format and yy is the 2-digit modulus-97 check number.

Format 2 : This format applies to all others 

UK VAT number consists of 7 digits plus 2 check digits (XX-XXXX-CD) Q.:VAT Forum 10 March 2009.ppt


#### Prüfzeichensystem
Die verwendete Variante des MOD 97 Verfahrens ist kein [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

##### The "9755" algorithm
https://discover.hubpages.com/business/Check-VAT-Numbers-UK

1. Extract first digits: The first 7 digits of the VAT number are taken.

2. Calculate modulus 97: These 7 digits are multiplied by their respective weights (8, 7, 6, 5, 4, 3, 2) and summed. The result is then divided by 97, and the remainder is obtained.

3. Subtract: The remainder is subtracted from 55.
4. Check against last 2 digits: If the result of the subtraction matches the last 2 digits of the VAT number, the number is considered valid. Otherwise, it's invalid.

Additional Considerations:

Negative results: 
- If the subtraction result is negative, 42 is added to it before comparing with the last 2 digits.

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) enthält Infos auch für andere Länder
- [sap.com](https://help.sap.com/docs/SUPPORT_CONTENT/crm/3354676284.html)
- [gov.uk/hmrc-internal-manuals](https://www.gov.uk/hmrc-internal-manuals/vat-government-and-public-bodies/vatgpb9400)



