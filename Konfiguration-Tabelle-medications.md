### Tabelle _medications_

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
  | Start | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | true | The date and time the medication was prescribed.
  | Stop | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | false | The date and time the prescription ended, if applicable.
🗝️ | Patient | UUID | true | Foreign key to the Patient.
🗝️ | Payer | UUID | true | Foreign key to the Payer.
🗝️ | Encounter | UUID | true | Foreign key to the Encounter where the medication was prescribed.
  | Code | String | true | Medication code from RxNorm.
  | Description | String | true | Description of the medication.
  | Base_Cost | Numeric | true | The line item cost of the medication.
  | Payer_Coverage | Numeric | true | The amount covered or reimbursed by the Payer.
  | Dispenses | Numeric | true | The number of times the prescription was filled.
  | TotalCost | Numeric | true | The total cost of the prescription, including all dispenses.
  | ReasonCode | String | false | Diagnosis code from SNOMED-CT specifying why this medication was prescribed.
  | ReasonDescription | String | false | Description of the reason code.
