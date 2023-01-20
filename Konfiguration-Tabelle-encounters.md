### Tabelle _encounters_

|  Spaltenname | Datentyp | Eigenschaften | 
|  -- | -- | -- | 
|  id | NVARCHAR(256) | PRIMARY KEY | 
|  start | TIMESTAMP | DEFAULT NULL | 
|  stop | TIMESTAMP | DEFAULT NULL | 
|  patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES patients (id) | 
| organization_id | NVARCHAR(256) | FOREIGN KEY REFERENCES organizations (id) | 
| provider_id | NVARCHAR(256) | FOREIGN KEY REFERENCES providers (id) | 
| payer_id | NVARCHAR(256) | FOREIGN KEY REFERENCES payers (id) | 
| encounterclass | NVARCHAR(256) | DEFAULT NULL | 
| code | NVARCHAR(256) | DEFAULT NULL | 
| description | NVARCHAR(256) | DEFAULT NULL | 
| base_encounter_cost | NUMERIC(10, 2) | DEFAULT NULL | 
| total_claim_cost | NUMERIC(10, 2) | DEFAULT NULL | 
| payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | 
| reasoncode | NVARCHAR(256) | DEFAULT NULL | 
| reasondescription | NVARCHAR(256) | DEFAULT NULL | 
