### Quelldatenbanktabelle _medications_

  | Spaltenname | Datentyp | Änderung | Beschreibung
-- | -- | -- | -- | --
  | Start | DATETIME | Datentyp zuvor UTC DATE | The date and time the medication was prescribed.
  | Stop | DATETIME | Datentyp zuvor UTC DATE | The date and time the prescription ended, if applicable.
🗝️ | Patient | VARCHAR | Datentyp zuvor UUID | Foreign key to the Patient.
🗝️ | Payer | VARCHAR | Datentyp zuvor UUID  | Foreign key to the Payer.
🗝️ | Encounter | VARCHAR | Datentyp zuvor UUID  | Foreign key to the Encounter where the medication was prescribed.
  | Code | INTEGER | Datentyp zuvor STRING | Medication code from RxNorm.
  | Description | VARCHAR | Datentyp zuvor STRING | Description of the medication.
  | Base_Cost | FLOAT | Datentyp zuvor NUMERIC | The line item cost of the medication.
  | Payer_Coverage | FLOAT | Datentyp zuvor NUMERIC | The amount covered or reimbursed by the Payer.
  | Dispenses | INTEGER | Datentyp zuvor NUMERIC | The number of times the prescription was filled.
  | TotalCost | FLOAT | Datentyp zuvor NUMERIC | The total cost of the prescription, including all dispenses.
  | ReasonCode | INTEGER | Datentyp zuvor STRING | Diagnosis code from SNOMED-CT specifying why this medication was prescribed.
  | ReasonDescription | VARCHAR | Datentyp zuvor STRING | Description of the reason code.