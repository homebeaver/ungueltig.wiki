<!--- ### Leitweg ID --->

### Leitweg-ID
Rechnungen an öffentliche Einrichtungen (Behörden, Kommunen, Schulen, Bahn, ...) müssen elektronisch übermittelt werden und eine **Leitweg-ID** des Auftragsgebers beinhalten.

Die Koordinierungsstelle für IT-Standards (KoSIT) veröffentlicht die [Leitweg-ID-Formatspezifikation und den Prüfalgorithmus](https://www.xoev.de/sixcms/media.php/13/Leitweg-ID-Formatspezifikation-v2-0-2.pdf).

#### Aufbau der Leitweg-ID
Die Leitweg-ID besteht aus der Grobadressierung (numerisch), der optionalen Feinadressierung (alphanumerisch) und zwei  Prüfziffern. Die drei Bestandteile werden durch einen Bindestrich getrennt.

Beispiele: 
<br><code>04011000-900X999-08</code> Test-Leitweg-ID für [e-rechnung](https://www.e-rechnung.bremen.de/testen-11767),
<br><code>992-90009-96</code> für die Deutsche Bahn AG,
<br><code>09564000-NUE0001-49</code> für Flughafen Nürnberg GmbH

Die ersten zwei Ziffern der Grobadressierung bezeichnen das Bundesland, hier mit ISO 3166-2 (country subdivision code):
* 01 DE-SH Schleswig-Holstein 
* 02 DE-HH Hamburg 
* 03 DE-NI Niedersachsen 
* 04 DE-HB Bremen 
* 05 DE-NW Nordrhein-Westfalen 
* 06 DE-HE Hessen 
* 07 DE-RP Rheinland-Pfalz 
* 08 DE-BW Baden-Württemberg 
* 09 DE-BY Bayern 
* 10 DE-SL Saarland 
* 11 DE-BE Berlin 
* 12 DE-BB Brandenburg 
* 13 DE-MV Mecklenburg-Vorpommern 
* 14 DE-SN Sachsen 
* 15 DE-ST Sachsen-Anhalt 
* 16 DE-TH Thüringen 
* 99 DE Bund

#### Validierung
1. Der Aufbau wird überprüft
2. Die Bindestriche werden entfernt 
3. Die Prüfziffern werden überprüft 