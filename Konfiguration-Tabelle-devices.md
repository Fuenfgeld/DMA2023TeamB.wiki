### Tabelle _devices_

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
  | Start | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | true | The date and time the device was associated to the patient.
  | Stop | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | false | The date and time the device was removed, if applicable.
🗝️ | Patient | UUID | true | Foreign key to the Patient.
🗝️ | Encounter | UUID | true | Foreign key to the Encounter when the device was associated.
  | Code | String | true | Type of device, from SNOMED-CT
  | Description | String | true | Description of the device.
  | UDI | String | true | Unique Device Identifier for the device.

