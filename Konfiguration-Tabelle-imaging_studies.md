### Tabelle _imaging_studies_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY | eindeutiger Code für jedes Tupel |
| date | DATE | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Beschreibung siehe verlinkte Tabelle |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters)| Beschreibung siehe verlinkte Tabelle |
bodysite_code | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT term bodysite |
bodysite_description | NVARCHAR(256) | DEFAULT NULL | Description for SNOMED-CT term bodysite |
modality_code | CHAR(2) | DEFAULT NULL | Abkürzung für Untersuchungsmodalität |
modality_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Untersuchungsmodalität |
sop_code | NVARCHAR(256) | DEFAULT NULL | DICOM SOP Code |
sop_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des DICOM SOP Codes |