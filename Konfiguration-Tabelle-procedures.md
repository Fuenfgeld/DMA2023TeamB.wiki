### Tabelle _procedures_

Das "Stop"-Datum ist keine Spalte in den Datenbankstabellen und somit nur im Data Dictionary aufgeführt.

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
  | Date | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | true | The date and time the procedure was performed.
  | Stop | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | false | The date and time the procedure was completed, if applicable.
🗝️ | Patient | UUID | true | Foreign key to the Patient.
🗝️ | Encounter | UUID | true | Foreign key to the Encounter where the procedure was performed.
  | Code | String | true | Procedure code from SNOMED-CT
  | Description | String | true | Description of the procedure.
  | Base_Cost | Numeric | true | The line item cost of the procedure.
  | ReasonCode | String | false | Diagnosis code from SNOMED-CT specifying why this procedure was performed.
  | ReasonDescription | String | false | Description of the reason code.
