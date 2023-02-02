# Datenschutzfolgeabschätzung des ANTICOVIS-Projekts

## Kurzbeschreibung des Projektes (Zweckbestimmung)
ANTICOVIS ist ein Datenmanagement-Projekt im Rahmen des Zertifikatskurses [Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html), welcher als Modul in den berufsbegleitenden Masterstudiengang [Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/) der Hochschule Mannheim in Kooperation mit dem [MIRACUM-Konsortium](https://www.medizininformatik-initiative.de/de/konsortien/miracum) und der [Graduate School Rhein Neckar](https://gsrn.de/) integriert ist.

ANTICOVIS basiert auf Patient:innendaten, die durch Synthea erzeugt wurden uns als interne Quelldaten in eine Datenbank geladen werden. Zudem werden externe Quelldaten verwendet, die für sich gesehen bis zur Verlinkung mit internen Quelldaten keinen patient:innenidentifizieren oder datenschutzrechlichen Aspekten unterliegen. Demnach ist es umso bedeutender datenschutzrechtliche Vorkehrungen hinsichtlich der internen Quelldaten vor Verlinkung mit externen Quelldaten zu beachten.
Grundsätzlich dient das ANTICOVIS Projekt dem Zweck des Erlernens von Datenmanagement- und technischen Fähigkeiten im Bereich medizinscher Datenverarbeitung auf Basis der oben genannten wissenschaftlichen Fragestellung zur COVID-19-Erkrankung.

### Analyse der Zweckbindung basierend auf [Artikel 5 EU-DSGVO: Grundsätze für die Verarbeitung personenbezogener Daten](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-5/)

Gemäß [Abs. 1b](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-5/) besteht beim ANTICOVIS-Projekt ein zweckgebundenes öffentliches Interesse der wissenschaftlichen Fragestellung. Dieses gilt insbesondere soweit, dass ferner  [Artikel 89 EU-DSGVO Abs. 2.](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-89/) Anwendung findet, welcher AUsnahmen von den Rechten gemäß der Artikel [15](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-15/), [16](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-16/), [18](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-18/) und [21](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-21/) EU-DSGVO erlaubt. Ungeachtet dessen werden mittels strenger Pseudonymisierung bzw. Anonymisierung vor Laden in ein Data Warehouse personenbezogene Daten mit großer Sorgfalt und nur zweckgebunden verwendet.

## einschließlich der von dem Verantwortlichen verfolgten berechtigten Interessen- z. B. Prüfung der Regelbeispiele des Art. 35 Abs. 3 DS-GVO

a) Dient die Verarbeitung der Bewertung konkreter Persönlichkeitsaspekte zur Vorbereitung von Entscheidungen, die natürliche Personen erheblich beeinträchtigen können? (Bejahendenfalls: DSFA notwendig.)

-->nicht zutreffend
b) Werden umfangreich personenbezogene Daten verarbeitet, aus denen sich die rassische oder ethnische Herkunft, politische Meinungen, religiöse oder weltanschauliche Überzeugungen, Gewerkschaftszugehörig­keiten, genetische Informationen oder biometrische Daten zur eindeutigen Identifizierung einer natürlichen Person, Gesundheitsdaten oder Daten zum Sexualleben oder sexuellen Orientierung, strafrechtliche Verurteilungen, Straftaten oder damit zusammenhängende Sicherungs­maßregeln ergeben? (Bejahendenfalls: DSFA notwendig.)

-->zutreffend

## Personenbezogene Daten
### Welche Personenbezogene Daten werden erfasst?
Die Inhalte der Patientenbezogenen Daten sind in den Tabellen unter [Quelldatenmodell] aufgeführt. Exemplarisch sind hier Patientendaten zu Name, Geburtsdatum, Adresse, Krankenversicherung sowie Gesundheitsdaten und ethnische Daten enthalten. Nicht enthalten sind Passwörter, Religionszugehörigkeit, Partei- und Gewerkschaftszugehörigkeit, Daten aus dem Sexualleben oder Straffälligkeiten.

