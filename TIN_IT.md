<!--- ### TIN_IT --->

### ITALIEN Codice fiscale
Die einzige zulässige TIN ist die von der Finanzbehörde (Agenzia delle Entrate) zugewiesene. Keine andere Einrichtung ist zur Erstellung von Softwareprogrammen zur Berechnung von TINs oder zur Ausstellung von TIN-Karten berechtigt.  

#### Abkürzungen

#### Aufbau
Eine TIN ist gültig, wenn sie im von der Agenzia delle Entrate verwalteten italienischen Steuerregister eingetragen ist.

- `SSSNNN99M99Z999P` : 16 Zeichen (6 Buchstaben + 2 Ziffern + 1 Buchstabe + 2 Ziffern + 1 Buchstabe + 3 Ziffern + 1 Buchstabe)  
- `SSSNNN` : Name und Vorname <br>
SSS are the first three consonants in the family name (the first vowel and then an X are used if there are not enough consonants); <br> 
NNN is the first name, of which the first, third and fourth consonants are used—exceptions are handled as in family names; 
- `99M99` : Geburtsdatum und Geschlecht <br>
YY are the last digits of the birth year; <br>
M is the letter for the month of birth—letters are used in alphabetical order, but only the letters A to E, H, L, M, P, R to T are used (thus, January is A and October is R); <br>
DD is the day of the month of birth—in order to differentiate between genders, 40 is added to the day of birth for women (thus a woman born on 3 May has ...E43...); 
- `Z999` : Geburtsort <br>
Z999 is an area code specific to the municipality where the person was born—country-wide codes are used for foreign countries; 
- `P` is a parity character as calculated by adding together characters in the even and odd positions, and dividing them by 26.

#### Beispiele
Die von Italien vergebenen Codice fiscale sind nicht auf amtlichen Identitätsnachweisen angeführt. Sie ist jedoch auf der Krankenversicherungskarte und auf der TIN-Karte angegeben: 

- `MRTMTT91D08F205J` : aus wikipedia
- `MRYWLM80A01H501H` : valide
- `MRWYLM80A01H501H` : valide, zwei Zeichen vertauscht 
- `MRN LCU 00A01 H501 J` : aus https://it.wikipedia.org/wiki/Omocodia

#### Prüfzeichensystem
Es wird eine proprietäres [[MOD-26IT]] Verfahren verwendet.

Italien stellt eine öffentliche Website zur Verifizierung von TINs bereit, unter der sowohl die tatsächliche Existenz einer TIN als auch die Übereinstimmung einer TIN mit den vorliegenden Identitätsdaten werden kann. Zudem kann ein spezielles Softwareprogramm Überprüfung italienischer TINs von der Website der italienischen Finanzbehörde (Agenzia delle Entrate) heruntergeladen werden (zu diesem Zweck auf der linken Seite „Programma“ auswählen). 

#### Quellen
- [Wikipedia (en)](https://en.wikipedia.org/wiki/National_identification_number#Italy) 
- [Wikipedia (it)](https://it.wikipedia.org/wiki/Codice_fiscale)
- https://github.com/DavidePastore/codice-fiscale/blob/master/src/Validator.php
- [taxation-customs.ec.europa.eu](https://taxation-customs.ec.europa.eu/online-services/online-services-and-databases-taxation/tin-taxpayer-identification-number_de) : [[EU-TINsheet_IT.pdf|pdf/TIN_-_country_sheet_IT_de.pdf]]
- [Online-Prüfmodul für TINs](https://ec.europa.eu/taxation_customs/tin/#/check-tin)


Example: MRTMTT91D08F205J

Che cos’è il Codice fiscale e sistema di calcolo
Il codice fiscale è un codice alfanumerico di 16 caratteri e serve ad identificare tutti i cittadini italiani e tutti i cittadini esteri nati e domiciliati in Italia. E' stato introdotto dal decreto del Presidente della Repubblica n.605 del 29 settembre 1973 per rendere più efficiente l'amministrazione finanziaria e viene rilasciato sempre dall’Agenzia delle Entrate a:

cittadini italiani;
cittadini esteri residenti in italia;
associazioni senza partita iva;
contribuenti, anche residenti all’estero.
Per effettuare il calcolo del codice fiscale si seguono le regole del dm del 12/03/1974, in base al quale per generare il codice si deve procedere così:

Le prime tre lettere del Codice fiscale sono prese dalle consonanti del cognome o dei cognomi se sono più di uno, in caso di consonanti insufficienti vengono prese anche le vocali, che però vengono sempre dopo le consonanti;
Le seconde tre lettere sono prese dalle consonanti del nome o dei nomi se sono più di uno, se il nome non ha abbastanza consonanti vengono prese anche le vocali, nel caso di due nomi separati da virgola verrà considerato solo il primo nome;
I due numeri coincidono con l’anno di nascita;
Una lettera indica il mese di nascita (a=gennaio, b=febbraio, c=marzo, ecc.);
Altri due numeri indicano il giorno di nascita, per le donne bisogna aggiungere 40, quindi se il giorno di nascita è l’8, le due cifre saranno 48;
Una lettera e tre numeri indicano il Comune di nascita, per chi è nato all’estero la sigla inizia per Z ed è seguita dal numero che identifica lo Stato di nascita;
Un carattere alfabetico di controllo generato attraverso uno speciale algoritmo e che chiude ogni codice fiscale valido.