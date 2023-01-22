# Einleitung

Das ANTICOVIS Projekt basiert auf synthetischden Patientendatensätzen, die durch den "[Synthea Patient Generator](https://github.com/synthetichealth/synthea)" generiert worden sind. 
Die Quell-Datensätze liegen im CSV Format vor und umfassen die Erkrankungen Allergie, Asthma, Mammakarzinom, Kolonkarzinom, COVID-19, Dermatitis, Lungenkarzinom und Metabolisches Syndrom. 

Für die Beantwortung der Hypothesen des ANTICOVIS Projekts wurde der [COVID-19](Kommmentar Anastasia: muss noch verlinkt werden) Datensatz analysiert. 

# Struktur des COVID-19 csv Quelldatensatzes

| CSV-Datei  | Beschreibung |
| ------------- | ------------- |
| careplans.csv  | Patientenbezogene Daten über Behandlungspläne für Infektionskrankheiten  |
| conditions.csv  | Patientenbezogene Daten über Symptome und Diagnosen |
| devices.csv | Patientenbezogene Daten über angewendete Medizinprodukte |
| disease.csv | Kommentar Anastasia: Dieses File ist bei mir leer, bei euch auch? |
| encounters.csv | Patientenbezogene Falldaten |
| imaging_studies.csv | Kommentar Anastasia: Dieses File ist bei mir leer, bei euch auch? |
| immunizations.csv | Patientenbezogene Daten über erhaltene Impfungen |
| medications.csv | Patientenbezogene Daten zur Medikation |
| observations.csv | Patientenbezogene Daten zu den klinischen Befunden, Vitalzeichen und Laborparameter |
| organizations.csv | Daten zu den Kliniken und Ambulanzen inklusive Standortdaten |
| patients.csv | Personenbezogene Patientendaten |
| payer_transitions.csv | Patientenbezogene Daten zum Versicherungsschutz |
| payers.csv | Daten der Kostenträgerorganisation |
| procedures.csv | Patientenbezogene Daten zu Prozeduren und Operationen |
| providers.csv | Daten zu Leistunsergbringern (Ärztedaten) |
| supplies.csv |Kommentar Anastasia: Dieses File ist bei mir leer, bei euch auch? |

Die in der oberen Tabelle beschriebenen CSV Dateien existieren für jede Erkrankung, manche CSV Dateien enthalten jedoch keine Daten. Für den analysierten COVID-19 Datensatz sind in den folgenden CSV Dateien keinerlei Daten hinterlegt: 

* disease.csv
* imaging_studies.csv

# Implementierung einer Datenbank

Für die Implementierung der Datenbank wurde ein Google Colab Notebook, eine Cloud-gehostete Version von Jupyter Notizbuch, verwendet. 
Hierbei erfolgte der Import der csv Dateien des COVID-19 Datensatzes in eine SQLite-Datenbank über ein Python Script. 

## Quellcode

Der Code zur Implementierung der Datenbank wird unter (hier Link einfügen) dokumentiert. 



## ER-Modell der Quelldaten: 

![Quelldaten ER Modell](https://github.com/Fuenfgeld/DMA2023TeamB/blob/3af44ccaa0785afd242b0d58715e633ffdd06e81/ER%20Modell%20Quelldaten.jpg)