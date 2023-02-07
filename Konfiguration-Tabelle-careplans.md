### Tabelle _careplans_


Column Name | Data Type | Required? | Description |
| -- | -- | -- | -- |
|🔑 | Id | UUID | true | Primary Key. Unique Identifier of the care plan. |
|  | Start | Date (YYYY-MM-DD) | true | The date the care plan was initiated. |
|  | Stop | Date (YYYY-MM-DD) | false | The date the care plan ended, if applicable.|
| 🗝️ | Patient | UUID | true | Foreign key to the Patient. |
| 🗝️ | Encounter | UUID | true | Foreign key to the Encounter when the care plan was initiated.|
|  | Code | String | true | Code from SNOMED-CT|
|  | Description | String | true | Description of the care plan.|
|  | ReasonCode | String | true | Diagnosis code from SNOMED-CT that this care plan addresses.|
|  | ReasonDescription | String | true | Description of the reason code.|

