### Tabelle _imaging_studies_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | id | NVARCHAR(256) | PRIMARY KEY | Primärschlüssel, ID der Studie |
|| date | DATETIME (YYYY-MM-DD HH-MM-SS) | DEFAULT NULL | Zeitpunkt der Untersuchung |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Beschreibung siehe verlinkte Tabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters)| Beschreibung siehe verlinkte Tabelle |
|| bodysite_code | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT term bodysite |
|| bodysite_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung für SNOMED-CT term bodysite |
|| modality_code | CHAR(2) | DEFAULT NULL | Abkürzung für Untersuchungsmodalität |
|| modality_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Untersuchungsmodalität |
|| sop_code | NVARCHAR(256) | DEFAULT NULL | DICOM SOP Code |
|| sop_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des DICOM SOP Codes |