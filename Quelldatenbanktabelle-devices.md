### Quelldatenbanktabelle _devices_

  | Spaltenname | Datentyp | Änderung | Beschreibung
-- | -- | -- | -- | --
  | Start | DATETIME | Datentyp zuvor UTC Date | The date and time the device was associated to the patient.
  | Stop | DATETIME | Datentyp zuvor UTC Date | The date and time the device was removed, if applicable.
🗝️ | Patient | VARCHAR | Datentyp zuvor UUID | Foreign key to the Patient.
🗝️ | Encounter | VARCHAR | Datentyp zuvor UUID | Foreign key to the Encounter when the device was associated.
  | Code | INTEGER | Datentyp zuvor STRING | Type of device, from SNOMED-CT
  | Description | VARCHAR | Datentyp zuvor STRING | Description of the device.
  | UDI | VARCHAR | Datentyp zuvor STRING | Unique Device Identifier for the device.
