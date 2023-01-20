### Tabelle _observations_

|  Spaltenname | Datentyp | Eigenschaften | 
| -- | -- | -- | 
| date | TIMESTAMP | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |
| value | NVARCHAR(256) |  DEFAULT NULL |
| units | NVARCHAR(256) | DEFAULT NULL |
| type | NVARCHAR(256) | DEFAULT NULL |
