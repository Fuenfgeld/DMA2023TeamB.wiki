### Tabelle _careplans_


|Spaltenname | Datentyp | Eigenschaften |
|-- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY |
| start | DATE | DEFAULT NULL |
| stop | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) |
| code | NVARCHAR(256) | DEFAULT NULL |
| description | NVARCHAR(256) | DEFAULT NULL |
| reasoncode | NVARCHAR(256) | DEFAULT NULL |
| reasondescription | NVARCHAR(256) | DEFAULT NULL |____