### Tabelle _supplies_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| date | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |
| quantity | INT | DEFAULT NULL |