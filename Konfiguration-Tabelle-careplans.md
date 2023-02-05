### Tabelle _careplans_


| | Column Name | Data Type | Features | Description |
| -- |-- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | id | NVARCHAR(256) | PRIMARY KEY | Primary Key. Unique Identifier of the care plan. |
| | start | DATE (YYYY-MM-DD) | DEFAULT NULL |The date the care plan was initiated.  |
| | stop | DATE (YYYY-MM-DD) | DEFAULT NULL  | The date the care plan ended, if applicable. |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Foreign key to the Patient. |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Foreign key to the Encounter when the care plan was initiated. |
| | code | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT Care plan (record artifact) Code. |
| | description | NVARCHAR(256) | DEFAULT NULL | Description of the care plan. |
| | reasoncode | NVARCHAR(256) | DEFAULT NULL | Diagnosis code from SNOMED-CT that this care plan addresses. |
| | reasondescription | NVARCHAR(256) | DEFAULT NULL | Description of the reason code. |
