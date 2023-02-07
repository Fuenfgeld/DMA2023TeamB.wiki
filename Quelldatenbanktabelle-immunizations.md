### Quelldatenbanktabelle _immunizations_

  | Spaltenname | Datentyp | Änderung | Beschreibung
-- | -- | -- | -- | --
  | Date | DATETIME | Datentyp zuvor UTC DATE | The date the immunization was administered.
🗝️ | Patient | VARCHAR | Datentyp zuvor UUIC | Foreign key to the Patient.
🗝️ | Encounter | VARCHAR | Datentyp zuvor UUIC| Foreign key to the Encounter where the immunization was administered.
  | Code | INTEGER| Datentyp zuvor STRING| Immunization code from CVX.
  | Description | VARCHAR | Datentyp zuvor UUIC | Description of the immunization.
  | Base_Cost | FLOAT | Datentyp zuvor NUMERIC | The line item cost of the immunization.

