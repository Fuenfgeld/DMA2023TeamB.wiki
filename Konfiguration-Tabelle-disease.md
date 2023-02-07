### Tabelle _disease_

Diese Tabelle existiert im Datensatz der Covid19-Erkrankung ist aber nicht im Data Dictionary von Synthea aufgeführt. Zudem ist diese Tabelle nicht mit Daten beladen. In anderen Erkrankungen, wie z.B. in Allergien, ist diese Tabelle ebenfalls existent, jedoch mit Daten beladen.
So haben wir eine eigene Tabelle angelehnt an das Synthea Data Dictionary erstellt.

| | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
|| start | DATE (YYYY-MM-DD) | DEFAULT NULL | Beginning of disease. |
|| stop | DATE (YYYY-MM-DD) | DEFAULT NULL | End of disease, if applicable. |
| 🗝️ | patient_id | UIDD | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Foreign key to the patient. |
|🗝️  | encounter_id | UIDD | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Foreign key to the Encounter when the disease was diagnosed. |
|  | code | STRING | DEFAULT NULL | SNOMED CT Concept Clinical finding Code |
|| description | STRING | DEFAULT NULL | SNOMED CT Concept Clinical finding description. |