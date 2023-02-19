### Faktentabelle _F_ANTICOVIS_

|  | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| 🗝️ | Patient_Id | VARCHAR| DEFAULT NULL | FOREIGN KEY to [d_patients (Id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_patients%22) |
| 🗝️ | Conditions_Code | INTEGER| DEFAULT NULL | FOREIGN KEY to [d_conditions (Code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)|
| 🗝️ | Medications_Code| INTEGER | DEFAULT NULL | FOREIGN KEY to [d_medications (Code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)|
| 🗝️ | Devices_Code | INTEGER | DEFAULT NULL | FOREGIN KEY to [d_devices (Code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)|
| 🗝️ | Procedures_Code | INTEGER | DEFAULT NULL | FOREGIN KEY to [d_procedures (Code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)|
| | Cov_Grading | INTEGER | DEFAULT NULL | Grading of Covid 19 severity of disease. |
| | Med_Classification | INTEGER | DEFAULT NULL | Classification of medication type. |