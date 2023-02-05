### F_Erkrankungsverlauf Tabelle - in Anpassung

### Tabelle _patients_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
| ![image](https://user-images.githubusercontent.com/122311381/215612752-e4a213b4-d2bc-4c0c-bb4a-113f187df98b.png) | patient_id | NVARCHAR(256) | PRIMARY KEY | Primärschlüssel, Patient:innen-ID |
| | conditions_code | INTEGER| DEFAULT NULL | FOREIGN KEY zu D_grading, SNOMED-CT Code aus interner Quelldatentabelle [conditions]()|
| | medications_code| INTEGER | DEFAULT NULL | FOREIGN KEY zu D_medication_classification, SNOMED-CT Code aus interner Quelldatentabelle [medications]()|
| | devices_code | INTEGER | DEFAULT NULL | FOREGIN KEY zu D_grading, SNOMED-CT Code aus interner Quelldatentabelle [devices]()|
| | procedures_code | INTEGER | DEFAULT NULL | FOREGIN KEY zu D_grading, SNOMED-CT Code aus interner Quelldatentabelle [procedures]()|
| | immunizations_code | INTEGER | DEFAULT NULL | FOREIGN KEY zu D_immunizations_classification, SNOMED-CT Code aus interner Quelldatentabelle [immunizations]()|
| | encounters_id| INTEGER | DEFAULT NULL | FOREIGN KEY zu D_immunizations_classification, SNOMED-CT Code aus interner Quelldatentabelle [immunizations]()|