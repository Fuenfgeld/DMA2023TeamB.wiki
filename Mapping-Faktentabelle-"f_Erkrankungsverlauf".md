### Faktentabelle _f_erkrankungsverlauf_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
|  | patient_id | INTEGER | DEFAULT NULL | FOREIGN KEY zu [d_patients (patients_id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_patients%22) |
| | conditions_code | INTEGER| DEFAULT NULL | FOREIGN KEY zu [d_conditions (conditions_code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)|
| | medications_code| INTEGER | DEFAULT NULL | FOREIGN KEY zu [d_medications (medications_code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)|
| | devices_code | INTEGER | DEFAULT NULL | FOREGIN KEY zu [d_devices (devices_code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)|
| | procedures_code | INTEGER | DEFAULT NULL | FOREGIN KEY zu [d_procedures (procedures_code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)|
| | immunizations_code | INTEGER | DEFAULT NULL | FOREIGN KEY zu [d_immunizations (immunizations_code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_immunizations%22)|
| | encounters_id| INTEGER | DEFAULT NULL | FOREIGN KEY zu [d_encounters (encounters_id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_encounters%22)|