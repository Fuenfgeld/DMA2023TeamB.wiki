### Tabelle _devices_

| | Column Name | Data Type | Features | Description |
| -- | -- | -- | -- | -- |
|| start | DATETIME (YYYY-MM-DD HH-MM-SS) | DEFAULT NULL | The date and time the device was associated to the patient. |
|| stop | DATETIME (YYYY-MM-DD HH-MM-SS) | DEFAULT NULL | The date and time the device was removed, if applicable. |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png)| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Foreign key to the Patient. |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png)| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters)  | Foreign key to the Encounter when the device was associated. |
|![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png)| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Concept Device Code |
|| description | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Device description. |
|| udi | NVARCHAR(256) | DEFAULT NULL | Unique Device Identifier for the device. |