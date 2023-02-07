### Tabelle _payers_

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
🔑 | Id | UUID | true | Primary key of the Payer (e.g. Insurance).
  | Name | String | true | Name of the Payer.
  | Address | String | false | Payer's street address without commas or newlines.
  | City | String | false | Street address city.
  | State_Headquartered | String | false | Street address state abbreviation.
  | Zip | String | false | Street address zip or postal code.
  | Phone | String | false | Payer's phone number.
  | Amount_Covered | Numeric | true | The monetary amount paid to Organizations during the entire simulation.
  | Amount_Uncovered | Numeric | true | The monetary amount not paid to Organizations during the entire simulation, and covered out of pocket by patients.
  | Revenue | Numeric | true | The monetary revenue of the Payer during the entire simulation.
  | Covered_Encounters | Numeric | true | The number of Encounters paid for by this Payer.
  | Uncovered_Encounters | Numeric | true | The number of Encounters not paid for by this Payer, and paid out of pocket by patients.
  | Covered_Medications | Numeric | true | The number of Medications paid for by this Payer.
  | Uncovered_Medications | Numeric | true | The number of Medications not paid for by this Payer, and paid out of pocket by patients.
  | Covered_Procedures | Numeric | true | The number of Procedures paid for by this Payer.
  | Uncovered_Procedures | Numeric | true | The number of Procedures not paid for by this Payer, and paid out of pocket by patients.
  | Covered_Immunizations | Numeric | true | The number of Immunizations paid for by this Payer.
  | Uncovered_Immunizations | Numeric | true | The number of Immunizations not paid for by this Payer, and paid out of pocket by patients.
  | Unique_Customers | Numeric | true | The number of unique patients enrolled with this Payer during the entire simulation.
  | QOLS_Avg | Numeric | true | The average Quality of Life Scores (QOLS) for all patients enrolled with this Payer during the entire simulation.
  | Member_Months | Numeric | true | The total number of months that patients were enrolled with this Payer during the simulation and paid monthly premiums (if any).
