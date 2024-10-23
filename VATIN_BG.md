<!--- ### VATIN_BG --->

### BULGARIEN Dank dobawena stoinost 
Als [[VATIN]] wird die [[TIN]] mit Prefix `BG` verwendet. Es gibt mehrere Formate, Firmensteuernummer sind neunstellig. Privatpersonen haben eine zehnstellige ЕГН. Nationale Prüfung auf [nra.bg/report-cash-terminal](https://portal.nra.bg/details/report-cash-terminal).
<!---
koblas/stdnum-js : The Bulgarian VAT (Данък върху добавената стойност) number 
 * is either 9 (for legal entities)
 * or 10 digits (for physical persons, foreigners and others) long. 
 * Each type of number has its own check digit algorithm.

At the beginning of January 2022, the Bulgarian tax authorities changed the VAT identification number (VAT ID) of a large number of natural persons. The Bulgarian VAT ID consisted of 12 digits (BG + 10 digits) for these individuals and is now replaced by an 11 digit VAT ID (BG + 9 digits). The VAT IDs to be replaced will have an end date of 03-01-2022. The new VAT IDs have a start date of 04-01-2022.
--->
#### Abkürzungen
- DDS = ДДС : Данък върху добавената стойност 
- EGN = ЕГН : Единният Граждански Номер (ЕГН) (einheitliche Zivilnummer)
- PIK = ПИК : персонален идентификационен код (persönlicher Identifikationscode)
- EIK = ЕИК : Единният идентификационен код (eindeutiger Identifikationscode) 

#### Freigabe 
- Konstruktionsregeln : NEIN , eine Beschreibung auf Bulgarisch in [National Statistical Institute (nsi.bg)](https://www.nsi.bg/sites/default/files/konkursi/RGP_OPAK_2014_Annex_6.pdf)
- Name und Adresse : JA

#### Beispiele

Mitgliedstaat | BG
-- | --
MwSt-Nummer | 108511243
Name | ПАНОРАМА-2000 - ООД
Adresse | ул. ГЕОРГИЦА КАРАСТОЯНОВА №1 обл.КЪРДЖАЛИ, гр.АРДИНО 6750

- BG `831919536` : gültig [Unicredit Bulbank](https://www.unicreditbulbank.bg/bg/za-nas/za-unicredit/)
- BG `206425654` : gültig https://nutrinitylabs.com/contacts
- BG `131324923` : gültig МАКСИМА БЪЛГАРИЯ - ЕООД, Adresse БОТЕВГРАДСКО ШОСЕ №247 ет.2 обл.СОФИЯ, гр.СОФИЯ 1517
- BG `121759222` : gültig ОМВ БЪЛГАРИЯ - ООД, Adresse Гжк Малинова долинаДонка Ушлинова №2 бл.сграда 4 ет.+1 ап.помещение 411 обл.СОФИЯ, гр.СОФИЯ 1766
- BG `207402758` : gültig Тегел Груп - ЕООД, Adresse Георги Кондолов №38 обл.БУРГАС, с.ЛОЗЕНЕЦ 8277
- BG `205153347` : gültig ВАЛЕРИЯ-64 - ООД, Adresse Първи май №74 обл.КЪРДЖАЛИ, гр.КЪРДЖАЛИ 6600
- BG `204407312` : gültig ИВКОН СТРОЙ - ООД, Adresse ул. Богдан №20 вх.А ет.4 ап.12 обл.СОФИЯ, гр.СОФИЯ 1000
- BG `201334001` : gültig КАРТ 8 - ЕООД, Adresse ул. "Балкан" №23 обл.СТАРА ЗАГОРА, с.ЕЛХОВО 6174
- BG `131129282` : gültig КАУФЛАНД БЪЛГАРИЯ ЕООД ЕНД КО - КД (Kaufland)
- BG `203519454` : gültig 43-ти километър - ЕООД
- BG `207350980` : gültig АИД-8485 - ЕООД, Adresse жк МЕСТНОСТ ЗАХАРИДЕВО №608 Б ет.1 ап.2 обл.ПЛОВДИВ, с.МАРКОВО 4108
- BG `207546057` : gültig Глобал Ексчейндж Къренси Ексчейндж България - ЕООД, Adresse Проф. Фритьоф Нансен №37А ет.5 обл.СОФИЯ, гр.СОФИЯ 1142
- BG `831650349` : gültig (Nestlé) НЕСТЛЕ БЪЛГАРИЯ - АД
- BG `207839658` : gültig ЕКОНТ ЕКСПРЕС - АД
- BG `175074752` : gültig ПРОФИ КРЕДИТ БЪЛГАРИЯ - ЕООД. Aus [old.formvalidation.io](https://old.formvalidation.io/validators/vat/)
- BG `7523169263` `8032056031` `7542011030` `7111042925`: valide, aber ungültig (gleiche Quelle)
- BG `8302230013` : gültig К. МЕШЕВА

#### Länge und Formate
- neun oder zehn, nur Ziffern

##### Firmensteuernummer
- $${\color{grey}12345678 \color{blue}p}$$ 

Firmensteuernummer sind neunstellig.
Die erste Ziffer ist ein Bereich (диапазон), die Letzte `a9` die Prüfziffer.

[[image/RGP_OPAK_2014_Annex_6-0.png]]

In der nsi.bg Doku steht auch ein 13-stelliges Format mit Filialnummern. 

[[image/RGP_OPAK_2014_Annex_6-1.png]]

Dort kommt noch eine weitere Prüfziffer hinzu `a13`, die sich aus `a9` und der dreistelligen Filialnummer berechnet:

   `2*а9 + 7*а10 + 3*а11 +5*а12` ,
   Rest wie die `a9`-Berechnung

##### Steuernummer für Personen
- $${\color{orange}901231 \color{grey}01 \color{orange}2 \color{blue}p}$$
- zehnstellig, siehe [unified civil number](https://en.wikipedia.org/wiki/Unique_citizenship_number)
- beinhaltet Geburtstag und Geschlecht (ja nachdem ob nuente Stelle gerade oder ungerade ist)

#### Prüfzeichensystem
Die verwendeten [[MOD 11|MOD 11#Varianten]]- und MOD 10 Verfahren sind **keine** [ISO 7064 Sicherheitsverfahren](https://de.wikipedia.org/wiki/ISO/IEC_7064).

#### Quellen
- [BMF_UID_Konstruktionsregeln.pdf bmf.gv.at](https://www.bmf.gv.at/dam/jcr:9f9f8d5f-5496-4886-aa4f-81a4e39ba83e/BMF_UID_Konstruktionsregeln.pdf) : Einer Veröffentlichung der Konstruktionsregeln der Umsatzsteuer Identifikationsnummern wurde nicht zugestimmt. 
- [en.wikipedia](https://en.wikipedia.org/wiki/Unique_citizenship_number): unified civil number
- [sap.com/crm](https://help.sap.com/docs/SUPPORT_CONTENT/crm/3354675948.html)
- [koblas/stdnum-js](https://github.com/koblas/stdnum-js/blob/main/src/bg/vat.ts)
- [podkrepi-bg](https://github.com/podkrepi-bg/frontend/blob/master/src/components/common/validations/EIKValidator.tsx) Hinweis auf RGP_OPAK_2014_Annex_6.pdf