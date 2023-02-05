### Tabelle _patients_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | id | NVARCHAR(256) | PRIMARY KEY | Primärschlüssel, Patient:innen-ID |
| | birthdate | DATE (YYYY-MM-DD) | DEFAULT NULL | Geburtsdatum |
| | deathdate | DATE (YYYY-MM-DD) | DEFAULT NULL | Sterbedatum |
| | ssn | NVARCHAR(256) | DEFAULT NULL | Social Security Nummer |
| | drivers | NVARCHAR(256) | DEFAULT NULL | Führerscheinnummer |
| | passport | NVARCHAR(10) | DEFAULT NULL | Passnummer |
| | prefix | NVARCHAR(4) | DEFAULT NULL | Herr / Frau |
| | first | NVARCHAR(256) | DEFAULT NULL | Vorname |
| | last | NVARCHAR(256) | DEFAULT NULL | Nachname |
| | suffix | NVARCHAR(10) | DEFAULT NULL | dem Nachnamen hinterstellte Bezeichnung |
| | maiden | NVARCHAR(256) | DEFAULT NULL | Mädchenname |
| | marital | CHAR(1) | DEFAULT NULL | Ehestatus |
| | race | NVARCHAR(256) | DEFAULT NULL | Hautfarbe |
| | ethnicity | NVARCHAR(256) | DEFAULT NULL | Ethnie |
| gender | CHAR(1) | DEFAULT NULL | Geschlecht |
| birthplace | NVARCHAR(256) | DEFAULT NULL | Geburtsort
| address | NVARCHAR(256) | DEFAULT NULL | Adresse (Hausnr, Straßenname) |
| city | NVARCHAR(256) | DEFAULT NULL | Wohnort |
| state | NVARCHAR(256) | DEFAULT NULL | Staat, in dem sich Wohnort befindet |
| county | NVARCHAR(256) | DEFAULT NULL | Land, in dem sich Wohnort befindet |
| zip | NVARCHAR(256) | DEFAULT NULL | Postleitzahl |
| lat | NUMERIC(8, 6) | DEFAULT NULL | Geographische Koordinaten |
| lon | NUMERIC(8, 6) | DEFAULT NULL | Geographische Koordinaten |
| healthcare_expenses | NUMERIC(10, 2) | DEFAULT NULL | Gesundheitskosten |
| healthcare_coverage | NUMERIC(10, 2) | DEFAULT NULL | Deckungssumme für Gesundheitsausgaben |
