Es erfolgte eine Datenexploration der in die Quelldatenbank geladenen Datensätze. Dabei wurden unter anderem folgende Überlegungen hinsichtlich Datenstrukturen und Datenqualität berücksichtigt:

## Abfragen der gegebenen Bedingungen in selektiertem* Quelldatensatz:
*selektiert: In ANTICOVIS SQL-Quelldatenbank befindlicher [Datensatz](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema#in-die-anticovis-datenbank-zu-ladende-tabellen-aus-covid-19-quelldatensatz)

*  Ist die PATIENT_ID unique in der Tabelle _patients_? (Issue [#21](https://github.com/Fuenfgeld/DMA2023TeamB/issues/21))
*  Ist die Anzahl der Patient:innen mit "COVID-19" in _careplans_ deckungsgleich mit _conditions_? (Issue [#22](https://github.com/Fuenfgeld/DMA2023TeamB/issues/22))
*  Ist "Codes" in der Tabelle _conditions_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#23](https://github.com/Fuenfgeld/DMA2023TeamB/issues/23))
*  Ist "Codes" in der Tabelle _procedures_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#24](https://github.com/Fuenfgeld/DMA2023TeamB/issues/24))
*  Ist "Codes" in der Tabelle _devices_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#25](https://github.com/Fuenfgeld/DMA2023TeamB/issues/25))
*  Welche blutgerinnungshemmenden Medikamente bzw. Klassen werden aufgeführt? Liegen ausreichend Patient:innen pro Klasse für Analyse vor? (Issue [#26](https://github.com/Fuenfgeld/DMA2023TeamB/issues/26))
* Zeitangaben zu Codes aus den Tabellen "procedures", "conditions", "devices" und "medications" sind nicht relevant für die Beantwortung der Fragestellung; bei der Auswertung der Fragestellung geht es allgemein um die Frage, ob eine zugrundeliegende Antikoagulation (welche sowohl vor als auch während des Auftretens der Covid 19-Erkrankung gepoolt betrachtet werden soll, da medizinisch sinnvoll) einen Effekt auf die Schwere der Covid 19-Erkrankung haben. Ebenso ergibt sich hieraus, dass Unterschiede in den Datumsangaben wie DATETIME und DATE nicht beachtet werden müssen.


## Identifikation relevanter Datenstrukturen und Beziehungen zur Adressierung der Forschungsfragen

Für unsere Forschungsfrage ist isoliert der Datensatz der Erkrankung Covid 19 zu betrachten. Innerhalb dieses Datensatzes wurde zuvor ausführlich die [Selektion](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema) der für unsere Forschungsfrage relevanten Daten und deren Laden in die ANTICOVIS SQL-Quelldatenbank beschrieben. Ein ER-Modell dazu ist [hier](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema) zu finden.

**Im Folgenden erfolgt die projektspezifische Erklärung unseres Vorgehens für die weitere Datenextraktion und -transformation:**

* _patients_ -> Die Patient:innen-Identifikationsnummer ist zentraler Bestandteil und Referenzpunkt aller anderen Tabellen.
* _conditions_, _procedures_ und _devices_ -> Auflistung von Symptomen und Prozeduren zur Abschätzung der Schwere des Erkrankungsverlaufs
* _medications_ -> Zentrale Datenbasis zu einem der Studienendpunkte (Antikoagulation)

Nicht relevant für die Beantwortung der Hypothesen bzw. auch datenleere Tabellen (welche bei Überlegungen der Gestaltung der ANTICOVIS SQL-Quelldatenbankbeladung bereits erfolgreich zuvor herausselektioniert wurden): 
* _disease_
* _encounters_
* _imaging_studies_
* _immunizations_
* _organizations_
* _providers_
* _payers_
* _payer_transitions_
* _supplies_
* _careplans_
* _observations_

Zusätzlich zu diesen Tabellen sind externe Daten zu Klassifizierung der Medikation bezüglich der Antikoagulation erforderlich. Ebenso müssen externe Daten zur Graduierung des Schweregrads von Symptomen und Prozeduren, die bei den Covid 19-Patient:innen erforderlich waren, herangezogen werden. Eine ausführliche Dokumentation zu den externen Daten und der tabellären Transformation ist im entsprechenden Kapitel [Star-Schema, externe Daten und Datentransformation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation) ersichtlich.

## Extrahierte Tabellen und Attribute

*  Die Patient_ID entspricht in der Tabelle "patients" nicht der "ID". Das Attribut "ID" ist nicht relevant für die Beantwortung der weiteren Fragen, da seine Attributwerte isoliert pro Tupel in der Tabelle "patients" aufgelistet sind und zwar eindeutig eine Patient:in identifizieren, hierfür aber bereits die Patient_ID steht.
* In unserer Forschungsfrage müssen Daten hoher Qualität bezüglich Symptomen und Prozeduren analysiert werden. In den entsprechenden Tabellen "conditions", "procedures" und "devices" sind SNOMED CT Codes angeführt sowie deren beschreibende Bedeutung. Für unser Data Warehouse entscheiden wir uns für eindeutige Codes, da diese leicht lesbar sind und zusätzlich die Bedeutung der Codes eine Duplizierung der Information mit langen strings bedeuten würde.
* Entsprechend wird die Tabelle "medications" Codes (RxNorm) und Beschreibungen als Dimensionstabelle geladen.

Zur Beantwortung der Forschungsfrage werden untenstehende Tabellen mit entsprechenden Attributen verwendet. Diese sind thematisch gegliedert in "Patient Data", "Symptoms and Procedure Data" sowie "Medication Data" und entsprechend in unserem ETL-Skript aufgeführt.

### Patient Data:
* _patients_: Id, Birthdate, Deathdate, Gender

### Symptoms and Procedure Data:
* _conditions_: Code und Description (Cough, Fever, Covid, ...)
* _procedures: Code und Description (Face Mask, Oxygen Administration by Mask, ...)
* _devices_: Code, Description (Hemodialysis machine device...)

### Medication Data:
* _medications_: Code, Description (Enoxaparin, Warfarin, ...)


## Weitere Überlegungen zu Datenqualität und Datentyptransformierung

Es wurde sich auch zu einer Änderung der Datentypen der in das Data Warehouse zuladenden Daten umfassend Gedanken gemacht, da die vom Synthea Data Dictionary vorgegebenen Datentypen häufig höhere informatische Kosten bedeuten würden. Eine genauere Beschreibung der Überlegungen, da transformativer Natur, sind in dem folgenden Kapitel [Star-Schema, externe Daten und Datentransformation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation) hinterlegt.

### Vorgriff zur Datenqualität im Rahmen der explorativen Datenanalyse der Faktentabelle des Datawarehouses
Inhaltlich zeigt sich ein großer und hinsichtlich Geschlecht ausgewogener Datensatz an Covid 19-erkrankten Patient:innen. Der Datensatz dieser Patient:innen ist hinsichtlich des Alters hin zu jüngeren Patient:innen verschoben (was jedoch insgesamt den Zahlen der Allgemeinbevölkerung entspricht). Die Qualität der Auswertung kann hierdurch jedoch einen Bias erfahren. Es ist zu erkennen, dass nur ein geringer ANteil der Patient:innen mit der für die in diesem Projekt gestellten Hypothesen bedeutsame blutverdünnende Medikation behandelt werden. Zudem ist dies eher bei älteren Patient:innen der Fall, sodass hinsichtlich der Datenqualität ein Bias hinsichtlich Komorbiditäten möglich ist, aus welchen diese Vormedikation erwächst.
Genauere Ausführungen zu diesen Datenqualitätsüberlegungen und abschließenden Analysen des ANTICOVIS-Projekts sind unter [Datenanalyse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenanalyse) und [Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Ergebnisse) zu finden.