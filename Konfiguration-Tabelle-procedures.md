### Tabelle _procedures_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| date | TIMESTAMP | PRIMARY KEY | Zeitpunkt der Prozedur YYYY-MM-DD T HH-MM-SS |
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Siehe Referenztabelle |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Siehe Referenztabelle |
| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Prozedurencode |
| description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Prozedurencodes |
| base_cost | NUMERIC(10, 2) | DEFAULT NULL | Basiskosten für Prozedur |
| reasoncode | NVARCHAR(256) | DEFAULT NULL | SNOMED-CT Code Grund für erfolgte Prozedur |
| reasondescription | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Codes für Prozedurengrund |
