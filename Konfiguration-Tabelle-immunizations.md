### Tabelle _immunizations_

| Schlüssel | Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- | -- |
|| date | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS |
|xxx| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Siehe Referenztabelle |
|| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Siehe Referenztabelle |
|| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Code für Impfung |
|| description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des SNOMED-CT Codes |
|| base_cost | NUMERIC(10, 2) | DEFAULT NULL | Kosten der respektiven Impfung |