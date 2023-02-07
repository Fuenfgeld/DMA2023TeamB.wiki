Die Implementierung der SQL-Quelldatenbank erfolgte mithilfe von Google Colaboratory. Im Zuge der SQL-Quelldatenbank Implementierung wurden die SQL-Tabellen gemäß den unter Kapitel [Datengrundlage und Quellmodell intern erhobener Daten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datengrundlage-und-Quelldatenmodell-intern-erhobener-Daten) dokumentierten Schemas erstellt und die synthetischen CSV Patientendaten des [COVID19-Datensatzes](https://github.com/Fuenfgeld/DMA2023TeamB/tree/main/CSV_Data) eingelesen. Der verwendete [Code](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/code/Implementierung%20der%20SQL%20Quelldatenbank.ipynb) wurde bei GitHub öffentlich dokumentiert und abgelegt. 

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
