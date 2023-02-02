### Tabelle _supplies_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| | date | DATE (YYYY-MM-DD) | DEFAULT NULL | Datumsangabe, wann Versorgungsgüter genutzt wurden |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Fremdschlüssel auf Patient referierend |
| ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png) | encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Fremdschlüssel auf Visite referierend, wo Verbrauchsmittel genutzt wurden |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT code, welcher Typ Verbrauchsmittel genutzt wurde |
| | description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des Verbrauchsmittels gemäß SNOMED-CT code |
| | quantity | INT | DEFAULT NULL | Menge an benutzten Verbrauchsmitteln |