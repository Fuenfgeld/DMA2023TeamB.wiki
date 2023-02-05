In dem ursprünglichen Design des DWH sollten externe Quelldaten zur Analyse und Erfoschung der Hypothesen herangezogen und in das DWH implementiert werden. Im Zuge des Projekts wurde das DWH Design und die Analyse jedoch dahingehend angepasst, dass die externen Quelldaten nicht mehr benötigt wurden. Der Vollständigkeit halber werden diese hier dennoch dokumentiert. 

### Grading Tabelle 

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | grading | INTEGER | DEFAULT NULL | Klassifizierung für Schwere des Erkrankungszustandes anhand des SNOWMED-CT Codes |
| | grading_description| NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Schwere des Erkrankungszustandes |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | snomed-ct_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [conditions (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-conditions), [devices (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-devices) und [procedures (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-procedures)|
| | snomed-ct_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |

### Immunizations_classification Tabelle 

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | immunizations_classification | INTEGER | DEFAULT NULL | Klassifizierung der Impfungen |
| | immunizations_classification_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Impfungen |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | immunizations_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [immunizations (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-immunizations) |
| | immunizations_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |

### medications_classification Tabelle 

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | medications_classification | INTEGER | DEFAULT NULL | Klassifizierung der Medikation |
| | medications_classification_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Medikation|
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | medications_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [medications (code)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-medications) |
| | medications_code_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |


![Star Schema DWH Darstellung - Altes Design](https://github.com/Fuenfgeld/DMA2023TeamB/blob/772624074f4194a4e81dddddd4e1565a07cb1eec/Darstellungen/Star%20Schema%20DWH%20Darstellung%20-%20Altes%20Design.png)

![Star Schema DWH Drawio - Altes Design](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/Star%20Schema%20DWH%20Drawio%20-%20Altes%20Design.png)