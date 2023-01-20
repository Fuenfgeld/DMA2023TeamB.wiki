### Tabelle _medications_

|  Spaltenname | Datentyp | Eigenschaften | 
| -- | -- | -- | 
| start | TIMESTAMP | DEFAULT NULL  | 
| stop | TIMESTAMP | DEFAULT NULL | 
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | 
| payer_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) | 
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | 
| code | NVARCHAR(256) | PRIMARY KEY | 
| description | VARCHAR(256) | DEFAULT NULL | 
| base_cost | NUMERIC(10, 2) | DEFAULT NULL | 
| payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | 
| dispenses | INT | DEFAULT NULL | 
| totalcost | NUMERIC(10, 2) | DEFAULT NULL | 
| reasoncode | NVARCHAR(256) | DEFAULT NULL | 
| reasondescription | NVARCHAR(256) | DEFAULT NULL | 
| dataset_origin | NVARCHAR(256) | PRIMARY KEY | 