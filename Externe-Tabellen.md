### Grading Tabelle 

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| grading | INTEGER | DEFAULT NULL | Klassifizierung für Schwere des Erkrankungszustandes anhand des SNOWMED-CT Codes |
| grading_description| NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Schwere des Erkrankungszustandes |
| snomed-ct_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [conditions (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-conditions), [devices (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-devices) und [procedures (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-procedures)|
| snomed-ct_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |

### Immunizations classifications Tabelle 

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| immunizations_classification | INTEGER | DEFAULT NULL | Klassifizierung der Impfungen |
| immunizations_classification_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Impfungen |
| immunizations_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [immunizations (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-immunizations) |
| immunizations_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |

### Medications classifications Tabelle 

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| medications_classification | INTEGER | DEFAULT NULL | Klassifizierung der Medikation |
| medications_classification_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Medikation|
| medications_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [medications (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-medications) |
| medications_code_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |
