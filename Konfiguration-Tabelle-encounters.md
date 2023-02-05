### Tabelle _encounters_

| | Column Name | Data Type | Features | Description |
|  -- |  -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) |  id | NVARCHAR(256) | PRIMARY KEY | Primary Key. Unique Identifier of the encounter. |
||  start | DATETIME (YYYY-MM-DD HH-MM-SS) | DEFAULT NULL | The date and time the encounter started. |
||  stop | DATETIME (YYYY-MM-DD HH-MM-SS)| DEFAULT NULL | The date and time the encounter concluded. |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) |  patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Foreign key to the Patient. |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | organization_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [organizations (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-organizations) | Foreign key to the Organization. |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | provider_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [providers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-providers) | Foreign key to the Provider. |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | payer_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) | Foreign key to the Payer. |
|| encounterclass | NVARCHAR(256) | DEFAULT NULL | The class of the Encounter (z.B. ambulatory, emergency, inpatient, wellness, urgentcare). |
|| code | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Procedure General examination of patient (procedure) Code |
|| description | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Procedure General examination of patient (procedure) description. |
|| base_encounter_cost | NUMERIC(10, 2) | DEFAULT NULL | The base cost of the encounter, not including any line item costs related to medications, immunizations, procedures, or other services. |
|| total_claim_cost | NUMERIC(10, 2) | DEFAULT NULL | The total cost of the encounter, including all line items. |
|| payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | The amount of cost covered by the Payer. |
|| reasoncode | NVARCHAR(256) | DEFAULT NULL | Diagnosis code from SNOMED-CT, only if this encounter targeted a specific condition. |
|| reasondescription | NVARCHAR(256) | DEFAULT NULL | Description of the reason code. |
