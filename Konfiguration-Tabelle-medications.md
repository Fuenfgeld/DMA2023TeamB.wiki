### Tabelle _medications_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| | start | TIMESTAMP | DEFAULT NULL | Datumsangabe - Beginn der Medikation YYYY-MM-DD T HH-MM-SS | 
| | stop | TIMESTAMP | DEFAULT NULL | Datumsangabe - Ende der Medikation YYYY-MM-DD T HH-MM-SS | 
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Siehe Referenztabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | payer_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) | Siehe Referenztabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Siehe Referenztabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Code Medikation |
| | description | VARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Codes |
| | base_cost | NUMERIC(10, 2) | DEFAULT NULL | Kosten pro Dosis eines Medikaments |
| | payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | Anteil der Kostenübernahme des Versicherers |
| | dispenses | INT | DEFAULT NULL | Anzahl der Einheiten des Medikaments |
| | totalcost | NUMERIC(10, 2) | DEFAULT NULL | Gesamtkosten |
| | reasoncode | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT Code |
| | reasondescription | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Codes |