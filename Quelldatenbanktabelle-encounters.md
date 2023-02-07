### Quelldatenbanktabelle _encounters_

  | Spaltenname | Datentyp | Änderung | Beschreibung
-- | -- | -- | -- | --
🔑 | Id | VARCHAR | Datentyp zuvor UUID | Primary Key. Unique Identifier of the encounter.
  | Start | DATETIME | Datentyp zuvor UTC DATE | The date and time the encounter started.
  | Stop | DATETIME | Datentyp zuvor UTC DATE | The date and time the encounter concluded.
🗝️ | Patient | VARCHAR | Datentyp zuvor UUID | Foreign key to the Patient.
🗝️ | Organization | VARCHAR | Datentyp zuvor UUID | Foreign key to the Organization.
🗝️ | Provider | VARCHAR | Datentyp zuvor UUID | Foreign key to the Provider.
🗝️ | Payer | VARCHAR | Datentyp zuvor UUID | Foreign key to the Payer.
  | EncounterClass | INTEGER | Datentyp zuvor STRING | The class of the encounter, such as ambulatory, emergency, inpatient, wellness, or urgentcare
  | Description | VARCHAR | Datentyp zuvor STRING | Description of the type of encounter.
  | Base_Encounter_Cost | FLOAT | Datentyp zuvor NUMERIC | The base cost of the encounter, not including any line item costs related to medications, immunizations, procedures, or other services.
  | Total_Claim_Cost |  FLOAT | Datentyp zuvor NUMERIC | The total cost of the encounter, including all line items.
  | Payer_Coverage |  FLOAT | Datentyp zuvor NUMERIC| The amount of cost covered by the Payer.
  | ReasonCode |  INTEGER | Datentyp zuvor STRING | Diagnosis code from SNOMED-CT, only if this encounter targeted a specific condition.
  | ReasonDescription |  VARCHAR | Datentyp zuvor STRING | Description of the reason code.
