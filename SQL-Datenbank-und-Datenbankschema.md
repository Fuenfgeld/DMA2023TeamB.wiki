# Adaptation des Umfangs und der Datentypen der Quellentabellen speziell für die ANTICOVIS-Fragestellungen.

## Leere Tabellen im Covid 19-Datensatz

Für den Covid 19-Datensatz sind in den folgenden CSV Dateien keinerlei Daten hinterlegt:

* [disease.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/disease.csv)
* [imaging_studies.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/imaging_studies.csv)

Diese Tabellen wurden daher nicht als relevant für das Einpflegen in die ANTICOVIS Datenbank betrachtet.

## Zur Beantwortung der Fragestellung nicht erforderliche Quelldatentabellen des Covid 19-Datensatzes

Zur Beantwortung der [Fragestellungen]() folgende Tabellen des COVID-19 Datensatzes nicht erforderlich:

* [careplans.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/careplans.csv)
* [encounters.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/encounters.csv)
* [immunizations.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/immunizations.csv)
* [observations.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/observations.csv)
* [organizations.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/organizations.csv)
* [payer_transitions](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/payer_transitions.csv)
* [payers.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/payers.csv)
* [providers.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/providers.csv)
* [supplies.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/supplies.csv)

Diese Tabellen wurden daher ebenfalls nicht als relevant für das Einpflegen in die ANTICOVIS Datenbank betrachtet.

## In die ANTICOVIS-Datenbank zu ladende Tabellen aus Covid 19-Quelldatensatz

Entsprechend wurden folgende Tabellen zunächst als relevant und erforderlich für die Beantwortung der Fragestellung der [Fragestellung und Hypothesen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Fragestellung-und-Hypothesen) erachtet:

* [conditions.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/conditions.csv)
* [devices.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/devices.csv)
* [medications.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/medications.csv)
* [patients.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/patients.csv)
* [procedures.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/procedures.csv)

## Weitere Überlegungen zu in Quelldatenbank zu ladende Tabellen

Die folgenden Datentypen sind im Synthea Data Dictionary hinterlegt. Nach Sichtung der Werte der Attribute haben wir uns teilweise um Anpassung dieser Werte für unsere Datenbank entschieden. Unter Anderem umfassen diese:
* UUID -> Die Daten können auch als VARCHAR gelagert werden, da keine zusätzlichen Attribute für diese Spalte im Nachhinein ergänzt werden sollen.
* NUMERIC -> Das Synthea Data Dictionary diskriminiert nicht zwischen INTEGER oder z.B. FLOAT. Wir haben an entsprechenden Stellen spezifische Terme eingesetzt.
* STRING -> Ebenso differenziert das Synthea Data Dictionary nicht zwischen VARCHAR oder CHAR. Hierdurch können aber die Kosten des Prozesses gesenkt werden. So haben wir an entsprechenden Stellen Änderungen vorgenommen.
* UTC Date -> Dies entspricht der DATETIME, sodass wir diese hierdurch ersetzt haben.

Die einzelnen Änderungen sind für die jeweiligen Quelldatenbanktabellen einzeln aufgeführt:

* [Quelldatenbanktabelle conditions](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-conditions)
* [Quelldatenbanktabelle devices](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-devices)
* [Quelldatenbanktabelle medications](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-medications)
* [Quelldatenbanktabelle patients](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-patients)
* [Quelldatenbanktabelle procedures](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-procedures)

# ER-Modell der selektierten Quelltabellen

![ER-Modell spezialisiert](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/ER_Modell_selektierte_Quelldaten_v2.jpg)

# Begriffserklärung "primäre" Datenbank-Tabellen und "Staging"-Tabellen
Zur erfolgreichen Implementierung der Daten aus den o.g. selektierten Quelltabellen - im Folgenden "primäre" Datenbank-Tabellen genannt - werden im [ANTICOVIS-Skript](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Codes/source_covid19_ANTICOVIS_DB.ipynb) sogenannte "Staging"-Tabellen erzeugt, die sich an den "primären" Tabellen orientieren. Diese "Staging"-Tabellen werden in der ANTICOVIS-Datenbank angelegt, um eine Reduktion der Spalten der Ursprungstabellen vorab insoweit vorzunehmen, dass die resultierenden Staging-Tabellen nur die Spalten enthalten, die für die spätere Erzeugung von Dimensions- und Faktentabellen im ANTICOVIS-Datawarehouse (und somit auch die spätere Auswertung) relevant sind.

# "Staging"-Tabellen
Während zunächst über die im [Skript](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Codes/source_covid19_ANTICOVIS_DB.ipynb) aufgeführten "S" Staging-Tabellen ein "Befüllen" der späteren Dimensionstabellen ermöglicht wird, kann mittels den "SSS" Staging-Tabellen die Faktentabelle später "befüllt" werden. Tiefergehende Informationen zu den im ANTICOVIS-Projekt formulierten Dimensions- und Faktentabellen (sogenannte Mapping-Tabellen) sind [hier](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation) dargelegt. Der Aufbau der Dimensions-Mapping-Tabellen entspricht hierbei dem Aufbau der Staging-Tabellen.

# Implementierung der Quelldaten in die ANTICOVIS SQL-Quelldatenbank

Die Implementierung der Quelldaten erfolgte über ein Python Script unter Nutzung eines Google Colab Notebooks, eine Cloud-gehostete Version von Jupyter Notebook. Der Code zur Implementierung der Datenbank ist im ANTICOVIS Repository öffentlich als [SQL-Quelldatenbank-Skript](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Codes/source_covid19_ANTICOVIS_DB.ipynb) hinterlegt.