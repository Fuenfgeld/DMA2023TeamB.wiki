### Tabelle _procedures_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | date | TIMESTAMP | PRIMARY KEY | Zeitpunkt der Prozedur YYYY-MM-DD T HH-MM-SS |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Siehe Referenztabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Siehe Referenztabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Prozedurencode |
| | description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Prozedurencodes |
| | base_cost | NUMERIC(10, 2) | DEFAULT NULL | Basiskosten für Prozedur |
| | reasoncode | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT Code Grund für erfolgte Prozedur |
| | reasondescription | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Codes für Prozedurengrund |