### Gibt es eine Anonymisierung/ Pseudonymisierung/ Verschlüsselung der Daten?
Im Extraktionsschritt des [ETL-Prozess] erfolgt zunächst eine weitgehende Anonymisierung der synthetischen Daten, da unmittelbar identifizierende Attribute wie Name, Adresse etc. nicht aus der Quelldatenbank extrahiert werden. Die PATIENT_Id (vgl. [Quelldatenmodell] wird im Transformationsschritt mithilfe des cape_privacy Packages ([Cape Privacy, Inc.](https://docs.capeprivacy.com/)) pseudonymisiert. Die Pseudonymisierung ist nicht umkehrbar.

Das zum Abschluss des ETL-Prozess erzeugte Data Warehouse enthält noch demografische Patientendaten wie Geschlecht, Ethnie und Geburtsdatum. Da keine näheren Angaben zur Stichprobe der Patienten (behandelndes Krankenhaus etc.) übernommen werden, ist ein Rückschluss auf die Patientenidentifikation nur unter größtem Aufwand möglich, weswegen letztendlich vollständig pseudonymisierte Patientendaten entstehen.

### Wer hat Zugriffe?
Der Zugriff auf die Quelldaten ist auch aus urheberrechtlichen Gründen nur für folgende Projektmitarbeitende möglich:

Glenn Geidel
Jonathan Takoh
Anastasia Viebrock
Das Data-Warhouse, welches die aggregierten Daten nach der Durchführung der [ETL-Jobs] enthält ist über [Google Drive] öffentlich zugänglich.

## Risiken
### Mögliches Risiko
Da hier lediglich zu Ausbildungszwecken synthetische Patientendaten verarbeitet werden besteht aus den Analyse-Ergebnissen keinerlei Möglichkeit zur Ableitung von Diagnose- oder Therapieempfehlungen für reale Patient*innen. Die Ergebnisse entsprechen nicht tatsächlichen Messwerten oder Erkrankungen und dürfen nicht in Auswertungen von realen Populationsdaten einbezogen werden. Für entsprechenden missbräuchlichen Gebrauch unserer Daten und Analysen wird keine Haftung übernommen.

### Datenverlust
Datenverlust im Bereich der Quelldaten führt zur Dysfunktionalität der SQL-Statements und fehlender Auswertebarkeit im Bereich der Analysen. Da hier ein reines Forschungsprojekt zu Ausbildungszwecken durchgeführt wird und keine nachgelagerten Systeme oder Prozesse in Abhängigkeit stehen besteht durch Datenverlust nur das o.g. Minimalrisiko.

### Datenmissbrauch
Die synthetische Natur der Quelldaten ermöglicht keinerlei Missbrauch der hier verwendeten Daten.

### Missbrauch durch Kombination mit Zusatzwissen von Dritten
Auch mit Zusatzwissen bestehen keine Rückverfolgbarkeit zu realen Personen oder Patient*innen.

### anderes Risiko: Nach Abschluss der Moduls [Biomedizinische Informatik und Data Science] erfolgt kein Update und keine weitere Überprüfung der hier dokumentierten Codes. Für mögliche Kontamination mit Malware oder Schadsoftware kann daher keine Haftung übernommen werden. Die Ausführung der Codes erfolgt auf eigenes Risiko.

## Grad des Risikos laut [Risikoanalyse]
Geringes Risiko

Ein geringes Risiko bedeutet, dass weder die mögliche Schwere des Schadens für den Betroffenen noch die Eintrittswahrscheinlichkeit hoch sind und in Kombination weder mittel noch hoch. Bei einem geringen Risiko ergeben sich in der DS-GVO für den Verantwortlichen gewisse Ausnahmen verschiedener Verpflichtungen, so dass manche Maßnahmen nicht durchgeführt werden müssen:

Bei einer Datenschutzverletzung ohne Risiko (z. B. harmloser Fehlversand innerhalb einer Organisation) muss die Datenschutzaufsichtsbehörde nicht informiert werden.
Ein Verzeichnis der Verarbeitungstätigkeiten ist (unter Berücksichtigung anderer Faktoren wie z. B. unregelmäßige Verarbeitung) bei geringem Risiko nicht zu erstellen.

## Schutzmaßnahmen
Es sind keine weiteren Schutzmaßnahmen erforderlich.