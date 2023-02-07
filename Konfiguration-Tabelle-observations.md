### Tabelle _observations_

Die Spalte "Category" ist nicht Bestandteil der Datenbanktabellen und somit nur im Data Dictionary aufgeführt.

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
  | Date | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | true | The date and time the observation was performed.
🗝️ | Patient | UUID | true | Foreign key to the Patient.
🗝️ | Encounter | UUID | true | Foreign key to the Encounter where the observation was performed.
  | Category | String | false | Observation category.
  | Code | String | true | Observation or Lab code from LOINC
  | Description | String | true | Description of the observation or lab.
  | Value | String | true | The recorded value of the observation.
  | Units | String | false | The units of measure for the value.
  | Type | String | true | The datatype of Value: text or numeric
