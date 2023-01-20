### Tabelle _conditions_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| start | DATE | DEFAULT NULL |
| stop | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |