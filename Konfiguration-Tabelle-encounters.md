### Tabelle _encounters_

|  Spaltenname | Datentyp | Eigenschaften | Beschreibung |
|  -- | -- | -- | -- |
|  id | NVARCHAR(256) | PRIMARY KEY | Identifizierender Code für Tupel
|  start | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS Z |
|  stop | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS Z |
|  patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Beschreibung siehe verlinkte Tabelle |
| organization_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [organizations (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-organizations) | Beschreibung siehe verlinkte Tabelle |
| provider_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [providers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-providers) | Beschreibung siehe verlinkte Tabelle |
| payer_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) | Beschreibung siehe verlinkte Tabelle |
| encounterclass | NVARCHAR(256) | DEFAULT NULL | 
| code | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Procedure General examination of patient (procedure) Code |
| description | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Procedure General examination of patient (procedure) Term |
| base_encounter_cost | NUMERIC(10, 2) | DEFAULT NULL | 
| total_claim_cost | NUMERIC(10, 2) | DEFAULT NULL | 
| payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | 
| reasoncode | NVARCHAR(256) | DEFAULT NULL | 
| reasondescription | NVARCHAR(256) | DEFAULT NULL | 
