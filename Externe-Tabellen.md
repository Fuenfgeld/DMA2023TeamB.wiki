### Grading Tabelle 

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| grading | INTEGER | DEFAULT NULL | Klassifizierung für Schwere des Erkrankungszustandes anhand des SNOWMED-CT Codes |
| grading_description| NVARCHAR(256) | DEFAULT NULL | Beschreibung der Klassifizierung für Schwere des Erkrankungszustandes |
| snomed-ct_code| INTEGER | PRIMARY KEY | SNOWMED-CT Code für [conditions(ID)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-conditions), [devices(ID)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-devices) und [procedures(ID)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-procedures)|
| snomed-ct_description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOWMED-CT Codes |
