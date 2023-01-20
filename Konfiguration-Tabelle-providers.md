### Tabelle _providers_

| Spaltenname | Datentyp | Eigenschaften |
| -- | -- | -- |
| id | NVARCHAR(256) | PRIMARY KEY |
| organization_id | NVARCHAR(256) | FOREIGN KEY REFERENCES [organizations (id)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-organizations) |
| name | NVARCHAR(256) | DEFAULT NULL |
| gender | CHAR(1) | DEFAULT NULL |
| speciality | NVARCHAR(256) | DEFAULT NULL |
| address | NVARCHAR(256) | DEFAULT NULL |
| city | NVARCHAR(256) | DEFAULT NULL |
| state | NVARCHAR(256) | DEFAULT NULL |
| zip | NVARCHAR(256) | DEFAULT NULL |
| lat | NUMERIC(8, 6) | DEFAULT NULL |
| lon | NUMERIC(8, 6) | DEFAULT NULL |
| utilization | INT | DEFAULT NULL |