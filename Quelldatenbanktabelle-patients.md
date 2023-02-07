### Quelldatenbanktabelle _patients_

Die Spalte "Income" wurde entfernt; sie ist nicht Bestandteil des Datensatzes und wird lediglich im Data Dictionary aufgeführt.

  | Spaltenname | Datentyp | Änderung | Beschreibung
-- | -- | -- | -- | --
🔑 | Id | VARCHAR | Datentyp zuvor UUID | Primary Key. Unique Identifier of the patient.
  | BirthDate | Date (YYYY-MM-DD) | | The date the patient was born.
  | DeathDate | Date (YYYY-MM-DD) | | The date the patient died.
  | SSN | VARCHAR | Datentyp zuvor STRING | Patient Social Security identifier.
  | Drivers | VARCHAR | Datentyp zuvor STRING | Patient Drivers License identifier.
  | Passport | VARCHAR | Datentyp zuvor STRING | Patient Passport identifier.
  | Prefix | VARCHAR | Datentyp zuvor STRING | Name prefix, such as Mr., Mrs., Dr., etc.
  | First | VARCHAR | Datentyp zuvor STRING | First name of the patient.
  | Last | VARCHAR | Datentyp zuvor STRING | Last or surname of the patient.
  | Suffix | VARCHAR | Datentyp zuvor STRING | Name suffix, such as PhD, MD, JD, etc.
  | Maiden | VARCHAR | Datentyp zuvor STRING | Maiden name of the patient.
  | Marital | CHAR(1) | Datentyp zuvor STRING | Marital Status. M is married, S is single. Currently no support for divorce (D) or widowing (W)
  | Race | VARCHAR | Datentyp zuvor STRING | Description of the patient's primary race.
  | Ethnicity | VARCHAR | Datentyp zuvor STRING | Description of the patient's primary ethnicity.
  | Gender | CHAR(1) | Datentyp zuvor STRING | Gender. M is male, F is female.
  | BirthPlace | VARCHAR | Datentyp zuvor STRING | Name of the town where the patient was born.
  | Address | VARCHAR | Datentyp zuvor STRING | Patient's street address without commas or newlines.
  | City | VARCHAR | Datentyp zuvor STRING | Patient's address city.
  | State | VARCHAR | Datentyp zuvor STRING | Patient's address state.
  | County | VARCHAR | Datentyp zuvor STRING | Patient's address county.
  | Zip | VARCHAR | Datentyp zuvor STRING | Patient's zip code.
  | Lat | FLOAT | Datentyp zuvor NUMERIC | Latitude of Patient's address.
  | Lon | FLOAT | Datentyp zuvor NUMERIC | Longitude of Patient's address.
  | Healthcare_Expenses | FLOAT | Datentyp zuvor NUMERIC | The total lifetime cost of healthcare to the patient (i.e. what the patient paid).
  | Healthcare_Coverage | FLOAT | Datentyp zuvor NUMERIC | The total lifetime cost of healthcare services that were covered by Payers (i.e. what the insurance company paid).
