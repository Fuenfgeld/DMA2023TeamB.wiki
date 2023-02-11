### Faktentabelle _f_erkrankungsverlauf_

|  | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| 🗝️ | Patient_Id | INTEGER | DEFAULT NULL | FOREIGN KEY to [d_patients (Id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_patients%22) |
| 🗝️ | Conditions_Code | INTEGER| DEFAULT NULL | FOREIGN KEY to [d_conditions (Code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)|
| 🗝️ | Medications_Code| INTEGER | DEFAULT NULL | FOREIGN KEY to [d_medications (Code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)|
| 🗝️ | Devices_Code | INTEGER | DEFAULT NULL | FOREGIN KEY to [d_devices (Code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)|
| 🗝️ | Procedures_Code | INTEGER | DEFAULT NULL | FOREGIN KEY to [d_procedures (Code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)|
| | Covid_Grading | CHAR(1) | DEFAULT NULL | Grading of Covid 19 severity of disease. |
| | Medications_Classification | CHAR(1)| DEFAULT NULL | Classification of medication type. |