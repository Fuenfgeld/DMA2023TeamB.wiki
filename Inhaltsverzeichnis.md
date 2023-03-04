# Schnellzugriff auf phasenhafte Einteilung des ANTICOVIS-Projekts
**Das ANTICOVIS-Wiki ist für eine intuitive Einsicht von Sekundärnutzer:innen und Interessierten gemäß unseres Vorgehens im Rahmen des Moduls Datenmanagement und Archivierung aufgebaut:**

1) [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan)

2) [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung)

3) [Planungs- und Datenerhebungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Planung-und-Datenerhebung): Beschreibt unsere initiale interne Quelldatensichtung und darauf basierende Formulierung von Forschungsfrage bzw. Hypothesen.

4) [Quelldatenverarbeitungs- und Datenbankerstellungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenverarbeitung-und-Datenbankerstellung): Beinhaltet hochrelevante Überlegungen vor der eigentlichen Datenverarbeitung ergänzend zu dem oben aufgeführten Datenmangementplan und der Datenschutzfolgeabschätzung zu unserer Datenbankerstellung aus selektierten Synthea-Quelldaten.

5) [ETL-Prozess und Data Warehouse-Erstellung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/ETL-Prozess-und-Data-Warehouse-Erstellung): Diese umfasst den ETL-Prozess des ANTICOVIS-Projekts. Oben beschriebene Quelldaten werden exploriert und hinsichtlich ihrer Datenqualität analysiert. Es werden das Star-Schema sowie die Verwendung externer Daten (MED_Classification und COV_Grading), "Pseudonymisierung" sowie die Implementierung der Mapping-Tabellen in das ANTICOVIS Data Warehouse beschrieben.

6) [Datenauswertungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenauswertung): Überlegen zielführender Analysepfade und Exploration von Methoden, diese zu realisieren. Ebenfalls werden in unserem Wiki die hieraus resultierenden Ergebnisse beschrieben.

7) [Projektübersicht](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Projekt%C3%BCbersichten): Nach Abschluss der Phasen soll eine um- und zusammenfassende Übersicht des gesamten Prozesses (Datenflussdiagramm), unserer Codes (Übersicht GitHub Repository) sowie unserer benutzten Methoden (Systemumgebung) erstellt werden. Ferner sind hier zentrale Ausführungen zu Data Sharing, Access Management und Archivierung zu hinterlegen.

---

# Komplettes verlinktes Verzeichnis der ANTICOVIS-Wiki Inhalte

# [1. Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan)

# [2. Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung)

# [3. Planung und Datenerhebung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Planung-und-Datenerhebung)
## [3.1. Erhobene Quelldaten und ER-Modell](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Erhobene-Quelldaten)
### [3.1.1. Konfiguration Tabelle _careplans_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-careplans)
### [3.1.2. Konfiguration Tabelle _conditions_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-conditions)
### [3.1.3. Konfiguration Tabelle _disease_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-devices)
### [3.1.4. Konfiguration Tabelle _encounters_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters)
### [3.1.5. Konfiguration Tabelle _imaging_studies_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-imaging_studies)
### [3.1.6. Konfiguration Tabelle _immunizations_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-immunizations)
### [3.1.7. Konfiguration Tabelle _medications_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-medications)
### [3.1.8. Konfiguration Tabelle _observations_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-observations)
### [3.1.9. Konfiguration Tabelle _organizations_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-organizations)
### [3.1.10. Konfiguration Tabelle _patients_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients)
### [3.1.11. Konfiguration Tabelle _payer_transitions_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payer_transitions)
### [3.1.12. Konfiguration Tabelle _payers_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers)
### [3.1.13. Konfiguration Tabelle _procedures_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-procedures)
### [3.1.14. Konfiguration Tabelle _providers_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-providers)
### [3.1.15. Konfiguration Tabelle _supplies_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-supplies)
## [3.2. Fragestellung und Hypothesen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Fragestellung-und-Hypothesen)

# [4. Quelldatenverarbeitung und Datenbankerstellung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenverarbeitung-und-Datenbankerstellung)
## [4.1. SQL-Quelldatenbank und Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema)
### [4.1.1. Quelldatenbanktabelle conditions](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-conditions)
### [4.1.2. Quelldatenbanktabelle devices](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-devices)
### [4.1.3. Quelldatenbanktabelle medications](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-medications)
### [4.1.4. Quelldatenbanktabelle patients](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-patients)
### [4.1.5. Quelldatenbanktabelle procedures](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-procedures)

# [5. ETL-Prozess und Data Warehouse-Erstellung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/ETL-Prozess-und-Data-Warehouse-Erstellung)
## [5.1. ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/ETL-Prozess)
### [5.1.1. Präliminäre Datenexploration und Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Pr%C3%A4limin%C3%A4re-Datenexploration-und-Datenqualit%C3%A4t)
### [5.1.2. Star-Schema, externe Daten und Datentransformation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation)
#### [5.1.2.1. Mapping-Faktentabelle "F_ANTICOVIS"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Faktentabelle-%22F_ANTICOVIS%22)
#### [5.1.2.2. Mapping-Dimensionstabelle "d_patients"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_patients%22)
#### [5.1.2.3. Mapping-Dimensionstabelle "d_conditions"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)
#### [5.1.2.4. Mapping-Dimensionstabelle "d_devices"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)
#### [5.1.2.5. Mapping-Dimensionstabelle "d_medications"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)
#### [5.1.2.6. Mapping-Dimensionstabelle "d_procedures"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)
### [5.1.3. Implementation in ANTICOVIS Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Implementation-in-ANTICOVIS-Data-Warehouse)

# [6. Datenauswertung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenauswertung)
## [6.1. Datenanalyse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenanalyse)
## [6.2. Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Ergebnisse)

# [7. Projektübersichten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Projekt%C3%BCbersichten)
## [7.1. Übersicht GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/%C3%9Cbersicht-GitHub-Repository)
## [7.2. Visuelle Projektzusammenfassung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Visuelle-Projektzusammenfassung)
## [7.3. Systemumgebung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/System-Umgebung)
## [7.4. Data Sharing, Access und Archivierung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Data-Sharing,-Access-und-Archivierung)
