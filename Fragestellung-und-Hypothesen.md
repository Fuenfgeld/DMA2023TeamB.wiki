# **ANTICOVIS - Anticoagulation impact on COVID-19 disease severity**

## **Hintergrund**
**ANTICOVIS** ist ein Datenmanagement-Projekt im Rahmen des Zertifikatskurses "Datenmanagement und Archivierung". Es basiert auf Patient:innendaten, die durch Synthea erzeugt wurden (Walonoski et al. 2017).

Nach initialer Sichtung der Quelldaten erfolgte die Evaluation klinischer Fragestellungen.

Vor dem Hintergrund der pandemischen SARS-CoV2-Situation konnte in Untersuchungen anderer Forschungsgruppen nachgewiesen werden, dass eine SARS-CoV2-Infektion als biopathologische Grundlage das Phänomen der Immunthrombose aufweist:
Immunthrombose beschreibt einen in Gefäßen ablaufenden krankhaften Prozess in Form eines Zusammenspiels von Thrombosierung sowie Entzündung. Hierbei scheinen sich beteiligte Immunzellen, interzelluläre inflammatorische Signalmoleküle wie auch gerinnungsspezifische Faktoren gegenseitig zu beeinflussen und zu potenzieren. Das Resultat dieser COVID-19-induzierten Koagulopathie kann ein schwerer Krankheitsverlauf, z.B. in Form von thromboembolischen pulmonalen Komplikationen und in letzter Instanz auch der Notwendigkeit einer Behandlung an Herz-Lungen-Maschine sein.

Da in den Quelldatensätzen aller zur Verfügung gestellten Krankheitscluster Daten zu COVID 19-Infektionsstatus inkl. Zeitraumangabe der Infektion, theapeutische Maßnahmen unterschiedlicher Invasivität sowie Informationen zu Medikationsstatus inklusive Antikoagulation enthalten waren, wurden für das **ANTICOVIS**-Projekt folgende Hypothesen formuliert:

**1. Patient:innen mit Antikoagulation weisen im Vergleich zu nicht-antikoagulierten Patient:innen einen leichteren klinischen COVID-19-Erkrankungsverlauf auf.**

**2. Heparinderivate sind mit einem besseren klinischen COVID-19-Verlauf als andere Antikoagulantien assoziiert.**

**3. Patient:innen, die vor SARS-CoV2-Infektion geimpft wurden und Antikoagulation erhielten, wiesen einen besonders günstigen Erkrankungsverlauf im Vergleich zu Geimpften ohne Antikoagulation bzw. Ungeimpften auf.**

Die Entwicklung des Projekts kann in diesem Wiki und im [**ANTICOVIS**-Master] File nachvollzogen werden. Die Ergebnisse sind unter [Forschungsergebnisse] abrufbar.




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

