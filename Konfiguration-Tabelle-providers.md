### Tabelle _providers_

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
🔑 | Id | UUID | true | Primary key of the Provider/Clinician.
🗝️ | Organization | UUID | true | Foreign key to the Organization that employees this provider.
  | Name | String | true | First and last name of the Provider.
  | Gender | String | true | Gender. M is male, F is female.
  | Speciality | String | true | Provider speciality.
  | Address | String | true | Provider's street address without commas or newlines.
  | City | String | true | Street address city.
  | State | String | false | Street address state abbreviation.
  | Zip | String | false | Street address zip or postal code.
  | Lat | Numeric | false | Latitude of Provider's address.
  | Lon | Numeric | false | Longitude of Provider's address.
  | Utilization | Numeric | true | The number of Encounter's performed by this provider.
