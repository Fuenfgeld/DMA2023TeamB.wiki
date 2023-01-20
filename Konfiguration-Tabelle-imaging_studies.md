### Tabelle _imaging_studies_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY |
| date | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters)|
bodysite_code | NVARCHAR(256) | DEFAULT NULL |
bodysite_description | NVARCHAR(256) | DEFAULT NULL |
modality_code | CHAR(2) | DEFAULT NULL |
modality_description | NVARCHAR(256) | DEFAULT NULL |
sop_code | NVARCHAR(256) | DEFAULT NULL |
sop_description | NVARCHAR(256) | DEFAULT NULL |
dataset_origin | NVARCHAR(256) | PRIMARY KEY |