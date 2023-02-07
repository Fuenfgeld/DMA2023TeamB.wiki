### Tabelle _payer_transitions_

Die Spalten "Member ID", "Secondary Payer" und "Owner Name" sind nicht Bestandteil der Datenbank und nur im Data Dictionary aufgeführt.

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
🗝️ | Patient | UUID | true | Foreign key to the Patient.
  | Member ID | UUID | false | Member ID for the Insurance Plan.
  | Start_Year | Date (YYYY) | true | The year the coverage started (inclusive).
  | End_Year | Date (YYYY) | true | The year the coverage ended (inclusive).
🗝️ | Payer | UUID | true | Foreign key to the Payer.
  | Secondary Payer | UUID | false | Foreign key to the Secondary Payer.
  | Ownership | String | false | The owner of the insurance policy. Legal values: Guardian, Self, Spouse.
  | Owner Name | String | false | The name of the insurance policy owner.

