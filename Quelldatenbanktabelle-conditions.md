### Quelldatentabelle _conditions_

|  | Spaltenname | Datentyp | Änderung| Beschreibung|
|-- | -- | -- | -- | --|
|  | Start | Date (YYYY-MM-DD) | | The date the condition was diagnosed.|
|  | Stop | Date (YYYY-MM-DD) | | The date the condition resolved, if applicable.|
|🗝️ | Patient | VARCHAR | Datentyp zuvor UUID | Foreign key to the Patient.|
|🗝️ | Encounter | VARCHAR | Datentyp zuvor UUID | Foreign key to the Encounter when the condition was diagnosed.|
|  | Code | INTEGER | Datentyp zuvor STRING | Diagnosis code from SNOMED-CT|
| | Description | VARCHAR | Datentyp zuvor STRING | Description of the condition.|


