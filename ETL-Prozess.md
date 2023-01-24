# Datenqualität 

Für die Beantwortung des Forschungsfrage, ist es notwendig, die vorliegenden Tabellen des COVID-19 Datensatzes zu betrachten und auf Qualität zu überprüfen. 
Zur Beantwortung der Forschungsfrage werden die folgenden Tabellen verwendet werden (Issues müssen noch verlinkt werden):  

* _careplans_: PatientenId, EncounterId Start und Stop, Reasoncode und Reasondescription (COVID vs. suspected COVID). Caveat: ID vs Patienten-ID?
* _conditions_: PatientenId, Start, Stop, EncounterId, Code und Description (Cough, Fever, Covid, ...). Caveat: Stimmt Covid Diagnose in Conditions mit Careplans überein? 
* _devices_: PatientenId, EncounterId, Start, Stop, Code und Description (Hemodialysis machine device...)
* _immunizations_: PatientId, EncounterId, Date, Code und Description (Influenza, Pneumococcal)
* _medications_: PatientId, EncounterId, Start, Stop, Code und Description (Enoxoparin, Warfarin, ...). Caveat: Reasoncode und Reasondescription nicht benötigt? Informationen fehlen hierzu oft.
* _patients_: PatientId, Birthdate, Deathdate, Race, Ethnicity benötigt als Satellitentabelle. Ist die Patientenid Unique? 
* _procedures:_ PatientId, EncounterId, Code und Description (Face Mask, Oxygen Administration by Mask, ...) Reasoncode und Reasondescription (Covid, Suspected Covid, Hypoxemia). Caveat: Procedures verweist auf Encounters. Encounter Tabelle sehr unübersichtlich. Ist dies relevant? Nutzen fraglich. 

Gegebenenfalls relevant sind die folgenden Tabellen: 

* _encounters_: Alle Tabellen referenzieren auf den FK von encounters, gegebenenfalls nur relevant für Encounter for Symptom, inpatient
* _observations_: Gibt es Parameter, die uns dabei helfen, Hypothese zu beantworten wie O2 Gehalt oder SARS-COV2-RNA? Dies ist zu klären. 

Nicht relevant für die Beantwortung der Hypothesen sind die folgenden Tabellen: 
* _disease_
* _imaging_studies_
* _organizations_
* _providers_
* _payers_
* _payer_transitions_
* _supplies_

![Source Data](https://github.com/Fuenfgeld/DMA2023TeamB/blob/d4da9322baa4cc144c6788adfb904fd20a709440/Required%20Source%20Data.jpg)