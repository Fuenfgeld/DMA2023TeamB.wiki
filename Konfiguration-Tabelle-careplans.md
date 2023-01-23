### Tabelle _careplans_


|Spaltenname | Datentyp | Eigenschaften | Beschreibung |
|-- | -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY | Individueller Identifier für Tupel |
| start | DATE | DEFAULT NULL | Datumsangabe YYYY-MM-DD |
| stop | DATE | DEFAULT NULL | Datumsangabe YYYY-MM-DD |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Beschreibung siehe verlinkte Tabelle |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Beschreibung siehe verlinkte Tabelle |
| code | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT Care plan (record artifact) |
| description | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT en-US Preferred Term Careplan |
| reasoncode | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT CV19-ASS-Diagnosis |
| reasondescription | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT en-US Preferred Term Diagnosis |
