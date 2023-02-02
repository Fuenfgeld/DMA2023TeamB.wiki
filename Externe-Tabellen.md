### Grading Tabelle 

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| | grading | INTEGER | DEFAULT NULL | Klassifizierung für Schwere des Erkrankungszustandes anhand des SNOWMED-CT Codes |
| | grading_description| NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Schwere des Erkrankungszustandes |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | snomed-ct_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [conditions (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-conditions), [devices (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-devices) und [procedures (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-procedures)|
| | snomed-ct_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |

### Immunizations classifications Tabelle 

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| | immunizations_classification | INTEGER | DEFAULT NULL | Klassifizierung der Impfungen |
| | immunizations_classification_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Impfungen |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | immunizations_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [immunizations (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-immunizations) |
| | immunizations_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |

### Medications classifications Tabelle 

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| | medications_classification | INTEGER | DEFAULT NULL | Klassifizierung der Medikation |
| | medications_classification_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Medikation|
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | medications_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [medications (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-medications) |
| | medications_code_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |
