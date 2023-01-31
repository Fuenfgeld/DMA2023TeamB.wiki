### Tabelle _medications_

|  Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| start | TIMESTAMP | DEFAULT NULL | Datumsangabe - Beginn der Medikation YYYY-MM-DD T HH-MM-SS | 
| stop | TIMESTAMP | DEFAULT NULL | Datumsangabe - Ende der Medikation YYYY-MM-DD T HH-MM-SS | 
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Siehe Referenztabelle |
| payer_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) | Siehe Referenztabelle |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Siehe Referenztabelle |
| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Code Medikation |
| description | VARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Codes |
| base_cost | NUMERIC(10, 2) | DEFAULT NULL | Kosten pro Dosis eines Medikaments |
| payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | Anteil der Kostenübernahme des Versicherers |
| dispenses | INT | DEFAULT NULL | Anzahl der Einheiten des Medikaments |
| totalcost | NUMERIC(10, 2) | DEFAULT NULL | Gesamtkosten |
| reasoncode | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT Code |
| reasondescription | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Codes |