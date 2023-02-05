# Einleitung

Das ANTICOVIS Projekt basiert auf synthetischen Patient:innendatensätzen, die durch den "[Synthea Patient Generator](https://github.com/synthetichealth/synthea)" generiert worden sind. 
Die Quelldatensätze liegen im CSV Format vor und umfassen die Erkrankungen Allergie, Asthma, Mammakarzinom, Kolonkarzinom, COVID-19, Dermatitis, Lungenkarzinom und Metabolisches Syndrom. 

Für die Beantwortung der Hypothesen des ANTICOVIS Projekts wurde der [COVID-19 Datensatz](https://github.com/Fuenfgeld/DatamanagementAndArchiving/tree/main/SynteticPatientData) selektiert - alle internen Quelldateien der übrigen Erkrankungsentitäten waren für die weiteren Prozesse im Projekt nachrangig.

Die Struktur des COVID-19 Quelldatensatzes ist im Folgenden aufgeführt.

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

Die in der oberen Tabelle beschriebenen CSV Dateien existieren für jede Erkrankung, manche CSV Dateien enthalten jedoch keine Daten. Für den analysierten COVID-19 Datensatz sind in den folgenden CSV Dateien keinerlei Daten hinterlegt: 

* disease.csv
* imaging_studies.csv


# Implementierung einer Datenbank

Für die Implementierung der Datenbank wurde ein Google Colab Notebook, eine Cloud-gehostete Version von Jupyter Notizbuch, verwendet. 
Hierbei erfolgte der Import der CSV Dateien des COVID-19 Datensatzes in eine SQLite-Datenbank über ein Python Script. 

## Quellcode

Der Code zur Implementierung der Datenbank wird unter [Anticovis Skript](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/code/Implementierung%20der%20SQL%20Quelldatenbank.ipynb) dokumentiert. 



## ER-Modell der COVID-19 Quelldaten

Das ER-Modell der Quelldaten für COVID-19 ist wie folgt aufgebaut:

![Quelldaten ER Modell](https://github.com/Fuenfgeld/DMA2023TeamB/blob/3af44ccaa0785afd242b0d58715e633ffdd06e81/ER%20Modell%20Quelldaten.jpg)