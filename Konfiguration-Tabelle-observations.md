### Tabelle _observations_

|  Spaltenname | Datentyp | Eigenschaften | 
| -- | -- | -- | 
| date | TIMESTAMP | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |
| value | NVARCHAR(256) |  DEFAULT NULL |
| units | NVARCHAR(256) | DEFAULT NULL |
| type | NVARCHAR(256) | DEFAULT NULL |
