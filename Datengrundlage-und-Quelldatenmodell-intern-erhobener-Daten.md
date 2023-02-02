# Einleitung

Das ANTICOVIS Projekt basiert auf synthetischden Patientendatensätzen, die durch den "[Synthea Patient Generator](https://github.com/synthetichealth/synthea)" generiert worden sind. 
Die Quell-Datensätze liegen im CSV Format vor und umfassen die Erkrankungen Allergie, Asthma, Mammakarzinom, Kolonkarzinom, COVID-19, Dermatitis, Lungenkarzinom und Metabolisches Syndrom. 

Für die Beantwortung der Hypothesen des ANTICOVIS Projekts wurde der [COVID-19 Datensatz](https://github.com/Fuenfgeld/DatamanagementAndArchiving/tree/main/SynteticPatientData) analysiert. 

# Struktur des COVID-19 csv Quelldatensatzes

| CSV-Datei  | Beschreibung |
| ------------- | ------------- |
| careplans.csv  | Patientenbezogene Daten über Behandlungspläne für Infektionskrankheiten  |
| conditions.csv  | Patientenbezogene Daten über Symptome und Diagnosen |
| devices.csv | Patientenbezogene Daten zu angewendeten Medizinprodukten |
| disease.csv | Patientenbezogene Daten zu Erkrankungsspezifikationen |
| encounters.csv | Patientenbezogene Falldaten |
| imaging_studies.csv | Patientenbezogene Metadaten zur bildgebenden Diagnostik |
| immunizations.csv | Patientenbezogene Daten über erhaltene Impfungen |
| medications.csv | Patientenbezogene Daten zur Medikation |
| observations.csv | Patientenbezogene Daten zu den klinischen Befunden, Vitalzeichen und Laborparameter |
| organizations.csv | Daten zu den Kliniken und Ambulanzen inklusive Standortdaten |
| patients.csv | Personenbezogene Patientendaten |
| payer_transitions.csv | Patientenbezogene Daten zum Versicherungsschutz |
| payers.csv | Daten zu Kostenträgerorganisationen |
| procedures.csv | Patientenbezogene Daten zu Prozeduren und Operationen |
| providers.csv | Daten zu Leistunsergbringern (Ärztedaten) |
| supplies.csv | Daten zu Materialien |

Die in der oberen Tabelle beschriebenen CSV Dateien existieren für jede Erkrankung, manche CSV Dateien enthalten jedoch keine Daten. Für den analysierten COVID-19 Datensatz sind in den folgenden CSV Dateien keinerlei Daten hinterlegt: 

* disease.csv
* imaging_studies.csv

# Implementierung einer Datenbank

Für die Implementierung der Datenbank wurde ein Google Colab Notebook, eine Cloud-gehostete Version von Jupyter Notizbuch, verwendet. 
Hierbei erfolgte der Import der csv Dateien des COVID-19 Datensatzes in eine SQLite-Datenbank über ein Python Script. 

## Quellcode

Der Code zur Implementierung der Datenbank wird unter [Anticovis Skript](https://github.com/Fuenfgeld/DMA2023TeamB/blob/3af44ccaa0785afd242b0d58715e633ffdd06e81/Kopie_von_ANTICOVIS.ipynb) dokumentiert. 



## ER-Modell der Quelldaten

Das ER-Modell der Quelldaten ist wie folgt aufgebaut:

![Quelldaten ER Modell](https://github.com/Fuenfgeld/DMA2023TeamB/blob/3af44ccaa0785afd242b0d58715e633ffdd06e81/ER%20Modell%20Quelldaten.jpg)