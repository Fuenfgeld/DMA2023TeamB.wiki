# Einleitung

Das ANTICOVIS Projekt basiert auf synthetischden Patientendatensätzen, die durch den "[Synthea Patient Generator](https://github.com/synthetichealth/synthea)" generiert worden sind. 
Die Quell-Datensätze liegen im CSV Format vor und umfassen die Erkrankungen Allergie, Asthma, Mammakarzinom, Kolonkarzinom, COVID-19, Dermatitis, Lungenkarzinom und Metabolisches Syndrom. 

Für die Beantwortung der Hypothesen des ANTICOVIS Projekts wurde der [COVID-19](Kommmentar Anastasia: muss noch verlinkt werden) Datensatz analysiert. 

# Struktur des COVID-19 csv Quelldatensatzes

| CSV-Datei  | Beschreibung |
| ------------- | ------------- |
| careplans.csv  | Patientenbezogene Daten über Behandlungspläne für Infektionskrankheiten  |
| conditions.csv  | Patientenbezogene Daten über Symptome und Diagnosen |
| devices.csv | Patientenbezogene Daten über angewendete Medizinprodukte |
| disease.csv | Kommentar Anastasia: Dieses File ist bei mir leer, bei euch auch? |
| encounters.csv | Patientenbezogene Falldaten |
| imaging_studies.csv | Kommentar Anastasia: Dieses File ist bei mir leer, bei euch auch? |
| immunizations.csv | Patientenbezogene Daten über erhaltene Impfungen |
| medications.csv | Patientenbezogene Daten zur Medikation |
| observations.csv | Patientenbezogene Daten zu den klinischen Befunden, Vitalzeichen und Laborparameter |
| organizations.csv | Daten zu den Kliniken und Ambulanzen inklusive Standortdaten |
| patients.csv | Personenbezogene Patientendaten |
| payer_transitions.csv | Patientenbezogene Daten zum Versicherungsschutz |
| payers.csv | Daten der Kostenträgerorganisation |
| procedures.csv | Patientenbezogene Daten zu Prozeduren und Operationen |
| providers.csv | Daten zu Leistunsergbringern (Ärztedaten) |
| supplies.csv |Kommentar Anastasia: Dieses File ist bei mir leer, bei euch auch? |

Die in der oberen Tabelle beschriebenen CSV Dateien existieren für jede Erkrankung, manche CSV Dateien enthalten jedoch keine Daten. Für den analysierten COVID-19 Datensatz sind in den folgenden CSV Dateien keinerlei Daten hinterlegt: 

* disease.csv
* imaging_studies.csv

# Implementierung einer Datenbank

Für die Implementierung der Datenbank wurde ein Google Colab Notebook, eine Cloud-gehostete Version von Jupyter Notizbuch, verwendet. 
Hierbei erfolgte der Import der csv Dateien des COVID-19 Datensatzes in eine SQLite-Datenbank über ein Python Script. 

## Quellcode

Der Code zur Implementierung der Datenbank wird unter (hier Link einfügen) dokumentiert. 

## Datenmodell

### Tabelle _careplans_


|Spaltenname | Datentyp | Eigenschaften |
|-- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY |
| start | DATE | DEFAULT NULL |
| stop | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | DEFAULT NULL |
| description | NVARCHAR(256) | DEFAULT NULL |
| reasoncode | NVARCHAR(256) | DEFAULT NULL |
| reasondescription | NVARCHAR(256) | DEFAULT NULL |

### Tabelle _conditions_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| start | DATE | DEFAULT NULL |
| stop | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |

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

### Tabelle _disease_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| start | DATE | DEFAULT NULL |
| stop | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |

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

### Tabelle _imaging_studies_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY |
| date | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES encounters (id) |
| bodysite_code | NVARCHAR(256) | DEFAULT NULL |
| bodysite_description | NVARCHAR(256) | DEFAULT NULL |
| modality_code | CHAR(2) | DEFAULT NULL |
| modality_description | NVARCHAR(256) | DEFAULT NULL |
| sop_code | NVARCHAR(256) | DEFAULT NULL |
| sop_description | NVARCHAR(256) | DEFAULT NULL |

### Tabelle _immunizations_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- | 
| date | TIMESTAMP | DEFAULT NULL | 
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) | 
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES encounters (id) | 
| code | NVARCHAR(256) | PRIMARY KEY | 
| description | NVARCHAR(256) | DEFAULT NULL | 
| base_cost | NUMERIC(10, 2) | DEFAULT NULL | 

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

### Tabelle _observations_

|  Spaltenname | Datentyp | Eigenschaften | 
| -- | -- | -- | 
| date | TIMESTAMP | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |
| value | NVARCHAR(256) |  DEFAULT NULL |
| units | NVARCHAR(256) | DEFAULT NULL |
| type | NVARCHAR(256) | DEFAULT NULL |

### Tabelle _organizations_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| id | NVARCHAR (256) | PRIMARY KEY |
| name | NVARCHAR (256) | DEFAULT NULL |
| address | NVARCHAR (256) | DEFAULT NULL |
| city | NVARCHAR (256) | DEFAULT NULL |
| state | NVARCHAR (256) | DEFAULT NULL |
| zip | NVARCHAR (256) | DEFAULT NULL |
| lat | NUMERIC (8, 6) | DEFAULT NULL |
| lon | NUMERIC (8, 6) | DEFAULT NULL |
| phone | NVARCHAR (256) | DEFAULT NULL |
| revenue | NUMERIC (10, 2) | DEFAULT NULL |
| utilization | INT | DEFAULT NULL |

