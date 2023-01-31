### Tabelle _devices_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| start | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS Z - Beginn der Geräteverwendung |
| stop | TIMESTAMP | DEFAULT NULL | Datumsangabe YYYY-MM-DD T HH-MM-SS Z - Ende der Geräteverwendung|
| patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Beschreibung siehe verlinkte Tabelle |
| encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Beschreibung siehe verlinkte Tabelle |
| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT Concept Device Code |
| description | NVARCHAR(256) | DEFAULT NULL | SNOMED CT Concept Device Beschreibung|
| udi | NVARCHAR(256) | DEFAULT NULL | Einmalige Produktkennung des Geräts (Unique Device Identifier) |