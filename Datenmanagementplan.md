# Inhaltsverzeichnis

1. [Administrative Daten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#1-administrative-daten)
2. [Verantwortlichkeiten (Kontaktdaten)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#2-verantwortlichkeiten-kontaktdaten)
3. [Datenmanagement](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#3-datenmanagement)

    3.1. [Datenerhebung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan/_edit#31-datenerhebung)
    
    3.2. [Datenverarbeitung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan/_edit#32-datenverarbeitung)

    3.3. [Datenauswertung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan/_edit#33-datenauswertung-xxx-bearbeiten)

    3.4. [Datenspeicherung und Datenzugriff](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan/_edit#34-datenspeicherung-und-datenzugriff)

    3.5. [Datendokumentation und Metadaten erstellen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan/_edit#35-datendokumentation-und-metadaten-erstellen)

    3.6. [Data Sharing, Accessmanagement und Archivierung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan/_edit#36-data-sharing-accessmanagement-und-archivierung)



## 1. Administrative Daten 

| Administrative Daten  | Beschreibung |
| ------------- | ------------- |
| Projekt ID | WS22/23-TeamB  |
| Projektname  | [ANTICOVIS](https://github.com/Fuenfgeld/DMA2023TeamB)  |
| Projekttitel  | Anticoagulation impact on COVID-19 disease severity |
| Projektlaufzeit  | 01/2023 - 02/2023  |
| Forschungsförderung  | Eigenfinanzierung|
| Projektleitung / Modulleitung | Maximilian Fünfgeld|
| Studienleitung | TeamB |
| Zuständige Ethikkommission | N/A |

### Projektbeschreibung mit Datensatzbeschreibung
Das ANTICOVIS-Projekt werden synthetische Patient:innendaten retrospektiv analysiert. Eine genuine Neuerhebung von Daten erfolgt nicht. Durch die synthethische Natur der Datengrundlage ist weder eine Einwilligung von Patient:innen zur Teilnahme noch ein Ethikvotum erforderlich.
Folgende Hypothesen sollen untersucht werden:
> 1. Patient:innen mit Antikoagulation weisen im Vergleich zu nicht-antikoagulierten Patient:innen einen leichteren klinischen COVID-19-Erkrankungsverlauf auf.
> 2. Heparinderivate sind mit einem besseren klinischen COVID-19-Verlauf als andere Antikoagulantien assoziiert.
> 3. Patient:innen, die vor SARS-CoV2-Infektion geimpft wurden und Antikoagulation erhielten, wiesen einen besonders günstigen Erkrankungsverlauf im Vergleich zu Geimpften ohne Antikoagulation bzw. Ungeimpften auf.

Die Ergebnisse von ANTICOVIS können eine Grundlage für die fiktive Empfehlung einer prophylaktischen Antikoagulation von Patient:innen mit Risikokonstellation vor bzw. bei Diagnose einer SARS-CoV2-Infektion darstellen. Wenn durch diese Maßnahmen schwere Erkrankungsverläufe reduziert werden können, ist auch aus gesundheitswirtschaftlicher Perspektive ein Nutzen für die fiktive Allgemeinbevölkerung zu erwarten: Reduktion der Dauer stationärer Aufenthalte bzw. der therapeutischen Breite / Invasivität der Maßnahmen führt zu Kostenreduktion sowie erhöhter Kapazität dieser Ressourcen für das residuelle hierfür vorzusehende (ggf. auch zu "triagierende") Patient:innenkollektiv.
Beachte hierzu auch die [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung).

### Richtlinien für das Forschungsdatenmanagement

| Richtlinie | Beschreibung |
| ------------- | ------------- |
| Relevante Policies | keine  |
| Geplantes Publikationsdatum / Zeitraum der Datenpublikation  | 17.02.2023 |
| Geplante Kosten (z.B. für Datenmanagement (FAIRe Daten), Archivierung)  | keine |
| Datum der Erstellung/ Änderung DMP  | Version 1.2, 18.01.2023 |

## 2. Verantwortlichkeiten (Kontaktdaten)

| Name | Rolle | Kontaktdaten |
| ------------- | ------------- | ------------- |
| Geidel, Glenn | Arzt| Universitätsklinikum Hamburg-Eppendorf, Klinik und Poliklinik für Dermatologie und Venerologie, Martinistraße 52, 20246 Hamburg, [glenn.geidel@master-bids.de](glenn.geidel@master-bids.de)|
| Takoh, Jonathan | Arzt  | Asklepios Klinik Barmbek, Klinik für Allgemein- und Viszeralchirurgie, Rübenkamp 220, 22307 Hamburg, [jonathan.takoh@master-bids.de](jonathan.takoh@master-bids.de)|
| Viebrock, Anastasia | Consultant  | Capgemini Deutschland, Lübecker Straße 128, 22087 Hamburg, Deutschland, [anastasia.viebrock@master-bids.de](anastasia.viebrock@master-bids.de)  |
| n.a. | Datenmanager:in |  |
| n.a. | Externe Partner |  |


## 3. Datenmanagement

### 3.1. Datenerhebung

Die Datenbasis von ANTICOVIS ist vollständig synthetisch und wurde von [Synthea](https://github.com/synthetichealth/synthea) erzeugt.
Nährere Informationen zum Aufbau der synthetischen Daten sind [hier](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenmodell) zu finden.

****Beschreibung der zu erhebenden Forschungsdaten****

Es erfolgt die retrospektive Auswertung und Analyse fiktiver patient:innenbezogener klinischer Datenbestände mit Fokus auf den Variablen SARS-CoV2-Infektion, Behandlungsmaßnahmen sowie Medikation der Patient:innen. Im ANTICOVIS-Projekt wird zwischen internen und externen Daten unterschieden. Hintergrund ist, dass nach Sichtung der internen Synthea-Quelldaten zur Beantwortung der [Fragestellung und Hypothesen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Fragestellung-und-Hypothesen) eine Klassifizierung bzw. ein Grading von Elementen der Datenbank für eine hypothesenbeantwortende spätere Analyse erforderlich war. Als externe Daten bezeichnen wir in diesem Projekt solche Quelldaten, welche im Rahmen von Fachliteratur und wissenschaftlichem Kenntnisstand zu den internen Quelldaten von Synthea zugefügt wurden.
Die internen Synthea-Quelldaten können genauer im [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datengrundlage-und-Quelldatenmodell-intern-erhobener-Daten) bzw. einzelne Tabellen unter entsprechenden Konfigurationsseiten unseres Wikis eingesehen werden.
Externe Daten enthalten keine patient:innenspezifischen identifizierenden Merkmale und sind grundsätzlich basierend auf einer Einteilung von Medikamenten oder Impfstoffen in Klassen (siehe [immunizations_classification Tabelle](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-immunizations_classification-Tabelle) und [medication_classification Tabelle](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-medication_classification-Tabelle)) sowie einer Einteilung von Symptomen oder Prozeduren in Schweregrade einer COVID-Erkrankung 
(siehe [grading Tabelle](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Konfiguration-grading-Tabelle)). Grundlage und vernetzendes Element dieser Klassifikation und Graduierung sind einmalige und eindeutige SNOMED-CT Codes, welche in der internen Quelldatenbank verwendet werden.

Grundsätzlich fällt die Datenverarbeitung von Gesundheitsdaten unter DSGVO Art. 9 (Verarbeitung besonderer Kategorien personenbezogener Daten) bzw. §22 BDSG. Die Rechtmäßigkeit der Datenverarbeitung von Daten, die nicht zur besonderen Kategorie personenbezogener Daten gehören, ist über DSGVO Art. 6 (1) lit.e. begründet. Ferner werden die Grundrichtlinien der Verarbeitung und Speicherung personenbezogener Daten über DSGVO Art. 5 (1) lit.f festgehalten:

> „Personenbezogene Daten müssen in einer Weise verarbeitet werden, die eine angemessene Sicherheit der personenbezogenen Daten gewährleistet, einschließlich Schutz vor unbefugter oder unrechtmäßiger Verarbeitung und vor unbeabsichtigtem Verlust, unbeabsichtigter Zerstörung oder unbeabsichtigter Schädigung durch geeignete technische und organisatorische Maßnahmen („Integrität und Vertraulichkeit“)" (DSGVO Art. 5 (1) lit.f ).

Eine vorherige Einwilligung zur Studienteilnahme ist nicht erforderlich, da die Patient:innen inklusive des zugehörigen Datensatzes fiktiv erzeugt wurden - grundsätzlich wäre hierfür jedoch ein Ethik-Votum erforderlich, welches auch die Patient:inneninformation und Patient:inneneinwilligungserklärung zuvor unter Berücksichtigung eines detaillierten Fragenkataloges und Studienprotokolls des Forschungsvorhabens berücksichtigt. In den internen Quelldaten liegen Pseudonyme (Patient:innen Identifier) inklusive Klarnamen der fiktiven Patient:innen vor. Eine pseudonymisierte Auswertung solcher Daten ist gemäß Ethikkommission Hamburg nur nach vorheriger positivier Votierung gemäß [koordiniertem BO-Studienverfahren](https://www.aerztekammer-hamburg.org/sonstige_studien.html) zulässig.
Der hier nicht vorliegende Fall einer vorherigen Anonymisierung der internen Quelldaten wäre im Rahmen eines ["Wissenschaftlichen Falls"](https://www.aerztekammer-hamburg.org/wissenschaftlicher_fall.html) der Ethikkommission zur Beratung vor jeglicher Bearbeitung vorzulegen. Die Verarbeitung der Patient:innendaten in unserem Projekt erfolgt nach vorheriger Anonymisierung der bereits pseudonymisierten internen Quelldaten durch Ersatz der Patient:innenidentifier mittels Anonymisierungssoftware in einen zweiten Patient:innenidentifier, der keine weitere Rückverfolgung zu der einzelnen Patient:in in den internen Quelldaten erlaubt. Nachfolgend werden die anonymisierten Daten aus der Datenbank in unser Data Warehouse geladen. Bezüglich der externen Quelldaten ist keine Anonymisierung erfolderlich, da sie keine identifizierenden Merkmale, sondern lediglich allgemeine klassifizierende Elemente enthalten. Allgemein ist hinsichtlich der DSGVO zu konstatieren, dass die Auswertung der internen Quelldaten angesichts unserer drängenden medizinischen Fragestellung ebenfalls einem höheren öffentlichen Interesse dienen.

****Maßnahmen zur Datenbereinigung und Qualitätssicherung****

Zur Qualitätssicherung und Datenbereinigung wird der Datensatz auf Duplizität von Datensätzen und Vorhandensein leerer Datensätze geprüft. Eine Anonymisierung der Daten erfolgt über eine die Extraktion identifizierender Attribute im [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/ETL-Prozess) sowie nachfolgender Anonymisierung mittels Transformation (Cape_privacy Package; [Cape Privacy, Inc.](https://docs.capeprivacy.com/getting-started/)) Diese Anonymisierung ist nicht umkehrbar. Siehe hierzu auch die projektspezifische [Datenschutz-Folgeabschätzung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung). Eine Dokumentation und der Ausschluss unplausibler Datensätze wird unter [Präliminäre Datenexploration und Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Pr%C3%A4limin%C3%A4re-Datenexploration-und-Datenqualit%C3%A4t) erläutert.


### 3.2. Datenverarbeitung

Der Workflow der einzelnen Datenverarbeitungsschritte ist in der [visuellen Projektzusammenfassung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenflussdiagramm) im Wiki unseres ANTICOVIS-Projekts ersichtlich.
Die technischen Verarbeitungsschritte sind im ANTICOVIS-Wiki dokumentiert.

**Das ANTICOVIS-Wiki ist für eine intuitive Einsicht von Sekundärnutzer:innen und Interessierten gemäß unseres Vorgehens im Rahmen des Moduls Datenmanagement und Archivierung aufgebaut:**
_1) [Initiationsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Initiation):_
    Beschreibt unsere initiale interne Quelldatensichtung und darauf basierende Formulierung von Forschungsfrage bzw. Hypothesen.
_2) [Planungs- und Organisationsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Planung-und-Organisation):_
    Beinhaltet hochrelevante Überlegungen vor der eigentlichen Datenverarbeitung in Form dieses 
    Datenmanagementplans, einer Datenschutzfolgeabschätzung sowie unserer Datenbankerstellung 
    aus internen Quelldaten.
_3) [Datenverarbeitungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenverarbeitung):_
    Diese umfasst den ETL-Prozess des ANTICOVIS-Projekts. Oben beschriebene interne Quelldaten 
    wurden exploriert und hinsichtlich ihrer Datenqualität analysiert. Es wurde sich auf die für 
    unsere Hypothesenbeantwortung relevanten Quelldaten (COVID-19 Datensatz) sowie darin 
    entsprechende Tabellen konzentriert. Hierbei fiel zur Prozessbeschleunigung und für eine 
    effiziente Datenanalyse durch Verfassung eines Star-Schemas mit Faktentabelle auf, dass 
    externe Klassifizierungs- und Graduierungsdaten erforderlich waren. Diese wurden mittels 
    umfassender Literaturrecherche geneiert und sodann in unsere bestehende Datenbank geladen. 
    Es erfolgte die Datentransformation mit Laden der Daten in unser Data Warehouse.
_4) [Datenauswertungsphase](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenauswertung):_
    Wir überlegten uns zielführende Analysepfade und explorierten Methoden, diese zu 
    realisieren. Ebenfalls sind in unserem Wiki die hieraus resultierenden Ergebisse 
    beschrieben.
_5) [Projektübersicht](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Projekt%C3%BCbersichten):_
    Nach Abschluss der Phasen haben wir uns für eine um- und zusammenfassende Übersicht des 
    gesamten Prozesses (Datenflussdiagramm), unserer Codes (Übersicht GitHub Repository) sowie 
    unserer benutzten Methoden (Systemumgebung) entschieden. Ferner sind hier zentrale 
    Ausführungen zu Data Sharing, Access Management und Archivierung hinterlegt.

**Ferner bestanden unsere Schritte der Datenverarbeitung aus folgenden Schritten:**
* Laden der .csv-Quelldaten in eine SQLite3 Quelldatenbank (siehe [Datenbankerstellung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenbankerstellung)).

* Extraktion der Forschungsdaten aus der Datenbank (siehe [ETL_Prozess/Extraktion: Interne Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Extraktion:-Interne-Quelldaten)), damit einhergehend:

  * Anonymisierung der Daten (Details siehe obiger Link zur Extraktion von Daten sowie unsere [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung)).
  * [Integration externer Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Integration-externer-Quelldaten-und-Datenbank-Update).

* Transformation der Forschungsdaten (Details siehe [ETL_Prozess/Star-Shema und Datentransformation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema-und-Datentransformation)).

* Laden der Forschungsdaten in ein SQLite3-basiertes Data Warehouse (Details zum Mapping siehe [ETL_Prozess/Mapping-Tabellen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema-und-Datentransformation)).

### 3.3. Datenauswertung XXX Bearbeiten

****Deskriptive Analysen****

Forschungsfragen:

Die Beantwortung der Forschungsfragen folgte folgendem Schema:

SQL-Abfrage des Data Warehouse und Speicherung der Rückgabe in einem DataFrame (Pandas, SQLite3)
ggf. Preprocessing Schritte, Umwandeln von kategorialen Variablen in numerische Werte, Diskretisierung von kontinuierlichen Variablen (Sci-Kit Learn)
ggf. Machine Learning Algorithmen, statistische Auswertungen (Sci-Kit Learn)
Darstellung der Ergebnisse (Seaborn, Matplotlib)
Für die Datenauswertung eigens entwickelte Code-Abschnitte sind im [Google-Colabbook Masterfile](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/blob/main/IMECOS_master.ipynb) hinterlegt. Für die Auswertung genutzte Pakete sind unter [System-Umgebung/Versionsinformation](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/System-Umgebung#versionsinformation-zum-zeitpunkt-der-projekterstellung) aufgeführt.


**Kommentar Glenn: XXXXXeinfügenXXXXXX**


### 3.4. Datenspeicherung und Datenzugriff

****Allgemeines zur Datenspeicherung und zum Datenzugriff****

Die Speicherung der Daten erfolgt als einzelne *.CSV Tabellen, die innerhalb des Google-Drive in einem geteilten Ordner (Zugriff nur für die Studienleitung, s.o.) abgelegt werden.

**ERGÄNZEN IM VERLAUF XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX**


****Datenorganisation inklusive Versionierung****

Die Datenorganisation inklusive Versionierung ist in Form des **[ANTICOVIS-Mastercodes XXXNOCH EINFÜGENXXX]** und der [System-Umgebung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/System-Umgebung) klar organisiert und dokumentiert. Die Ordnerstruktur ist hierarchisch klar organisiert. Dateien sind eindeutig identifizierbar und versioniert. Die Daten werden aus den Formaten '.csv' über '.ipynb', '.py' und '.sql' generiert und als '*.db' im **[Öffentlichen ANTICOVIS-Ordner XXXNOCHEINFÜGENXXX]** aufbewahrt und verfügbar gemacht.

****Datenerhaltung (inkl. Speicherung und Backup)****

Datenerhaltung inkl. Speicherung und Backup werden während der Projektlaufzeit durch den Projektleiter in Kooperation mit dem HLZ sichergestellt. Das Backup erfolgt einmal wöchentlich.

****Zugriffssicherheit****

Die Quelldaten sind nur für Teilnehmende des berufsbegleitenden Masterstudiengangs [Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/) der Hochschule Mannheim bzw. Teilnehmende des Zertifikatskurses [Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html) auf Google-Drive zugänglich.
Weitere technische oder organisatorische Schutzmaßnahmen erfolgen aufgrund der fiktiven Natur der Daten Nicht. Die Verarbeitung der Daten erfolgt innerhalb der Systemlandschaft von Google (Colab). Ein Transfer erfolgt nicht. Eine Verschlüsselung erfolgt nicht.


### 3.5. Datendokumentation und Metadaten erstellen 

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die Datawarehouse-Datensätze, die Transformation sowie der Ergebnisse wird in einem [GitHub Repository](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung) zur Verfügung gestellt. Alle Codes werden außerdem als Archiv in Google-Drive gespeichert. Auswertungen und Berechnungen auf Grundlage der Daten bleiben als Ausgabe im Google Colab-Book einsehbar. Ebenfalls werden erzeugte Grafiken bzw. wissenschaftliche Datenauswertungen im Google-Drive-Ordner des ANTICOVIS-Projekts gespeichert. Eine genaue technische Dokumentation der Datenbearbeitung bzw. des Datenflusses im Rahmen des Projekts sowie Dokumentation der Forschungsdatenauswertung erfolgt im [Wiki des ANTICOVIS-Repositoriums](https://github.com/Fuenfgeld/DMA2023TeamB/wiki) über Schlagwörter nach fachspezifischen Thesauri.
Eine Dokumentationsübersicht ist im [Wiki-Inhaltsverzeichnis von ANTICOVIS](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Inhaltsverzeichnis) ersichtlich.


Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:

**XXXXXXXXXXXXNOCH EINFÜGEN IM VERLAUFXXXXXXXXXXXXXXXXXXXXXX**

**Auflistung aller generierten relevanten Data-Warehouse-Datensätze**

**Auflistung aller relevanten Programme**

**Auflistung aller relevanten Methoden**

**Auflistung der Ergebnisdateien**

**Metadaten werden in einem XML Schema zur Verfügung gestellt.**

**Visuelle Zusammenfasssung von ANTICOVIS (Daten- und Arbeitsfluss)**


### 3.6. Data Sharing, Accessmanagement und Archivierung

****Publikation, Verfügbarmachung der Daten****

Alle Daten werden verfügbar gemacht. Es bestehen unterschiedliche Zugriffslevel für unterschiedlich "sensitive" Datenebenen. So lasssen sich die noch patientenidentifizierende Merkmale enthaltenden Quelldaten in die höchste "sensitive" Datenebene einstufen. Diese sind ausschließlich den Projektbeteiligten zugänglich. Beim Projektteam (siehe auch Kontaktdaten oben) kann Zugang zu diesen Daten beantragt werden.
Ferner wurde von letzterer die nieder-"sensitive" Datenebene bereits anonymisierter bzw. irreversibel pseudonymisierter Daten differenziert. Daten dieser Ebene sind öffentlich zugänglich und im Rahmen einer Datenbankdatei [XXX] in einem öffentlichen Google Drive Ordner abgelegt.
Die Verfügbarmachung und Bereitstellung de Daten erfolgt über das öffentliche GitHub-Repositorium [Fuenfgeld/DMA2023TeamB](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung).

Lizenztyp: Apache License 2.0

Urheberrechte: synthetichealth/Synthea


****Langzeitarchivierung****

Genauere Erläuterungen zur Eignung dieses GitHub-Repositoriums zur (Langzeit-) Archivierung der Daten gemäß allgemein gültiger Standards findet sich in unserer FAIR-basierten Beschreibung des [ANTICOVIS-Archivierungskonzepts](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Data-Sharing,-Access-und-Archivierung).