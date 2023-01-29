### Tabelle _payer_transitions_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Siehe Referenztabelle |
| start_year | INT | PRIMARY KEY | Beginn YYYY |
| end_year | INT | PRIMARY KEY | Ende YYYY |
| payer_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) | Siehe Referenztabelle |
| ownership | NVARCHAR(256) | DEFAULT NULL | Zugehörigkeit (Pat. selbst, Vormund, Gatte/Gattin) |