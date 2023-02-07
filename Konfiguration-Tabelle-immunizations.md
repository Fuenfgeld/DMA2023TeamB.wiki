### Tabelle _immunizations_

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
  | Date | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | true | The date the immunization was administered.
🗝️ | Patient | UUID | true | Foreign key to the Patient.
🗝️ | Encounter | UUID | true | Foreign key to the Encounter where the immunization was administered.
  | Code | String | true | Immunization code from CVX.
  | Description | String | true | Description of the immunization.
  | Base_Cost | Numeric | true | The line item cost of the immunization.