### Tabelle _patients_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY |
| birthdate | DATE | DEFAULT NULL |
| deathdate | DATE | DEFAULT NULL |
| ssn | NVARCHAR(256) | DEFAULT NULL |
| drivers | NVARCHAR(256) | DEFAULT NULL |
| passport | NVARCHAR(10) | DEFAULT NULL |
| prefix | NVARCHAR(4) | DEFAULT NULL |
| first | NVARCHAR(256) | DEFAULT NULL |
| last | NVARCHAR(256) | DEFAULT NULL |
| suffix | NVARCHAR(10) | DEFAULT NULL |
| maiden | NVARCHAR(256) | DEFAULT NULL |
| marital | CHAR(1) | DEFAULT NULL |
| race | NVARCHAR(256) | DEFAULT NULL |
| ethnicity | NVARCHAR(256) | DEFAULT NULL |
| gender | CHAR(1) | DEFAULT NULL |
| birthplace | NVARCHAR(256) | DEFAULT NULL |
| address | NVARCHAR(256) | DEFAULT NULL |
| city | NVARCHAR(256) | DEFAULT NULL |
| state | NVARCHAR(256) | DEFAULT NULL |
| county | NVARCHAR(256) | DEFAULT NULL |
| zip | NVARCHAR(256) | DEFAULT NULL |
| lat | NUMERIC(8, 6) | DEFAULT NULL |
| lon | NUMERIC(8, 6) | DEFAULT NULL |
| healthcare_expenses | NUMERIC(10, 2) | DEFAULT NULL |
| healthcare_coverage | NUMERIC(10, 2) | DEFAULT NULL |

### Tabelle _payer_transitions_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) |
| start_year | INT | PRIMARY KEY |
| end_year | INT | PRIMARY KEY |
| payer_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES payers (id) |
| ownership | NVARCHAR(256) | DEFAULT NULL |

### Tabelle _payers_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY |
| name | NVARCHAR(256) | DEFAULT NULL |
| address | NVARCHAR(256) | DEFAULT NULL |
| city | NVARCHAR(256) | DEFAULT NULL |
| state_headquartered | NVARCHAR(2) | DEFAULT NULL |
| zip | NVARCHAR(256) | DEFAULT NULL |
| phone | NVARCHAR(256) | DEFAULT NULL |
| amount_covered | NUMERIC(10, 2) | DEFAULT NULL |
| amount_uncovered | NUMERIC(10, 2) | DEFAULT NULL |
| revenue | INT | DEFAULT NULL |
| covered_encounters | INT | DEFAULT NULL |
| uncovered_encounters | INT | DEFAULT NULL |
| covered_medications | INT | DEFAULT NULL |
| uncovered_medications | INT | DEFAULT NULL |
| covered_procedures | INT | DEFAULT NULL |
| uncovered_procedures | INT | DEFAULT NULL |
| covered_immunizations | INT | DEFAULT NULL |
| uncovered_immunizations | INT | DEFAULT NULL |
| unique_customers | INT | DEFAULT NULL |
| qols_avg | NUMERIC(12, 10) | DEFAULT NULL |
| member_months | INT | DEFAULT NULL |


### Tabelle _procedures_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| date | TIMESTAMP | PRIMARY KEY |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES encounters (id)
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |
| base_cost | NUMERIC(10, 2) | DEFAULT NULL |
| reasoncode | NVARCHAR(256) | DEFAULT NULL |
| reasondescription | NVARCHAR(256) | DEFAULT NULL |

### Tabelle _providers_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY |
| organization_id | NVARCHAR(256) | FOREIGN KEY REFERENCES organizations (id) |
| name | NVARCHAR(256) | DEFAULT NULL |
| gender | CHAR(1) | DEFAULT NULL |
| speciality | NVARCHAR(256) | DEFAULT NULL |
| address | NVARCHAR(256) | DEFAULT NULL |
| city | NVARCHAR(256) | DEFAULT NULL |
| state | NVARCHAR(256) | DEFAULT NULL |
| zip | NVARCHAR(256) | DEFAULT NULL |
| lat | NUMERIC(8, 6) | DEFAULT NULL |
| lon | NUMERIC(8, 6) | DEFAULT NULL |
| utilization | INT | DEFAULT NULL |

### Tabelle _supplies_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| date | DATE | DEFAULT NULL |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES patients (id) |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES encounters (id) |
| code | NVARCHAR(256) | PRIMARY KEY |
| description | NVARCHAR(256) | DEFAULT NULL |
| quantity | INT | DEFAULT NULL |


## ER-Modell der Quelldaten: 

![Datenmanagement und Archivierung - Dokumentation der Quelldaten.jpg](https://github.com/Fuenfgeld/DMA2023TeamB/blob/7102163c71ecea3dbe8897ad4ab9bca51b7c1d0a/Datenmanagement%20und%20Archivierung%20-%20Dokumentation%20der%20Quelldaten.jpg)
