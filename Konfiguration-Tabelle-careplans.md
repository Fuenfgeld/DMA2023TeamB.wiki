### Tabelle _careplans_


| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- |-- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | id | NVARCHAR(256) | PRIMARY KEY | Individueller Identifier für Tupel. |
| | start | DATE (YYYY-MM-DD) | DEFAULT NULL | Datum, an dem Betreuungsplan initiiert wurde.  |
| | stop | DATE (YYYY-MM-DD) | DEFAULT NULL | Datum, an dem Betreuungsplan endete (wenn zutreffend). |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Fremdschlüssel zu Patient |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Fremdschlüssel zu "Encounter", als Betruungsplan initiiert wurde. |
| | code | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT Care plan (record artifact) Code. |
| | description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Betreuungsplan Codes. |
| | reasoncode | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT CV19-ASS-Diagnose-Code, den Betreuungsplan adressiert. |
| | reasondescription | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Diagnosecodes. |
