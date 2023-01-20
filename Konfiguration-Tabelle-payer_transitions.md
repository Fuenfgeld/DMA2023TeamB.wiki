### Tabelle _payer_transitions_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) |
| start_year | INT | PRIMARY KEY |
| end_year | INT | PRIMARY KEY |
| payer_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES payers (id) |
| ownership | NVARCHAR(256) | DEFAULT NULL |