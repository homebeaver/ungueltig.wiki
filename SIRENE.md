<!--- ## SIRENE --->
## SIREN und SIRET
**SIRENE** ist ein offenes Unternehmens- und Niederlassungsverzeichnis in Frankreich, das von [INSEE](https://de.wikipedia.org/wiki/Institut_national_de_la_statistique_et_des_%C3%A9tudes_%C3%A9conomiques) unterhalten wird. In diesem Verzeichnis werden für Unternehmen die SIREN und SIRET Codes gespeichert. Man kann mit diesen Codes Informationen zum Unternehmen abrufen: [avis-situation-sirene](https://avis-situation-sirene.insee.fr/)

In Frankreich müssen sämtliche Gewerbetreibenden im [Handels- und Gesellschaftsregister (RCS)](https://de.wikipedia.org/wiki/Registre_du_commerce_et_des_soci%C3%A9t%C3%A9s) eingetragen werden. Zum Suchen im der RCS-Datenbank [MonIdenum](https://monidenum.fr/) muss man sich registrieren. Der RCS-Eintrag entspricht dem SIREN Eintrag.

Im SIRENE-Verzeichnis findet man auch Unternehmen aus den Überseegebieten, nicht jedoch aus Monaco, das ein eigenes Register unterhält.

### SIREN
Der [SIREN-Code](https://de.wikipedia.org/wiki/Syst%C3%A8me_d%E2%80%99identification_du_r%C3%A9pertoire_des_entreprises) entspricht der deutschen [Handelsregister](https://de.wikipedia.org/wiki/Handelsregister)nummer. Es ist eine neunstellige Steuernummer, die jeder rechtlichen Einheit zugewiesen wird. Die ersten acht Ziffern haben keine Bedeutung, außer für öffentliche Organisationen (Kommunen etc.), deren Sirenennummer mit `1` oder `2` beginnen muss. Mit Präfix `0` gibt es keine Einträge im SIREN Verzeichnis. Die neunte Ziffer ist eine [[LUHN]]-Prüfziffer. <!-- In dem neunstelligen Code ist die Haupttätigkeit des Unternehmens (NAF/APE) kodiert. --> Quelle [insee.fr](https://www.insee.fr/fr/information/2016815)

Suche nach Branchen: [infogreffe.fr](https://www.infogreffe.fr/recherche-entreprise-dirigeant/recherche-avancee)

Der SIREN-Code wird komplett, inklusive der Prüfziffer in die [[französische VATIN|VATIN_FR]] integriert, wobei dann eine weitere, zweistellige Prüfziffer vorangestellt wird.

#### Beispiele
- siehe [[VATIN|VATIN_FR]] 
- aus Reunion `910167758`, `893560474` Quelle: https://www.catamaran-maloya.fr/mentions-legales/

### SIRET
Im Niederlassungsverzeichnis wird der  
SIREN-Code um vier Stellen plus Prüfziffer erweitert. Ein SIRET-Code hat also zwei Prüfziffern $${\color{grey}12345678 \color{blue}p \color{black}0001 \color{blue}p}$$.

#### Beispiele
- $${\color{grey}82425921 \color{blue}2 \color{black}0002 \color{blue}8}$$ : [solygom.re](https://www.solygom.re/mentions-legales/) aus Reunion 
- $${\color{grey}82882805 \color{blue}3 \color{black}0002 \color{blue}9}$$ : [occamat.re](https://www.occamat.re/pages/mentions-legales/id-menu-114)

### TODO

- alt: https://api.insee.fr/catalogue/site/themes/wso2/subthemes/insee/pages/sign-up.jag
- https://api.insee.fr/catalogue/site/themes/wso2/subthemes/insee/pages/item-info.jag?name=Sirene&version=V3.11&provider=insee

URL d’accès au service avec recherche de la totalité des périodes historiques :
https://api.insee.fr/entreprises/sirene/V3/siren/{siren}
https://api.insee.fr/entreprises/sirene/V3/siren/123456782

URL d’accès au service avec le paramètre date qui renvoie uniquement la période comprenant cette date :
https://api.insee.fr/entreprises/sirene/V3/siren/{siren}?date={date}


