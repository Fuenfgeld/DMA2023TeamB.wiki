### Tabelle _encounters_

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
🔑 | Id | UUID | true | Primary Key. Unique Identifier of the encounter.
  | Start | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | true | The date and time the encounter started.
  | Stop | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | false | The date and time the encounter concluded.
🗝️ | Patient | UUID | true | Foreign key to the Patient.
🗝️ | Organization | UUID | true | Foreign key to the Organization.
🗝️ | Provider | UUID | true | Foreign key to the Provider.
🗝️ | Payer | UUID | true | Foreign key to the Payer.
  | EncounterClass | String | true | The class of the encounter, such as ambulatory, emergency, inpatient, wellness, or urgentcare
  | Description | String | true | Description of the type of encounter.
  | Base_Encounter_Cost | Numeric | true | The base cost of the encounter, not including any line item costs related to medications, immunizations, procedures, or other services.
  | Total_Claim_Cost | Numeric | true | The total cost of the encounter, including all line items.
  | Payer_Coverage | Numeric | true | The amount of cost covered by the Payer.
  | ReasonCode | String | false | Diagnosis code from SNOMED-CT, only if this encounter targeted a specific condition.
  | ReasonDescription | String | false | Description of the reason code.
