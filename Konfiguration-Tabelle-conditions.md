### Tabelle _conditions_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| start | DATE | DEFAULT NULL | Datumsangabe YYYY-MM-DD Diagnosestellung |
| stop | DATE | DEFAULT NULL | Datumsangabe YYYY-MM-DD Genesung des Patienten |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients)| Beschreibung siehe verlinkte Tabelle |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Beschreibung siehe verlinkte Tabelle |
| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT CV19-ASS-Symptoms Concept ID |
| description | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT CV19-ASS-Symptoms Fully Specified Name |