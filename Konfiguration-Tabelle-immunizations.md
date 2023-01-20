### Tabelle _immunizations_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- | 
| date | TIMESTAMP | DEFAULT NULL | 
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | 
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | 
| code | NVARCHAR(256) | PRIMARY KEY | 
| description | NVARCHAR(256) | DEFAULT NULL | 
| base_cost | NUMERIC(10, 2) | DEFAULT NULL | 