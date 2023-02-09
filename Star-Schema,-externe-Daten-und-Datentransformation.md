## Transformation der Datentypen der Mapping-Tabellen des Data Warehouses
Die folgenden Datentypen sind im Synthea Data Dictionary hinterlegt. Nach Sichtung der Werte der Attribute haben wir uns teilweise um Anpassung dieser Werte für unsere Datenbank entschieden (bezüglich SQL-Datenbank siehe [dort](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema). Diese Transformation wurde für eine weitere Implementierung der Quelldaten von der Datenbank in das ANTICOVIS Data Warehouse beibehalten.
Unter Anderem umfassen diese:

* UUID -> Die Daten können auch als VARCHAR gelagert werden, da keine zusätzlichen Attribute für diese Spalte im Nachhinein ergänzt werden sollen. Betrifft: d_patients.ID
* NUMERIC -> Das Synthea Data Dictionary diskriminiert nicht zwischen INTEGER oder z.B. FLOAT. Wir haben an entsprechenden Stellen spezifische Terme eingesetzt. Betrifft:
    * d_devices.code
    * d_medications.code
    * d_procedures.code
    * d_conditions_code
    * f_erkrankungsverlauf (jeweilige Codes, Grading und Klassifikation)
* STRING -> Ebenso differenziert das Synthea Data Dictionary nicht zwischen VARCHAR oder CHAR. Hierdurch können aber die Kosten des Prozesses gesenkt werden. So haben wir an entsprechenden Stellen Änderungen vorgenommen. Betrifft:
    * d_devices.description
    * d_medications.description
    * d_procedures.description
    * conditions.description




Mit den im [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/ETL-Prozess) angestellten Überlegungen, ergibt sich für das zu implementierende Data Warehouse folgende Struktur:

![Darstellung Data Warehouse Struktur bulleted](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/StarSchema_ANTICOVIS_bullets_v2.jpg)

Daraus ergibt sich das folgende Star-Schema: 

![Star Schema DWH](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/StarSchema_ANTICOVIS_v2.jpg)