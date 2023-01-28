# Dokumentation der Schritte im ETL-Prozess:

## Abfragen der gegebenen Bedingungen in Quelldatensatz:

*  Ist die PATIENT_ID unique in der Tabelle _patients_? (Issue [#21](https://github.com/Fuenfgeld/DMA2023TeamB/issues/21))
*  Ist die Anzahl der Patient:innen mit "COVID-19" in _careplans_ deckungsgleich mit _conditions_? (Issue [#22](
*  Ist "Codes" in der Tabelle _conditions_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#23](https://github.com/Fuenfgeld/DMA2023TeamB/issues/23))
*  Ist "Codes" in der Tabelle _procedures_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#24])(
*  Ist "Codes" in der Tabelle _devices_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#25])(
*  Welche blutgerinnungshemmenden Medikamente bzw. Klassen werden aufgeführt? Liegen ausreichend Patient:innen pro Klasse für Analyse vor? (Issue [#26](https://github.com/Fuenfgeld/DMA2023TeamB/issues/22))
*  Welche Vakzinierungen für Atemwegserkrankungen werden aufgeführt? Liegen ausreichend Patient:innen pro Vakzinierung für Analyse vor? (Issue [#27](https://github.com/Fuenfgeld/DMA2023TeamB/issues/27))
## Identifikation für Forschungsfrage relevanter Daten


Für unsere Forschungsfrage ist isoliert der Datensatz der Erkrankung COVID-19 zu betrachten, sodass auch nur dieser zuvor in unsere Datenbank geladen wurde.



Folgende Tabellen aus der Quelldatenbank der Erkrankung COVID-19 wurden nach vorherigem visuellen Mapping bzw. Vorstrukturierung in ein [ER-Modell](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenmodell) und Sichten der einzelnen Tabellen (siehe auch Tabellenkonfigurationen des Quelldatenmodells) als relevant für unsere Forschungsfrage erachtet:

* _patients_ -> Die Patient:innen-Identifikationsnummer ist zentraler Bestandteil und Referenzpunkt aller anderen Tabellen.
* _conditions_, _procedures_ und _devices_ -> Auflistung von Symptomen und Prozeduren zur Abschätzung der Schwere des Erkrankungsverlaufs
* _medications_ -> Zentrale Datenbasis zu einem der Studienendpunkte (Antikoagulation)
* _immunizations_ -> Zentrale Datenbasis zu einem der Studienendpunkte (Impfstatus Atemwegserkrankungen)

Nicht relevant für die Beantwortung der Hypothesen bzw. auch datenleere Tabellen: 
* _disease_
* _imaging_studies_
* _organizations_
* _providers_
* _payers_
* _payer_transitions_
* _supplies_
* _careplans_
* _encounters_
* _observations_

Zusätzlich zu generierende Tabelle:
* code_Grading -> In der zentralen Tabelle sollen lediglich SNOMED_CT Codes genutzt werden. In dieser Tabelle ist ein nach Literaturrecherche durchgeführtes Grading der einzelnen Proceduren und Symptome erfasst, welches eine Einteilung der Codes in Schweregrade der Erkrankung erlaubt.






Zur Beantwortung der Forschungsfrage werden untenstehende Tabellen mit entsprechenden Attributen verwendet. Diese sind thematisch gegliedert in "Patient Data", "Symptoms and Procedure Data", "Medication Data" und "Immunization Info" und entsprechend in unserem ETL-Skript aufgeführt.

### Patient Data:
* _patients_: PatientId, Birthdate, Deathdate, Gender

### Symptoms and Procedure Data:
* _conditions_: PatientenId, Start, Stop, Code (SNOMED-CT Code für Cough, Fever, Covid, ...)
* _procedures:_ PatientId, EncounterId, Code und Description (Face Mask, Oxygen Administration by Mask, ...) Reasoncode und Reasondescription (Covid, Suspected Covid, Hypoxemia). Caveat: Procedures verweist auf Encounters. Encounter Tabelle sehr unübersichtlich. Ist dies relevant? Nutzen fraglich. 
* _devices_: PatientenId, Start, Stop, Code (SNOMED-CT Code für Hemodialysis machine device...)

### Medication Data:
* _medications_: PatientId, EncounterId, Start, Stop, Code und Description (Enoxoparin, Warfarin, ...). Caveat: Reasoncode und Reasondescription nicht benötigt? Informationen fehlen hierzu oft.

### Immunization Info:
* _immunizations_: PatientId, Date, Code (SNOMED-CT Code für Influenza, Pneumococcal)




Die Patient_ID entspricht in der Tabelle "patients" nicht der "ID". Das Attribut "ID" ist nicht relevant für die Beantwortung der weiteren Fragen, da seine Attributwerte isoliert pro Tupel in der Tabelle "patients" aufgelistet sind und zwar eindeutig eine Patient:in identifizieren, hierfür aber bereits die Patient_ID steht.
Die Tabelle Encounters wird häufig in anderen Tabellen referenziert. Da die Encounter_ID jedoch nicht für unserer Fragestellung von Bedeutung ist, muss die Primärtabelle und entsprechende Referenzen aus den anderen Tabellen nicht in das Data Warehouse unseres Projekts implementiert werden.
In unserer Forschungsfrage müssen Daten hoher Qualität bezüglich Symptomen und Prozeduren analysiert werden. In den entsprechenden Tabellen "Conditions", "Procedures" und "Devices" sind SNOMED CT Codes angeführt sowie deren beschreibende Bedeutung. Für unser Data Warehouse entscheiden wir uns für eindeutige Codes, da diese leicht lesbar sind und zusätzlich die Bedeutung der Codes eine Duplizierung der Information mit langen strings bedeuten würde.
Die 


# Transformation der Datenstruktur und Dateninhalte in das Format und Schema der Zieldatenbank


Zur Beantwortung der Forschungsfrage werden nach Extraktionsanalyse untenstehende Tabellen mit entsprechenden Attributen verwendet. Diese sind thematisch gegliedert in "Patient Data", "Symptoms and Procedure Data", "Medication Data" und "Immunization Info" und entsprechend in unserem ETL-Skript aufgeführt.

### Patient Data:
* _patients_: PatientId, Birthdate, Deathdate, Gender

### Symptoms and Procedure Data:
* _conditions_: PatientenId, Start, Stop, Code (SNOMED-CT Code für Cough, Fever, Covid, ...)
* _procedures:_ PatientId, EncounterId, Code und Description (Face Mask, Oxygen Administration by Mask, ...) Reasoncode und Reasondescription (Covid, Suspected Covid, Hypoxemia). Caveat: Procedures verweist auf Encounters. Encounter Tabelle sehr unübersichtlich. Ist dies relevant? Nutzen fraglich. 
* _devices_: PatientenId, Start, Stop, Code (SNOMED-CT Code für Hemodialysis machine device...)

### Medication Data:
* _medications_: PatientId, EncounterId, Start, Stop, Code und Description (Enoxoparin, Warfarin, ...). Caveat: Reasoncode und Reasondescription nicht benötigt? Informationen fehlen hierzu oft.

### Immunization Info:
* _immunizations_: PatientId, Date, Code (SNOMED-CT Code für Influenza, Pneumococcal)

Nicht relevant für die Beantwortung der Hypothesen sind die folgenden Tabellen: 
* _disease_
* _imaging_studies_
* _organizations_
* _providers_
* _payers_
* _payer_transitions_
* _supplies_
* _careplans_
* _encounters_
* _observations_

![Source Data](https://github.com/Fuenfgeld/DMA2023TeamB/blob/d4da9322baa4cc144c6788adfb904fd20a709440/Required%20Source%20Data.jpg)