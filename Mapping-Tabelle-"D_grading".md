### D_grading Tabelle

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | grading | INTEGER | DEFAULT NULL | Klassifizierung für Schwere des Erkrankungszustandes anhand des SNOWMED-CT Codes |
| | grading_description| NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Schwere des Erkrankungszustandes |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | snomed-ct_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [conditions (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-conditions), [devices (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-devices) und [procedures (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-procedures)|
| | snomed-ct_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |