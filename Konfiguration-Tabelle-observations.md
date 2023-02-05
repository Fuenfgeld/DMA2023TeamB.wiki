### Tabelle _observations_

| Schlüssel |  Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| | date | DATETIME (YYYY-MM-DD HH-MM-SS)| DEFAULT NULL | Zeitpunkt der Beobachtung |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Siehe Referenztabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Siehe Referenztabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Code |
| | description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Beobachtung nach SNOMED-CT Code |
| | value | NVARCHAR(256) |  DEFAULT NULL | Messzahl |
| | units | NVARCHAR(256) | DEFAULT NULL | Einheit der Messzahl |
| | type | NVARCHAR(256) | DEFAULT NULL | Art der Messzahl (numerisch vs. text)|
