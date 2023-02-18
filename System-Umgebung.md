# 1. Datenverwaltung

## 1.1 Rohdaten

Die synthetischen Rohdaten für das Anticovis liegen im CSV Format vor. Sie sind frei zugänglich und wurden im Rahmen des ANTICOVIS Projekts in einem [Google Shared Drive](https://drive.google.com/drive/folders/1IvZ1BXfn_-s6OpOXp0Pn-_h6aTluPNLT?usp=share_link) hochgeladen. Die externen Tabellen, welche zu einem späteren Zeitpunkt für die Beantwortung der Forschungsfrage herangezogen werden, wurden ebenfalls im CSV Format erstellt und liegen im Google Drive vor (https://drive.google.com/drive/folders/0AB_dMgpVq8tnUk9PVA).
Informationen zur Struktur der Rohdaten ist in dem Kapitel [Erhobene Quelldaten und ER-Modell](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Erhobene-Quelldaten) hinterlegt. 

## 1.2 SQL Quelldatenbank

Die Rohdaten des Covid Datensatzeswurden mithilfe mithilfe eines [Google Collabaratory Skripts](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Codes/source_covid19_ANTICOVIS_DB.ipynb) in eine SQL Quelldatenbank (source_covid19_ANTICOVIS_DB.ipynb) importiert, die auf [Google Drive](https://drive.google.com/drive/shared-drives) abliegt. 

## 1.3 Data Warehouse 

Anschließend wurde ein Data Warehouse aufgesetzt, welches zur Analyse und Beantwortung der [Hypothesen und Forschungsfragen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Fragestellung-und-Hypothesen) dient. Hierzu wurde ein ETL Prozess erstellt, welcher in einem [Google Colaboratory Skript](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Codes/ETL_and_Implementing_DWH.ipynb) dokumentiert worden ist. Das erzeugte Data Warehouse wurde ebenfalls im zentralen [Google Drive](https://drive.google.com/drive/shared-drives) abgelegt. 

## 1.4 ER-Diagramm der Quelldaten und Star Schema des DWH 

Das ER-Diagramm zum Quelldatenmodell, sowie das Star Schema des Date Warehouse wurden mithilfe von Draw.io, einem Online-Diagramm- und Flussdiagramm-Tool, erstellt und im GitHub Repository unter [Darstellungen](https://github.com/Fuenfgeld/DMA2023TeamB/tree/main/Darstellungen) abgelegt. Ausführliche Beschreibungen zum Quelldatenmodell und Star-Schema finden sich im WIKI ([Erhobene Quelldaten und ER-Modell](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Erhobene-Quelldaten) und [Star Schema, externe Daten und Datentransformation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation)). 

# 2. Software 

## 2.1 Arbeitsumgebung und Versionierung 

Die gemeinsame Arbeitsumgebung für die Entwicklung und Versionierung der Codes erfolgte über das [GitHub](https://github.com/Fuenfgeld/DMA2023TeamB/tree/main/code)-System mithilfe von Branches und push und pull Requests über den GitHub Desktop Client. 

## 2.2 Entwicklungsumgebung

Als Entwicklungsumgebung diente [Google Colaboratory](https://colab.research.google.com/), eine Google Cloud Lösung. Im Rahmen der Google Cloud Lösungen werden sämtliche Serverstrukturen inklusive Hardware, sowie Back-up Lösungen zur Verfügung gestellt. 

## 2.3 Programmiersprachen, Pakete und unterstützende Software

Zum Zeitpunkt des Projekts wurde die Programmiersprache [Python](https://www.python.org/) in der Version 3.11.1 verwendet. 
Die genutzten Python-Pakete und die Python-Version sind in der nachfolgenden Tabelle gelistet: 

| Paket | Version |  Zweck |
| -- | -- | -- | 
| requests | 2.23.0 |  Importieren von Code außerhalb des Colabbook |
| sqlite3 | 2.6.0 | Datenbankinteraktion (z.B. Anbindung, Änderung, Operationen) |
| pandas | 1.3.5| Datenanalyse, Data Wrangling, Einlesen von CSV-Dateien |
| numpy | 1.19.5 | Datenverarbeitung außerhalb SQLite |
| google.colab | 1.0.0 | Zum Mounten von Google-Drive-Ordnern und Verzeichnissen |
| seaborn | 0.11.1 | Graphische Darstellung von Ergebnissen |
| matplotlib | 3.2.2 | Graphische Darstellung von Ergebnissen |
| sklearn | 0.22.2.post1 | Datenanalyse, Preprocessing, Machine Learning |
| graphviz | 0.10.1 | Darstellung von Decision Tree Learning Modellen |
| ipython-sql | 0.10.1 | Zur Ausführung von SQL Anfragen auf der Datenbank |
| SQLAlchemy  | 2.0.1 | SQL-Toolkit |
| petl  | 1.7.12 | Zur Exkraktion, Transformation und Laden von Daten |
| sys  | 3.7.0 | Zur Verfügungstellung von Informationen in Konstanten, Funktionen und Methoden über den Python-Interpreter|
| datetime  | 1.7.12 | Zur Manipulation von Zeiten und Daten |
| dmatplotlib.pyplot  | 3.1.2 | Zur Erstellung von Graphen |

Zudem wurde außerhalb von Python die folgende Software verwendet: 

| Software | Version |  Zweck |
| -- | -- | -- | 
| Drawio Desktop | 20.8.10 | Erstellung von ER-Diagrammen und Star Schema |
| Microsoft PowerPoint | 2019  | Darstellung des Projekts und Datenflussschemas |
| Microsoft Excel | 2019  | Zur Erstellung der externen Taballen |
| sqliteonline| 0.0.4 beta | Analyse von Datenbanken und SQL-Tabellen |
| GitHub Desktop Client | 3.1.5 | Lokale GitHub Version |

