### Tabelle _encounters_

|Schlüssel|  Spaltenname | Datentyp | Eigenschaften | Beschreibung |
|  -- |  -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) |  id | NVARCHAR(256) | PRIMARY KEY | Primärschlüssel, ID des Falls |
||  start | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS Z - Beginn des Falls |
||  stop | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS Z - Ende des Falls|
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) |  patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Beschreibung siehe verlinkte Tabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | organization_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [organizations (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-organizations) | Beschreibung siehe verlinkte Tabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | provider_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [providers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-providers) | Beschreibung siehe verlinkte Tabelle |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | payer_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) | Beschreibung siehe verlinkte Tabelle |
|| encounterclass | NVARCHAR(256) | DEFAULT NULL | Klassifizierung des Falls (z.B. ambulatory, emergency, inpatient, wellness, urgentcare) |
|| code | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Procedure General examination of patient (procedure) Code |
|| description | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Procedure General examination of patient (procedure) Beschreibung|
|| base_encounter_cost | NUMERIC(10, 2) | DEFAULT NULL | Kosten des Falls abzüglich Medikation, Impfungen, Prozeduren, etc. |
|| total_claim_cost | NUMERIC(10, 2) | DEFAULT NULL | Gesamtkosten des Falls |
|| payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | Anteil der Kostenübernahme des Versicherers |
|| reasoncode | NVARCHAR(256) | DEFAULT NULL | Diagnose gemäß SNOMED-CT |
|| reasondescription | NVARCHAR(256) | DEFAULT NULL | Beschreibung der SNOMED-CT Diagnose |
