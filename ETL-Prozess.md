# Dokumentation der Schritte im ETL-Prozess:

## Abfragen der gegebenen Bedingungen in Quelldatensatz:

*  Ist die PATIENT_ID unique in der Tabelle _patients_? (Issue [#21](https://github.com/Fuenfgeld/DMA2023TeamB/issues/21))
*  Ist die Anzahl der Patient:innen mit "COVID-19" in _careplans_ deckungsgleich mit _conditions_? (Issue [#22](https://github.com/Fuenfgeld/DMA2023TeamB/issues/22))
*  Ist "Codes" in der Tabelle _conditions_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#23](https://github.com/Fuenfgeld/DMA2023TeamB/issues/23))
*  Ist "Codes" in der Tabelle _procedures_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#24](https://github.com/Fuenfgeld/DMA2023TeamB/issues/24))
*  Ist "Codes" in der Tabelle _devices_ SNOMED-CT Code und eindeutig? Stimmt dieser mit der Beschreibung der Tabelle überein? (Issue [#25](https://github.com/Fuenfgeld/DMA2023TeamB/issues/25))
*  Welche blutgerinnungshemmenden Medikamente bzw. Klassen werden aufgeführt? Liegen ausreichend Patient:innen pro Klasse für Analyse vor? (Issue [#26](https://github.com/Fuenfgeld/DMA2023TeamB/issues/26))
*  Welche Vakzinierungen für Atemwegserkrankungen werden aufgeführt? Liegen ausreichend Patient:innen pro Vakzinierung für Analyse vor? (Issue [#27](https://github.com/Fuenfgeld/DMA2023TeamB/issues/27))
* Zeitangaben zu Codes aus den Tabellen "procedures", "conditions", "devices", "medications", "immunizations" sowie "encounters" sind nicht relevant für die Beantwortung der Fragestellung; bei der Auswertung der Fragestellung geht es allgemein um die Frage, ob eine zugrundeliegende Immunisierung (welche i.d.R. vor einer Covid 19-Erkrankung und nicht währenddessen erfolgt) sowie eine Antikoagulation (welche sowohl vor als auch während des Auftretens der Covid 19-Erkrankung gepoolt betrachtet werden soll, da medizinisch sinnvoll) einen Effekt auf die Schwere der Covid 19-Erkrankung haben. Ebenso ergibt sich hieraus, dass Unterschiede in den Datumsangaben wie DATETIME und DATE nicht beachtet werden müssen.


## Identifikation für Forschungsfrage relevanter Daten

Für unsere Forschungsfrage ist isoliert der Datensatz der Erkrankung Covid 19 zu betrachten. Innerhalb dieses Datensatzes wurde zuvor ausführlich die [Selektion](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema) der für unsere Forschungsfrage relevanten Daten und deren Laden in die ANTICOVIS SQL-Quelldatenbank beschrieben. Ein ER-Modell dazu ist [hier](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema) zu finden.

Im Folgenden erfolgt die projektspezifische Erklärung unseres Vorgehens für die weitere Datenextraktion und -transformation:

* _patients_ -> Die Patient:innen-Identifikationsnummer ist zentraler Bestandteil und Referenzpunkt aller anderen Tabellen.
* _conditions_, _procedures_ und _devices_ -> Auflistung von Symptomen und Prozeduren zur Abschätzung der Schwere des Erkrankungsverlaufs
* _medications_ -> Zentrale Datenbasis zu einem der Studienendpunkte (Antikoagulation)
* _immunizations_ -> Zentrale Datenbasis zu einem der Studienendpunkte (Impfstatus Atemwegserkrankungen)
* _encounters_ -> ggf. relevante Tabelle basierend auf encounter_id, sollte die zentrale Faktentabelle bei multiplen Fremdschlüsseln und mehrfach angeführter patients_id nicht eindeutig sein. Encounter_id ist einmalig und würde hier eine gute Struktur hervorbringen. Inhaltlich wird die encounters Tabelle nicht benötigt.

Nicht relevant für die Beantwortung der Hypothesen bzw. auch datenleere Tabellen: 
* _disease_
* _imaging_studies_
* _organizations_
* _providers_
* _payers_
* _payer_transitions_
* _supplies_
* _careplans_
* _observations_

Zusätzlich zu diesen Tabellen sind externe Daten zu Klassifizierung der Medikation bezüglich der Antikoagulation sowie der Immunisierungen hinsichtlich der Art der Immunisierung erforderlich. Ebenso müssen externe Daten zur Graduierung des Schweregrads von Symptomen und Prozeduren, die bei den Covid 19-Patient:innen erforderlich waren, herangezogen werden. Eine ausführliche Dokumentation zu den externen Daten ist im entsprechenden Kapitel [Externe Informationen zu Klassifizierung und Graduierung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Externe-Informationen-zu-Klassifizierung-und-Graduierung) ersichtlich.

## Extrahierte Tabellen und Attribute

*  Die Patient_ID entspricht in der Tabelle "patients" nicht der "ID". Das Attribut "ID" ist nicht relevant für die Beantwortung der weiteren Fragen, da seine Attributwerte isoliert pro Tupel in der Tabelle "patients" aufgelistet sind und zwar eindeutig eine Patient:in identifizieren, hierfür aber bereits die Patient_ID steht.
* Die Tabelle Encounters wird häufig in anderen Tabellen referenziert. Obwohl die Encounter_ID jedoch nicht für unserer Fragestellung von inhaltlicher Bedeutung ist, sollte die Tabelle auch in das Data Warehouse geladen werden, um ggf. eine eindeutige ID in der Faktentabelle bei multiplen Fremdschlüsseln zu gewährleisten.
* In unserer Forschungsfrage müssen Daten hoher Qualität bezüglich Symptomen und Prozeduren analysiert werden. In den entsprechenden Tabellen "conditions", "procedures" und "devices" sind SNOMED CT Codes angeführt sowie deren beschreibende Bedeutung. Für unser Data Warehouse entscheiden wir uns für eindeutige Codes, da diese leicht lesbar sind und zusätzlich die Bedeutung der Codes eine Duplizierung der Information mit langen strings bedeuten würde.
* Entsprechend werden die Tabellen "medications" und "immunizations" mit ihren Codes (RxNorm bzw. CVX) und Beschreibungen als Dimensionstabelle geladen.

Zur Beantwortung der Forschungsfrage werden untenstehende Tabellen mit entsprechenden Attributen verwendet. Diese sind thematisch gegliedert in "Patient Data", "Symptoms and Procedure Data", "Medication Data" und "Immunization Info" und entsprechend in unserem ETL-Skript aufgeführt.

### Patient Data:
* _patients_: Id, Birthdate, Deathdate, Gender

### Symptoms and Procedure Data:
* _conditions_: Code und Description (Cough, Fever, Covid, ...)
* _procedures: Code und Description (Face Mask, Oxygen Administration by Mask, ...)
* _devices_: Code, Description (Hemodialysis machine device...)

### Medication Data:
* _medications_: Code, Description (Enoxoparin, Warfarin, ...)

### Immunization Info:
* _immunizations_: Code, Description (Influenza, Pneumococcal)

### "Bonus" eindeutige Id:
* _encounters_: Id, Reasoncode, Reasondescription

## Transformation in Mapping-Tabellen
Aus den oben benannten Überlegungen und Vorhaben wurden somit 7 Dimensions-Tabellen, jeweils mit einem Primärschlüssel, sowie eine Faktentabelle (f_erkrankungsverlauf) mit lediglich Fremdschlüsseln, welche ihrerseits als Grundgesamtheit einen zusammengesetzten Schlüssel darstellen, formuliert.
Im Einzelnen sind die Mapping-Tabellen wie folgt benannt und unter entsprechender Verlinkung im ANTICOVIS Wiki zu finden:

* [Mapping-Faktentabelle "f_erkrankungsverlauf"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Faktentabelle-%22f_erkrankungsverlauf%22)
* [Mapping-Dimensionstabelle "d_patients"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_patients%22)
* [Mapping-Dimensionstabelle "d_devices"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)
* [Mapping-Dimensionstabelle "d_immunizations"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_immunizations%22)
* [Mapping-Dimensionstabelle "d_medications"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)
* [Mapping-Dimensionstabelle "d_procedures"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)
* [Mapping-Dimensionstabelle "d_conditions"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)
* [Mapping-Dimensionstabelle "d_encounters"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_encounters%22)

### ETL-Star-Schema
Entsprechend den oben benannten Extraktions- und Transformationsschritten ergibt sich folgendes Star-Schema

#### Bulleted

![Star Schema Abbildung](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/StarSchema_ANTICOVIS_bullets.jpg)

#### Data Warehouse Star Schema

![Data Warehouse Star Schema ](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/StarSchema_ANTICOVIS.jpg)