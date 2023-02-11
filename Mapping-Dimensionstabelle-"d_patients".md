### Dimensionstabelle _d_patients_

| | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| 🔑 | patient_id | NVARCHAR | PRIMARY KEY | Unique Identifier of the patient. |
| | birthdate | DATE | DEFAULT NULL | The date the patient was born. |
| | deathdate | DATE | DEFAULT NULL | The date the patient died. |
| | gender | CHAR(1) | DEFAULT NULL | Gender. M is male, F is female. |
