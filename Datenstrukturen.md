### Externe Datenstrukturen
|  |  | 
| --- | --- | 
| **Benutzer:** |  |
Vorname {STRING} | Name: Muster |
Nachname {STRING} | Nachname: Mustermann |
Geb. Datum {DATE} |Geburtsdatum: 05.01.1990|
E-Mail {STRING} |Email: [hallo1@test.de](mailto:hallo1@test.de)|
Handynummer {LONG}| Handynummer: 0123456789 |

|  |  | 
| --- | --- | 
| **Suchabfrage:** |  |
Hotelname {STRING} | Hotelname: Ibishotel |
Adresse {STRING} | Adresse: Bespielstraße 123, 56789 Köln |
Zimmerausstattung {STRING} | Schreibtisch, Couch, Esstisch |
Sterne {INT} | Sterne: 4 |
Plätze {INT} | Plätze: 108 |
Sweets {INT} | Sweets: 8 |
Preis {DOUBLE} | Preis: 45 - 400 |
Bewertung {STRING} | Bewertung: War zufrieden |

### Interne Datenstrukturen (Verarbeitet die Daten) (JASON-Format)

|  |  | 
| --- | --- | 
| **Benutzer:** |  |
| { |  |
"vorname": “Max", |  "vorname": "Max", |
"nachname": "Mustermann", |   "nachname": "Mustermann", |
"geburtsdatum": "01.01.1990", |  "geburtsdatum": "01.01.1990",|
"email": "bespiel@egal.de", |  "email": "beispiel@egal.de", |
“handynummer”: “017812345678” | "handynummer": "017812345678" |
| } |  |

|  |  | 
| --- | --- | 
| **Suchabfrage:** |  |
| { |  |
"hotelname": “Ibishotel", |   "hotelname": “Ibishotel", |
"adresse": "Beispielstrasse 1, 56789 Köln", |   "adresse": "Beispielstrasse 1, 56789 Köln", |
"Zimmerausstattung": "Schreibtisch, Couch, Esstisch | Schreibtisch, Couch, Esstisch |
"sterne": "4", |   "sterne": "4", |
"plätze": "108", | Plätze: 108 |
"sweets": "8", |   "sweets": "8",
|
“preis”: “45-400”, | “preis”: “45-400”, |
“bewertung”: “War zufrieden” |   “bewertung”: “War zufrieden”
 |
| } |  |