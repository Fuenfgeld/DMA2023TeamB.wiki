# Inhaltsverzeichnis

1. [Administrative Daten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#1-administrative-daten)
2. [Verantwortlichkeiten (Kontaktdaten)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#2-verantwortlichkeiten-kontaktdaten)
3. [Datenmanagement](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#3-datenmanagement)

    3.1. [Datenerhebung (Daten generieren und bearbeiten)](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#31-datenerhebung-daten-generieren-und-bearbeiten)

    3.2. [Datenspeicherung und Datenzugriff](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#32-datenspeicherung-und-datenzugriff)

    3.3. [Datendokumentation und Metadaten erstellen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#33-datendokumentation-und-metadaten-erstellen)

    3.4. [Data Sharing](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenmanagementplan#34-data-sharing)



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
Beachte hierzu auch die **[Datenschutzfolgeabschätzung]**.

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
| Viebrock, Anastasia | Consultant  | **tbd  **|
| n.a. | Datenmanager:in |  |
| n.a. | Externe Partner |  |


## 3. Datenmanagement

### 3.1 Datenerhebung (Daten generieren und bearbeiten)

Die Datenbasis von ANTICOVIS ist vollständig synthetisch und wurde von [Synthea](https://github.com/synthetichealth/synthea) erzeugt.
Nährere Informationen zum Aufbau der synthetischen Daten sind [hier](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenmodell) zu finden.

****Beschreibung der zu erhebenden Forschungsdaten****

Es erfolgt die retrospektive Auswertung und Analyse fiktiver patient:innenbezogener klinischer Datenbestände mit Fokus auf den Variablen SARS-CoV2-Infektion, Behandlungsmaßnahmen sowie Medikation der Patient:innen. Die erhobenen Daten können unter den **Tabellen-Informationen des Quelldatenmodells** eingesehen werden. Eine genaue Dokumentation hierzu findet sich auf den Seiten dieses [Wiki/Quelldatenmodells](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenmodell).

Grundsätzlich fällt die Datenverarbeitung von Gesundheitsdaten unter DSGVO Art. 9 (Verarbeitung besonderer Kategorien personenbezogener Daten) bzw. §22 BDSG. Die Rechtmäßigkeit der Datenverarbeitung von Daten, die nicht zur besonderen Kategorie personenbezogener Daten gehören, ist über DSGVO Art. 6 (1) lit.e. begründet. Ferner werden die Grundrichtlinien der Verarbeitung und Speicherung personenbezogener Daten über DSGVO Art. 5 (1) lit.f festgehalten:
> „Personenbezogene Daten müssen in einer Weise verarbeitet werden, die eine angemessene Sicherheit der personenbezogenen Daten gewährleistet, einschließlich Schutz vor unbefugter oder unrechtmäßiger Verarbeitung und vor unbeabsichtigtem Verlust, unbeabsichtigter Zerstörung oder unbeabsichtigter Schädigung durch geeignete technische und organisatorische Maßnahmen („Integrität und Vertraulichkeit“)" (DSGVO Art. 5 (1) lit.f ).

Eine vorherige Einwilligung zur Studienteilnahme ist nicht erforderlich, da die Patient:innen inklusive des zugehörigen Datensatzes fiktiv erzeugt wurden, eine Verarbeitung der Patient:innendaten nach vorheriger Anonymisierung erfolgt und die Auswertungen einem höheren öffentlichen Interesse dienen.

****Maßnahmen zur Datenbereinigung und Qualitätssicherung****

Da es sich um synthetische Daten handelt, ist eine umfassende Datenbereinigung nicht erforderlich. Zur Qualitätssicherung wird der Datensatz auf Duplizität von Datensätzen und Vorhandensein leerer Datensätze geprüft. Eine Anonymisierung der Daten erfolgt über eine die Extraktion identifizierender Attribute im **ETL-Prozess** sowie nachfolgender zusätzlicher Pseudonymisierung mittels Transformation (Cape_privacy Package; [Cape Privacy, Inc.](https://docs.capeprivacy.com/getting-started/)) Diese Pseudonymisierung ist nicht umkehrbar. Siehe hierzu auch die projektspezifische **Datenschutz-Folgeabschätzung**. Eine Dokumentation und der Ausschluss unplausibler Datensätze wird unter [Datenqualität und Bereinigung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenqualit%C3%A4t-und-Bereinigung) näher erläutert.


****Datenverarbeitung****

Der Workflow der einzelnen Datenverarbeitungsschritte ist in der [visuellen Projektzusammenfassung](https://github.com/Fuenfgeld/DMA2023TeamB) von ANTICOVIS ersichtlich.
Die technischen Verarbeitungsschritte sind im ANTICOVIS-Wiki dokumentiert. Im Einzelnen beinhalten diese:

**[# EINZUFÜGEN]**



### 3.2 Datenspeicherung und Datenzugriff

****A. Datenorganisation inklusive Versionierung****

Die Ordnerstruktur ist hierarchisch klar organisiert.
Dateien sind eindeutig identifiziebar und versioniert gemäß der Namenskonvention:
<Projektname>_<Datensatzname>_ID_Version

Die Daten werden mit den Formaten xy,generiert, xy aufbewahrt und xy verfügbar gemacht.

****B. Datenerhaltung (inkl. Speicherung und Backup)****

Speicherung und Backup werden während der Projektlaufzeit durch den Studienleiter/Projektleiter in Kooperation mit dem HLZ sichergestellt.
Das Backup erfolgt 1mal wöchentlich.

****C. Zugriffssicherheit****

Technische und organisatorische Schutzmaßnahmen der Daten (Verschlüsselung, Passwortschutz, Firewall, …), auch während des Transfers
Beschreibung des Rechtemanagements (Beratung IT?)

### 3.3 Datendokumentation und Metadaten erstellen 

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und gespeichert in… in Zusammenarbeit mit …
Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy
Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
Auflistung aller generierten relevanten (Roh-) Datensätze 
Auflistung aller relevanten Methoden, Programme, log-files
Auflistung der Ergebnisdateien
Metadaten werden in einem XML Schema zur Verfügung gestellt.

### 3.4 Data Sharing

****Publikation, Verfügbarmachung der Daten****

Alle Daten werden verfügbar gemacht. Es bestehen unterschiedliche Zugriffslevel für unterschiedlich "sensitive" Datenebenen. So lasssen sich die noch patientenidentifizierende Merkmale enthaltenden Quelldaten in die höchste "sensitive" Datenebene einstufen. Diese sind ausschließlich den Projektbeteiligten zugänglich. Beim Projektteam (siehe auch Kontaktdaten oben) kann Zugang zu diesen Daten beantragt werden.
Ferner wurde von letzterer die nieder-"sensitive" Datenebene bereits anonymisierter bzw. irreversibel pseudonymisierter Daten differenziert. Daten dieser Ebene sind öffentlich zugänglich und im Rahmen einer Datenbankdatei [XXX] in einem öffentlichen Google Drive Ordner abgelegt.
Die Verfügbarmachung und Bereitstellung de Daten erfolgt über das öffentliche GitHub-Repositorium [Fuenfgeld/DMA2023TeamB](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung).

**Lizenztyp: Creative Commons CC BY Lizenz.**

**Urheberrechte: ?**


****Langzeitarchivierung****

Genauere Erläuterungen zur Eignung dieses GitHub-Repositoriums zur (Langzeit-) Archivierung der Daten gemäß allgemein gültiger Standards findet sich in unserer FAIR-basierten Beschreibung des [ANTICOVIS-Archivierungskonzepts](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Archivierung).



