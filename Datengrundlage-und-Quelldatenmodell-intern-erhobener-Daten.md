# Einleitung

Das ANTICOVIS Projekt basiert auf synthetischen Patient:innendatensätzen, die durch den "[Synthea Patient Generator](https://github.com/synthetichealth/synthea)" generiert worden sind. 
Die Quelldatensätze liegen im CSV Format vor und umfassen die Erkrankungen

* Allergie
* Asthma
* Mammakarzinom
* Kolonkarzinom
* COVID-19
* Dermatitis
* Lungenkarzinom
* Metabolisches Syndrom. 

Die Struktur des COVID-19 Quelldatensatzes ist im Folgenden aufgeführt. Basierend auf dem [CSV File Data Dictionary](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary) sind in diesem Wiki (bzw. auch in der untenstehenden Tabelle direkt verlinkt) die einzelnen Quelldatentabellen inkl. von Synthea angegebener Primär- und Fremdschlüsselbedingungen aufgeführt.


# Struktur des COVID-19 CSV Quelldatensatzes

| CSV-Datei  | Beschreibung |
| ------------- | ------------- |
| [careplans.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/careplans.csv)  | Patientenbezogene Daten über Behandlungspläne für Infektionskrankheiten  |
| [conditions.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/conditions.csv) | Patientenbezogene Daten über Symptome und Diagnosen |
| [devices.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/devices.csv) | Patientenbezogene Daten zu angewendeten Medizinprodukten |
| [disease.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/disease.csv) | Patientenbezogene Daten zu Erkrankungsspezifikationen |
| [encounters.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/encounters.csv) | Patientenbezogene Falldaten |
| [imaging_studies.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/imaging_studies.csv) | Patientenbezogene Metadaten zur bildgebenden Diagnostik |
| [immunizations.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/immunizations.csv) | Patientenbezogene Daten über erhaltene Impfungen |
| [medications.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/medications.csv) | Patientenbezogene Daten zur Medikation |
| [observations.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/observations.csv) | Patientenbezogene Daten zu den klinischen Befunden, Vitalzeichen und Laborparameter |
| [organizations.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/organizations.csv) | Daten zu den Kliniken und Ambulanzen inklusive Standortdaten |
| [patients.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/patients.csv) | Personenbezogene Patientendaten |
| [payer_transitions.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/payer_transitions.csv) | Patientenbezogene Daten zum Versicherungsschutz |
| [payers.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/payers.csv) | Daten zu Kostenträgerorganisationen |
| [procedures.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/procedures.csv) | Patientenbezogene Daten zu Prozeduren und Operationen |
| [providers.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/providers.csv) | Daten zu Leistungserbringern (Ärztedaten) |
| [supplies.csv](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/CSV_Data/supplies.csv) | Daten zu Materialien |

# Sichten der Quelldaten und relevanten Daten für Forschungsfragen
Aus den bereitgestellten CSV Quelldateien wurden mittels Visualisierung der Tabellen sowie Hinzunahme des von Synthea bereitgestellten [CSV File Data Dictionary](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary) die relevanten Daten zur Beantwortung der Forschungsfragen des Projekts identifiziert.
Für die Beantwortung der wissenschaftlichen Fragen ist zunächst eine Beschränkung auf das [COVID-19 Dataset](https://github.com/Fuenfgeld/DatamanagementAndArchiving/tree/main/SynteticPatientData) möglich.

Die in der oberen Tabelle beschriebenen CSV Dateien existieren für jede Erkrankung, manche CSV Dateien enthalten jedoch keine Daten. Für den COVID-19 Datensatz sind in den folgenden CSV Dateien keinerlei Daten hinterlegt:

* disease.csv
* imaging_studies.csv

Ferner sind zur Beantwortung der [Fragestellungen]() folgende Tabellen des COVID-19 Datensatzes nicht erforderlich:

* careplans.csv
* observations.csv
* organizations.csv
* payer_transitions.csv
* payers.csv
* providers.csv
* supplies.csv


# Implementierung einer Datenbank

Die Implementierung der Quelldaten erfolgte über ein Python Script unter Nutzung eines Google Colab Notebooks, eine Cloud-gehostete Version von Jupyter Notebook.

## Quellcode

Der Code zur Implementierung der Datenbank wird unter [Anticovis Skript](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/code/Implementierung%20der%20SQL%20Quelldatenbank.ipynb) dokumentiert. 



## ER-Modell der COVID-19 Quelldaten

Das ER-Modell der Quelldaten für COVID-19 ist wie folgt aufgebaut:

![Quelldaten ER Modell](https://github.com/Fuenfgeld/DMA2023TeamB/blob/3af44ccaa0785afd242b0d58715e633ffdd06e81/ER%20Modell%20Quelldaten.jpg)