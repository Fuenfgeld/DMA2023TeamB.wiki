### Tabelle _procedures_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| date | TIMESTAMP | PRIMARY KEY |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters)
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |
| base_cost | NUMERIC(10, 2) | DEFAULT NULL |
| reasoncode | NVARCHAR(256) | DEFAULT NULL |
| reasondescription | NVARCHAR(256) | DEFAULT NULL |
