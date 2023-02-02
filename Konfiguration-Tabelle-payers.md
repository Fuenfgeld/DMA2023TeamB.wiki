### Tabelle _payers_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | id | NVARCHAR(256) | PRIMARY KEY | Primärschlüssel, ID der Versicherung |
| | name | NVARCHAR(256) | DEFAULT NULL | Name des Zahlenden |
| | address | NVARCHAR(256) | DEFAULT NULL | Adresse (Hausnummer Straßenname) |
| | city | NVARCHAR(256) | DEFAULT NULL | Stadt, in der Straßenadresse liegt |
| | state_headquartered | NVARCHAR(2) | DEFAULT NULL | Staatsabkürzung |
| | zip | NVARCHAR(256) | DEFAULT NULL | Postleitzahl |
| | phone | NVARCHAR(256) | DEFAULT NULL | Telefonnummer |
| | amount_covered | NUMERIC(10, 2) | DEFAULT NULL | Finanzieller Betrag, der Organisationen gezahlt wird |
| | amount_uncovered | NUMERIC(10, 2) | DEFAULT NULL | Finanzieller Betrag, der Organisationen seitens der Patient:innen gezahlt wird |
| | revenue | INT | DEFAULT NULL | Ertrag |
| | covered_encounters | INT | DEFAULT NULL | Zahl der bezahlten Kontaktsituationen im Gesundheitswesen |
| | uncovered_encounters | INT | DEFAULT NULL | Zahl der nicht bezahlten Kontaktsituationen im Gesundheitswesen |
| | covered_medications | INT | DEFAULT NULL | Zahl der Medikamente, die vom Zahlenden übernommen werden |
| | uncovered_medications | INT | DEFAULT NULL | Nicht vom Zahlenden übernommene Medikamente, die vom Patienten bezahlt werden müssen |
| | covered_procedures | INT | DEFAULT NULL | Zahl der Prozeduren, die vom Zahlenden übernommen werden |
| | uncovered_procedures | INT | DEFAULT NULL | Zahl der Prozeduren, die nicht vom Zahlenden übernommen werden |
| | covered_immunizations | INT | DEFAULT NULL | Zahl der Impfungen, die vom Zahlenden übernommen werden |
| | uncovered_immunizations | INT | DEFAULT NULL | Zahl der Impfungen, die nicht vom Zahlenden übernommen werden |
| | unique_customers | INT | DEFAULT NULL | Anzahl einzigartiger Kunden, die bei Zahlendem versichert sind |
| | qols_avg | NUMERIC(12, 10) | DEFAULT NULL | Durchschnittlicher Lebensqualitätsscore für alle Patienten, die bei Zahlendem versichert sind Zahl der Impfungen, die vom Zahlenden übernommen werden |
| | member_months | INT | DEFAULT NULL | Gesamtzahl an Monaten, die Patienten bei Zahlendem versichert waren (und monatliche Prämien gezahlt wurden (wenn verfügbar)) |
