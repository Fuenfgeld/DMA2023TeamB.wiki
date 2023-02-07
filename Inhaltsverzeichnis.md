# Einleitende Worte zu Struktur und Inhalt des ANTICOVIS-Wikis:
**Das ANTICOVIS-Wiki ist für eine intuitive Einsicht von Sekundärnutzer:innen und Interessierten gemäß unseres Vorgehens im Rahmen des Moduls Datenmanagement und Archivierung aufgebaut:**

_1) [Initiationsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Initiation):_
    Beschreibt unsere initiale interne Quelldatensichtung und darauf basierende Formulierung von Forschungsfrage bzw. Hypothesen.

_2) [Planungs- und Organisationsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Planung-und-Organisation):_
    Beinhaltet hochrelevante Überlegungen vor der eigentlichen Datenverarbeitung in Form dieses 
    Datenmanagementplans, einer Datenschutzfolgeabschätzung sowie unsere Datenbankerstellung 
    aus selektierten Synthea-Quelldaten.

_3) [Datenverarbeitungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenverarbeitung):_
    Diese umfasst den ETL-Prozess des ANTICOVIS-Projekts. Oben beschriebene Quelldaten 
    werden exploriert und hinsichtlich ihrer Datenqualität analysiert. Es wird das Star-Schema beschrieben sowie die Implementierung der Mapping-Tabellen in das ANTICOVIS Data Warehouse beschrieben.

_4) [Datenauswertungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenauswertung):_
    Überlegen zielführender Analysepfade und Exploration von Methoden, diese zu 
    realisieren. Ebenfalls werden in unserem Wiki die hieraus resultierenden Ergebnisse 
    beschrieben.

_5) [Projektübersicht](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Projekt%C3%BCbersichten):_
    Nach Abschluss der Phasen soll eine um- und zusammenfassende Übersicht des 
    gesamten Prozesses (Datenflussdiagramm), unserer Codes (Übersicht GitHub Repository) sowie 
    unserer benutzten Methoden (Systemumgebung) erstellt werden. Ferner sind hier zentrale 
    Ausführungen zu Data Sharing, Access Management und Archivierung zu hinterlegen.

Nachfolgend sind die einzelnen Wiki-Abschnitte in Form eines verlinkten Inhaltsverzeichnisses zur Übersicht aufgeführt:


# [1. Initiation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Initiation)
## [1.1. Erhobene Quelldaten und ER-Modell](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Erhobene-Quelldaten)
### [1.1.1. Konfiguration Tabelle _careplans_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-careplans)
### [1.1.2. Konfiguration Tabelle _conditions_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-conditions)
### [1.1.3. Konfiguration Tabelle _disease_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-devices)
### [1.1.4. Konfiguration Tabelle _encounters_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-encounters)
### [1.1.5. Konfiguration Tabelle _imaging_studies_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-imaging_studies)
### [1.1.6. Konfiguration Tabelle _immunizations_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-immunizations)
### [1.1.7. Konfiguration Tabelle _medications_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-medications)
### [1.1.8. Konfiguration Tabelle _observations_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-observations)
### [1.1.9. Konfiguration Tabelle _organizations_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-organizations)
### [1.1.10. Konfiguration Tabelle _patients_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-patients)
### [1.1.11. Konfiguration Tabelle _payer_transitions_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payer_transitions)
### [1.1.12. Konfiguration Tabelle _payers_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-payers)
### [1.1.13. Konfiguration Tabelle _procedures_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-procedures)
### [1.1.14. Konfiguration Tabelle _providers_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-providers)
### [1.1.15. Konfiguration Tabelle _supplies_](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-Tabelle-supplies)
## [1.2. Fragestellung und Hypothesen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Fragestellung-und-Hypothesen)

# [2. Planung und Organisation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Planung-und-Organisation)
## [2.1. Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan)
## [2.2. Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung)
## [2.3. SQL-Quelldatenbank und Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema)
### [2.3.1. Quelldatenbanktabelle conditions](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-conditions)
### [2.3.2. Quelldatenbanktabelle devices](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-devices)
### [2.3.3. Quelldatenbanktabelle encounters](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-encounters)
### [2.3.4. Quelldatenbanktabelle immunizations](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-immunizations)
### [2.3.5. Quelldatenbanktabelle medications](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-medications)
### [2.3.6. Quelldatenbanktabelle patients](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-patients)
### [2.3.7. Quelldatenbanktabelle procedures](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-procedures)
# [3. Datenverarbeitung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenverarbeitung)
## [3.1. ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/ETL-Prozess)
### [3.1.1. Präliminäre Datenexploration und Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Pr%C3%A4limin%C3%A4re-Datenexploration-und-Datenqualit%C3%A4t)
### [3.1.2. Star-Schema und Datentransformation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema-und-Datentransformation)
#### [3.1.2.1. Mapping-Faktentabelle "f_erkrankungsverlauf"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Faktentabelle-%22f_erkrankungsverlauf%22)
#### [3.1.2.2. Mapping-Dimensionstabelle "d_patients"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22D_patients%22)
#### [3.1.2.3. Mapping-Dimensionstabelle "d_conditions"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)
#### [3.1.2.4. Mapping-Dimensionstabelle "d_devices"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)
#### [3.1.2.5. Mapping-Dimensionstabelle "d_medications"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)
#### [3.1.2.6. Mapping-Dimensionstabelle "d_immunizations"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_immunizations%22)
#### [3.1.2.7. Mapping-Dimensionstabelle "d_encounters"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_encounters%22)
#### [3.1.2.8. Mapping-Dimensionstabelle "d_procedures"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)
### [3.1.3. Implementation in ANTICOVIS Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Implementation-in-ANTICOVIS-Data-Warehouse)

# [4. Datenauswertung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenauswertung)
## [4.1. Externe Informationen zu Klassifizierung und Graduierung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Externe-Informationen-zu-Klassifizierung-und-Graduierung)
## [4.2. Datenanalyse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenanalyse)
## [4.3. Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Ergebnisse)

# [5. Projektübersichten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Projekt%C3%BCbersichten)
## [5.1. Datenflussdiagramm](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenflussdiagramm)
## [5.2. Übersicht GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/%C3%9Cbersicht-GitHub-Repository)
## [5.3. Systemumgebung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/System-Umgebung)
## [5.4. Data Sharing, Access und Archivierung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Data-Sharing,-Access-und-Archivierung)
