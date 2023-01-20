### Tabelle _devices_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| start | TIMESTAMP | DEFAULT NULL |
| stop | TIMESTAMP | DEFAULT NULL |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |
| udi | NVARCHAR(256) | DEFAULT NULL |