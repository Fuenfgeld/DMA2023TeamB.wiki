### Dimensionstabelle _d_patients_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | patient_id | NVARCHAR(256) | PRIMARY KEY | Primärschlüssel, Patient:innen-ID für [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients)|
| | birthdate | DATE | DEFAULT NULL | Geburtsdatum |
| | deathdate | DATE | DEFAULT NULL | Sterbedatum |
| | gender | CHAR(1) | DEFAULT NULL | Geschlecht |
