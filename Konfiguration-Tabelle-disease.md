### Tabelle _disease_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| start | DATE | DEFAULT NULL | Datumsangabe YYYY-MM-DD - Beginn der Erkrankung |
| stop | DATE | DEFAULT NULL | Datumsangabe YYYY-MM-DD - Ende der Erkrankung |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Beschreibung siehe verlinkte Tabelle |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Beschreibung siehe verlinkte Tabelle |
| code | NVARCHAR(256) | PRIMARY KEY | SNOMED CT Concept Clinical finding Code |
| description | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Clinical finding Beschreibung |