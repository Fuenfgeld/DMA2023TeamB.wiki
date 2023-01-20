### Tabelle _payer_transitions_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) |
| start_year | INT | PRIMARY KEY |
| end_year | INT | PRIMARY KEY |
| payer_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) |
| ownership | NVARCHAR(256) | DEFAULT NULL |