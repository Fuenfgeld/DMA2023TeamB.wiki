### Tabelle _organizations_

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
🔑 | Id | UUID | true | Primary key of the Organization.
  | Name | String | true | Name of the Organization.
  | Address | String | true | Organization's street address without commas or newlines.
  | City | String | true | Street address city.
  | State | String | false | Street address state abbreviation.
  | Zip | String | false | Street address zip or postal code.
  | Lat | Numeric | false | Latitude of Organization's address.
  | Lon | Numeric | false | Longitude of Organization's address.
  | Phone | String | false | Organization's phone number.
  | Revenue | Numeric | true | The monetary revenue of the organization during the entire simulation.
  | Utilization | Numeric | true | The number of Encounters performed by this Organization.
