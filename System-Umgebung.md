1. Datenverwaltung

1.1 Rohdaten

Die synthetischen Rohdaten für das Anticovis liegen im CSV Format vor. Sie sind frei zugänglich und wurden sowohl im GitHub Repository [Daten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Daten), als auch in einem [Google Shared Drive](https://drive.google.com/drive/folders/1IvZ1BXfn_-s6OpOXp0Pn-_h6aTluPNLT?usp=share_link) hochgeladen. Die externen Tabellen, welche zu einem späteren Zeitpunkt für die Beantwortung der Forschungsfrage herangezogen werden, wurden ebenfalls im CSV Format erstellt und liegen im Google Drive vor (https://drive.google.com/drive/folders/0AB_dMgpVq8tnUk9PVA).
Informationen zur Struktur der Rohdaten ist dem Kapitel [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenmodell) hinterlegt. 

1.2 SQL Quelldatenbank

Die Rohdaten des Covid Datensatzes und die [Externen Tabellen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Externe-Tabellen) wurden mithilfe mithilfe eines Google Collabaratory [Skripts](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/code/Implementierung%20der%20SQL%20Quelldatenbank.ipynb) in eine [Datenbank](https://drive.google.com/drive/folders/0AB_dMgpVq8tnUk9PVA) (source_covid_test.db) importiert, die auf Google Drive abliegt. 

1.3 Data Warehouse 

Anschließend wurde ein Data Warehouse aufgesetzt, welches zur Analyse und Beantwortung der [Hypothesen und Forschungsfragen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Fragestellung---Hypothesen) dient. Hierzu wurde ein ETL Prozess erstellt, welcher in einem Google Collabarotory [Skript](https://github.com/Fuenfgeld/DMA2023TeamB/tree/main/code) dokumentiert worden ist. Das erzeugte Data Warehouse wurde ebenfalls im zentralen [Google Drive](https://drive.google.com/drive/folders/1QG3EW7N8Ir-8RtQYhe_avuQvTre14SHw) abgelegt. 


1.4 ER-Diagramm der Quelldaten und Star Schema des DWH 

Das ER-Diagramm zum Quelldatenmodell, sowie das Star Schema des Date Warehouse wurden im GitHub Repository unter [Darstellungen](https://github.com/Fuenfgeld/DMA2023TeamB/tree/main/Darstellungen) abgelegt. 

2. Verwendete Software 

2.1 Speicherort und Versionsverwaltung
Als zentraler Speicherort für das Arbeiten, Austauschen, Versionisieren und Anpassen von Skripten wurde der Ordner [Code](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) im GitHub Repository dieses Projektes benutzt. Alle Änderungen an den Skripten wurden in verschiedenen [Branches](https://github.com/Fuenfgeld/DMA2023TeamA/branches) realisiert, welche in das zentrale Repository mittels [Pull Requests](https://github.com/Fuenfgeld/DMA2023TeamA/pulls) geladen wurden.

2.2 Entwicklungsumgebung
Skripte wurden in der [Jupyter-Notebook](https://jupyter.org/)-like Anwendung [Google Colaboratory](https://colab.research.google.com/) in der Programmiersprache [Python](https://www.python.org/) geschrieben. Es wurde die [Google Colaboratory Version vom 12-Januar-2023](https://colab.research.google.com/notebooks/relnotes.ipynb) verwendet.

2.2.1 Google Cloud 
Da die [Skripte](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) in [Google Colaboratory](https://colab.research.google.com/) entwickelt wurden, war keine dedizierte Hardware oder kein dediziertes Hosting der Entwicklungsumgebung notwendig. Google stellt für das Ausführen und Entwickeln der Skripte eine Serverstruktur zur Verfügung.

2.3 Programmiersprachen und Pakete
Als Programmiersprache wurde ausschließlich [Python](https://www.python.org/) verwendet. 
Die genutzten Python-Pakete und die Python-Version, welche in den jeweiligen [Skripten](https://github.com/Fuenfgeld/DMA2023TeamA/tree/main/Code) genutzt wurden, finden Sie in den folgenden Abschnitten.



| Paket | Version | Zusätzliche Angaben | Zweck |
| -- | -- | -- | -- |
| Requests | 2.23.0 |   | Importieren von Code außerhalb des Colabbook |
| SQLite3 | 2.6.0 | SQLite-Version: 3.22.0 | Datenbank-Verbindung |
| Pandas | 1.1.5 |   | Datenverarbeitung außerhalb SQLite |
| Numpy | 1.19.5 |   | Datenverarbeitung außerhalb SQLite |
| Google.Colab | 0.0.1a2 |   | Google Drive-Verbindung |
| Seaborn | 0.11.1 |   | Graphische Darstellung von Ergebnissen |
| Matplotlib | 3.2.2 |   | Graphische Darstellung von Ergebnissen |
| Sklearn | 0.22.2.post1 |   | Datenanalyse, Preprocessing, Machine Learning |
| Graphviz | 0.10.1 |   | Darstellung von Decision Tree Learning Modellen |




2.3.1 Python Versionen
Skript	Python Version
[Setup_and_fill_Database.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/Setup_and_fill_Database.ipynb)	[Python 3.8.10](https://www.python.org/downloads/release/python-3810/)
[ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/ETL_Process.ipynb)	[Python 3.8.10](https://www.python.org/downloads/release/python-3810/)

2.3.2 Verwendete Python-Pakete und Versionen



Paket	Version	Verwendung
sqlite3	3.31.1	Datenbankinteraktion (z.B. Anbindung, Änderung, Operationen)
pandas	1.3.5	Datenanalyse, Data Wrangling, Einlesen von csv-Dateien
csv	-----	Inkorporiert in die Standard-Python-onboard-Bibliothek in [PEP 305](https://peps.python.org/pep-0305/)
Genutzt für das Handling von csv-Dateien
google.colab	1.0.0	Zum Mounten von Google-Drive-Ordnern und Verzeichnissen
Im Skript [ETL_Process.ipynb](https://github.com/Fuenfgeld/DMA2023TeamA/blob/bd97f762f2b732088502f529def3a189b0f6f5b2/Code/ETL_Process.ipynb) wurden folgende Pakete verwendet:

Paket	Version	Verwendung
sqlite3	3.31.1	Datenbankinteraktion (z.B. Anbindung, Änderung, Operationen)
pandas	1.3.5	Datenanalyse, Data Wrangling, Einlesen von csv-Dateien
google.colab	1.0.0	Zum Mounten von Google-Drive-Ordnern und Verzeichnissen


Software	Version	Verwendung
DB Browser for SQLite	3.12.2	Betrachten der erstellten Datenbanken
sqlite onboard Version 3.35.5.
sqliteonline 0.0.4 beta
Drawio Desktop 20.8.10
PowerPoint 2019