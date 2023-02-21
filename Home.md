# **ANTICOVIS - Anticoagulation impact on COVID-19 disease severity**

## Einleitende Worte

**ANTICOVIS** ist ein Datenmanagement-Projekt im Rahmen des Zertifikatskurses [Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html), welcher als Modul in den berufsbegleitenden Masterstudiengang  [Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/) der Hochschule Mannheim in Kooperation mit dem [MIRACUM-Konsortium](https://www.medizininformatik-initiative.de/de/konsortien/miracum) und der [Graduate School Rhein Neckar](https://gsrn.de/) integriert ist.

**ANTICOVIS** basiert auf Patient:innendaten, die durch Synthea erzeugt wurden (Walonoski et al. 2017).

Dieses Wiki dient als Dokumentation der Datenverwaltung sowie des Projektverlaufes.

Das Projekt orientiert sich an der Data Roadmap nach Briney et al., welche 2015 im Buch "Data Management for Researchers" erstmals vorgestellt wurde. Sie beschreibt den Lebenszyklus der Daten, beginnend von der [Planung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Planung-und-Organisation) über [Datenverarbeitung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenverarbeitung) und [-auswertung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenauswertung), lässt dabei die zunehmend wichtiger werdenden Aspekte einer [Langzeitaufbewahrung und Nachnutzbarkeit](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Data-Sharing,-Access-und-Archivierung) nicht außer acht. Diese Elemente sind in unserem Wiki, wie nachfolgend diskutiert, nachvollziehbar dokumentiert.

![Data Roadmap](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/Data_Roadmap_Briney.png)

## Struktur und Inhalt des ANTICOVIS-Wikis:

Orientierend an der Data Roadmap nach Briney et al., ist das ANTICOVIS-Wiki für eine intuitive Einsicht von Sekundärnutzer:innen und Interessierten gemäß unseres Vorgehens im Rahmen des Moduls Datenmanagement und Archivierung aufgebaut:

1) [Initiationsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Initiation): Beschreibt unsere initiale interne Quelldatensichtung und darauf basierende Formulierung von Forschungsfrage bzw. Hypothesen.

2) [Planungs- und Organisationsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Planung-und-Organisation): Beinhaltet hochrelevante Überlegungen vor der eigentlichen Datenverarbeitung in Form dieses Datenmanagementplans, einer Datenschutzfolgeabschätzung sowie unsere Datenbankerstellung aus selektierten Synthea-Quelldaten.

3) [Datenverarbeitungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenverarbeitung): Diese umfasst den ETL-Prozess des ANTICOVIS-Projekts. Oben beschriebene Quelldaten werden exploriert und hinsichtlich ihrer Datenqualität analysiert. Es werden das Star-Schema sowie die Verwendung externer Daten (MED_Classification und COV_Grading), "Pseudonymisierung" sowie die Implementierung der Mapping-Tabellen in das ANTICOVIS Data Warehouse beschrieben.

4) [Datenauswertungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenauswertung): Überlegen zielführender Analysepfade und Exploration von Methoden, diese zu realisieren. Ebenfalls werden in unserem Wiki die hieraus resultierenden Ergebnisse beschrieben.

5) [Projektübersicht](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Projekt%C3%BCbersichten): Nach Abschluss der Phasen soll eine um- und zusammenfassende Übersicht des gesamten Prozesses (Datenflussdiagramm), unserer Codes (Übersicht GitHub Repository) sowie unserer benutzten Methoden (Systemumgebung) erstellt werden. Ferner sind hier zentrale Ausführungen zu Data Sharing, Access Management und Archivierung zu hinterlegen.

Nachfolgend sind die einzelnen Wiki-Abschnitte in Form eines verlinkten Inhaltsverzeichnisses zur Übersicht aufgeführt:

Die Struktur des Projekts ist im [Inhaltsverzeichnis](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Inhaltsverzeichnis) wiedergegeben.