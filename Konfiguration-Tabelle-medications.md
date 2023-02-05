### Tabelle _medications_

| | Column Name | Data Type | Features | Description |
| -- | -- | -- | -- | -- |
| | start | DATETIME (YYYY-MM-DD HH-MM-SS)| DEFAULT NULL | The date and time the medication was prescribed. | 
| | stop | DATETIME (YYYY-MM-DD HH-MM-SS) | DEFAULT NULL | The date and time the prescription ended, if applicable. | 
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | code | NVARCHAR(256)  | patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Foreign key to the Patient. |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | code | NVARCHAR(256)  | payer_id | NVARCHAR(256) |  PRIMARY KEY, FOREIGN KEY REFERENCES [payers (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers) | Foreign key to the Payer. |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png)  | code | NVARCHAR(256) | encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Foreign key to the Encounter where the medication was prescribed. |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | code | NVARCHAR(256) | PRIMARY KEY | Medication code from RxNorm. |
| | description | VARCHAR(256) | DEFAULT NULL | Description of the medication. |
| | base_cost | NUMERIC(10, 2) | DEFAULT NULL | The item cost of the medication. |
| | payer_coverage | NUMERIC(10, 2) | DEFAULT NULL | The amount covered or reimbursed by the Payer. |
| | dispenses | INT | DEFAULT NULL | The number of times the prescription was filled. |
| | totalcost | NUMERIC(10, 2) | DEFAULT NULL | The total cost of the prescription, including all dispenses. |
| | reasoncode | NVARCHAR(256) | DEFAULT NULL | Diagnosis code from SNOMED-CT specifying why this medication was prescribed. |
| | reasondescription | NVARCHAR(256) | DEFAULT NULL | Description of the reason code. |