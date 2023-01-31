### Tabelle _providers_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY | Primärschlüssel, ID der Klinik(er) |
| organization_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [organizations (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-organizations) | Siehe Referenztabelle |
| name | NVARCHAR(256) | DEFAULT NULL | Vor- und Nachname des Klinikers |
| gender | CHAR(1) | DEFAULT NULL | Geschlecht. M für männlich, F für weiblich |
| speciality | NVARCHAR(256) | DEFAULT NULL | Fachbezeichnung/Spezialisierung des Klinikers |
| address | NVARCHAR(256) | DEFAULT NULL | Adressangabe (Hausnummer Straßenname) |
| city | NVARCHAR(256) | DEFAULT NULL | Lokalisation (Stadt) |
| state | NVARCHAR(256) | DEFAULT NULL | Lokalisation (Staat) |
| zip | NVARCHAR(256) | DEFAULT NULL | Postleitzahl |
| lat | NUMERIC(8, 6) | DEFAULT NULL | Geographische Angabe |
| lon | NUMERIC(8, 6) | DEFAULT NULL | Geographische Angabe |
| utilization | INT | DEFAULT NULL | Anzahl der Visiten, die von Kliniker geleistet wird |