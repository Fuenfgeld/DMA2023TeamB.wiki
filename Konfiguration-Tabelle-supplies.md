### Tabelle _supplies_

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
  | Date | Date (YYYY-MM-DD) | true | The date the supplies were used.
🗝️ | Patient | UUID | true | Foreign key to the Patient.
🗝️ | Encounter | UUID | true | Foreign key to the Encounter when the supplies were used.
  | Code | String | true | Code for the type of supply used, from SNOMED-CT
  | Description | String | true | Description of supply used.
  | Quantity | Numeric | true | Quantity of supply used.
