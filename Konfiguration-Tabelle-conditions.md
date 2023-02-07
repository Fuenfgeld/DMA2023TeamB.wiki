### Tabelle _conditions_

|  | Spaltenname | Datentyp | Erforderlich? | Beschreibung|
|-- | -- | -- | -- | --|
|  | Start | Date (YYYY-MM-DD) | true | The date the condition was diagnosed.|
|  | Stop | Date (YYYY-MM-DD) | false | The date the condition resolved, if applicable.|
|🗝️ | Patient | UUID | true | Foreign key to the Patient.|
|🗝️ | Encounter | UUID | true | Foreign key to the Encounter when the condition was diagnosed.|
|  | Code | String | true | Diagnosis code from SNOMED-CT|
| | Description | String | true | Description of the condition.|


