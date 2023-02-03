### D_medication_classification Tabelle 

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | medications_classification | INTEGER | DEFAULT NULL | Klassifizierung der Medikation |
| | medications_classification_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Medikation|
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | medications_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [medications (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-medications) |
| | medications_code_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |
