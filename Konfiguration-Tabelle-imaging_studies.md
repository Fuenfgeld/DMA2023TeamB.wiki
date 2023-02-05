### Tabelle _imaging_studies_

| | Column Name | Data Type | Features | Description |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | id | NVARCHAR(256) | PRIMARY KEY | Non-unique identifier of the imaging study. An imaging study may have multiple rows. |
|| date | DATETIME (YYYY-MM-DD HH-MM-SS) | DEFAULT NULL | The date and time the imaging study was conducted. |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Foreign key to the Patient. |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters)| Foreign key to the Encounter where the imaging study was conducted. |
|| bodysite_code | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT term bodysite |
|| bodysite_description | NVARCHAR(256) | DEFAULT NULL | Description for SNOMED-CT term bodysite |
|| modality_code | CHAR(2) | DEFAULT NULL | DICOM-DCM code describing the method used to take the images. |
|| modality_description | NVARCHAR(256) | DEFAULT NULL | Description of the modality. |
|| sop_code | NVARCHAR(256) | DEFAULT NULL | DICOM SOP Code describing the Subject-Object Pair (SOP) that constitutes the image. |
|| sop_description | NVARCHAR(256) | DEFAULT NULL | Description of the SOP code. |
|| procedure_code | NVARCHAR(256) | DEFAULT NULL | Procedure code from SNOMED-CT. |
