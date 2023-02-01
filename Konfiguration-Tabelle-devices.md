### Tabelle _devices_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
|| start | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS Z - Beginn der Geräteverwendung |
|| stop | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS Z - Ende der Geräteverwendung|
|![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png)| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Beschreibung siehe verlinkte Tabelle |
|![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) ![image](https://user-images.githubusercontent.com/122311381/215612323-32baff3f-93a5-448b-87d7-8a86c3098883.png)| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Beschreibung siehe verlinkte Tabelle |
|![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png)| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Concept Device Code |
|| description | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Device Beschreibung|
|| udi | NVARCHAR(256) | DEFAULT NULL | Einmalige Produktkennung des Geräts (Unique Device Identifier) |