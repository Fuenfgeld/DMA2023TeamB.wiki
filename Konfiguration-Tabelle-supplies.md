### Tabelle _supplies_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| date | DATE (YYYY-MM-DD) | DEFAULT NULL | Datumsangabe, wann Versorgungsgüter genutzt wurden |
| patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [patients (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients) | Fremdschlüssel auf Patient referierend |
| encounter_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [encounters (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters) | Fremdschlüssel auf Visite referierend, wo Verbrauchsmittel genutzt wurden |
| code | NVARCHAR(256) | PRIMARY KEY | SNOMED-CT code, welcher Typ Verbrauchsmittel genutzt wurde |
| description | NVARCHAR(256) | DEFAULT NULL | Beschreibung des Verbrauchsmittels gemäß SNOMED-CT code |
| quantity | INT | DEFAULT NULL | Menge an benutzten Verbrauchsmitteln |