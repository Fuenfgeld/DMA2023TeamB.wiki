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

# Struktur des COVID-19 CSV Quelldatensatzes

Die Struktur des COVID-19 Quelldatensatzes ist im Folgenden aufgeführt.
Es werden Patient:innen gelistet, denen Fälle (Encounter) mit jewweiligen Symptomen, Medikation und Prozeduren zugeordnet werden können. Zudem existiert eine mit Patient:innen verlinkte Auflistung der jeweiligen Versicherer, die einen bestimmten Betrag der entstandenen Kosten übernehmen. Items, die in einem Fall Anwendung finden, haben eine Preiszuweisung. Zudem existieren Daten zu Leistungserbringern (Ärzt:innendaten) in der Tabelle "Providers".

In der untenstehenden Tabelle ist eine Übersicht der Quelldatentabellen pro Erkrankung mit Verlinkung zu der in unserem Wiki einzeln aufgeführten Tabellen dargestellt.
Die einzelnen Tabellen werden basierend auf dem von Synthea bereitgestellten [CSV File Data Dictionary](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary) gelistet. Wir haben die im Synthea Data Dictionary gemachten Angaben mit dem Quelldatensatz verglichen und Diskordanzen entsprechend erläutert.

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


## ER-Modell der Quelldaten

Das ER-Modell aller Quelldaten von Synthea ist im Folgenden aufgelistet:

![ER-Modell](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/ER_Modell_alle_Quelldaten.jpg)

# Sichtung Quelldaten zur Generierung von Forschungsfragen

Alle bereitgestellten CSV Dateien wurden gesichtet und darauf aufbauend wurden Hypothesen für den Datensatz der Covid19-Erkrankung generiert. Diese sind im Kapitel [Fragestellung und Hypothesen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Fragestellung-und-Hypothesen) aufgeführt.
Weitere Informationen zur Erstellung der Quelldatenbank auf Basis der Sichtung der Quelldaten sind im Kapitel [SQL-Datenbank und Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema) aufgeführt.

Bei Sichtung der Quelldaten und Vergleich mit dem Synthea Data Dictionary ist aufgefallen:
* Einige Tabellen haben keine Primärschlüssel, sondern nur Fremdschlüssel.
* Im Data Dictionary sind Tabellen aufgeführt, die nicht Element der Datenbank sind: Claims, Claims Transactions, Allergies.
* Die Tabelle Disease ist nicht im Data Dictionary aufgeführt, obwohl diese im Covid19-Datensatz besteht.
* Die Datentypen UIID, Numeric, String und UTC Date sind im Data Dictionary aufgeführt. Diese könnten für die Quelldatenbank adaptiert werden.