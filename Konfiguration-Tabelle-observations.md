### Tabelle _observations_

|  Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| date | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Siehe Referenztabelle |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Siehe Referenztabelle |
| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Code |
| description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Beobachtung nach SNOMED-CT Code |
| value | NVARCHAR(256) |  DEFAULT NULL | Messzahl |
| units | NVARCHAR(256) | DEFAULT NULL | Einheit der Messzahl |
| type | NVARCHAR(256) | DEFAULT NULL | Art der Messzahl (numerisch vs. text)|
