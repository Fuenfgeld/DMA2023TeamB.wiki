### Tabelle _organizations_

| Spaltenname | Datentyp | Eigenschaften | Beschreibung |
| -- | -- | -- | -- |
| id | NVARCHAR (256) | PRIMARY KEY | Primärschlüssel, ID der Organisation |
| name | NVARCHAR (256) | DEFAULT NULL | Name der Organisation |
| address | NVARCHAR (256) | DEFAULT NULL | Adressangabe der Organisation (Straßennr, Straßenname) |
| city | NVARCHAR (256) | DEFAULT NULL | Stadt |
| state | NVARCHAR (256) | DEFAULT NULL | Land, in dem Organisation zu veorten ist |
| zip | NVARCHAR (256) | DEFAULT NULL | Postleitzahl |
| lat | NUMERIC (8, 6) | DEFAULT NULL | Geographische Koordinaten |
| lon | NUMERIC (8, 6) | DEFAULT NULL | Geographische Koordinaten |
| phone | NVARCHAR (256) | DEFAULT NULL | Telefonnummer |
| revenue | NUMERIC (10, 2) | DEFAULT NULL | Umsatz der Organisation |
| utilization | INT | DEFAULT NULL | Steuercode für Umsatzverwendung |