### Quelldatenbanktabelle _procedures_

Die Spalte "Stop"-Datum wurde entfernt; sie ist keine Spalte in den Datenbankstabellen und somit nur im Data Dictionary aufgeführt.

  | Spaltenname | Datentyp | Änderung | Beschreibung
-- | -- | -- | -- | --
  | Date | DATETIME | Datentyp zuvor UTC DATE | The date and time the procedure was performed.
🗝️ | Patient | VARCHAR | Datentyp zuvor UUID | Foreign key to the Patient.
🗝️ | Encounter |  VARCHAR | Datentyp zuvor UUID | Foreign key to the Encounter where the procedure was performed.
  | Code | INTEGER | Datentyp zuvor STRING | Procedure code from SNOMED-CT
  | Description | VARCHAR | Datentyp zuvor STRING | Description of the procedure.
  | Base_Cost | FLOAT | Datentyp zuvor NUMERIC | The line item cost of the procedure.
  | ReasonCode | INTEGER | Datentyp zuvor STRING | Diagnosis code from SNOMED-CT specifying why this procedure was performed.
  | ReasonDescription | VARCHAR | Datentyp zuvor STRING | Description of the reason code.
