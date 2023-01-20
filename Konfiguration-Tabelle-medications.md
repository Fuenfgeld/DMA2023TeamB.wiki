### Tabelle _medications_

|  Spaltenname | Datentyp | Eigenschaften | 
| -- | -- | -- | 
| start | TIMESTAMP | DEFAULT NULL  | 
| stop | TIMESTAMP | DEFAULT NULL | 
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) | 
| payer_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES payers (id) | 
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES encounters (id) | 
| code | NVARCHAR(256) | PRIMARY KEY | 
| description | VARCHAR(256) | DEFAULT NULL | 
| base_cost | NUMERIC(10, 2) | DEFAULT NULL | 
| payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | 
| dispenses | INT | DEFAULT NULL | 
| totalcost | NUMERIC(10, 2) | DEFAULT NULL | 
| reasoncode | NVARCHAR(256) | DEFAULT NULL | 
| reasondescription | NVARCHAR(256) | DEFAULT NULL | 
| dataset_origin | NVARCHAR(256) | PRIMARY KEY | 