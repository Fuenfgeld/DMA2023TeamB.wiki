## Transformation der Datentypen der Mapping-Tabellen des DataWarehouses
Die folgenden Datentypen sind im Synthea Data Dictionary hinterlegt. Nach Sichtung der Werte der Attribute haben wir uns teilweise um Anpassung dieser Werte für unsere Datenbank entschieden (bezüglich SQL-Datenbank siehe [dort](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema). Diese Transformation wurde für eine weitere Implementierung der Quelldaten von der Datenbank in das ANTICOVIS Data Warehouse beibehalten.
Unter Anderem umfassen diese:

* UUID -> Die Daten können auch als VARCHAR gelagert werden, da keine zusätzlichen Attribute für diese Spalte im Nachhinein ergänzt werden sollen. Betrifft: d_patients.ID
* NUMERIC -> Das Synthea Data Dictionary diskriminiert nicht zwischen INTEGER oder z.B. FLOAT. Wir haben an entsprechenden Stellen spezifische Terme eingesetzt. Betrifft:
    * d_devices.code
    * d_medications.code
    * d_procedures.code
    * d_conditions_code
    * f_erkrankungsverlauf (jeweilige Codes, Grading und Klassifikation)
* STRING -> Ebenso differenziert das Synthea Data Dictionary nicht zwischen VARCHAR oder CHAR. Hierdurch können aber die Kosten des Prozesses gesenkt werden. So haben wir an entsprechenden Stellen Änderungen vorgenommen. Betrifft:
    * d_devices.description
    * d_medications.description
    * d_procedures.description
    * conditions.description


## Transformation in Mapping-Tabellen

Aus den oben und im [vorgenannten Kapitel](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Pr%C3%A4limin%C3%A4re-Datenexploration-und-Datenqualit%C3%A4t) benannten Überlegungen und Vorhaben wurden somit **fünf Dimensions-Tabellen**, jeweils mit einem Primärschlüssel, sowie eine Faktentabelle (f_erkrankungsverlauf) mit lediglich Fremdschlüsseln, welche ihrerseits als Grundgesamtheit einen zusammengesetzten Schlüssel darstellen, formuliert.
Im Einzelnen sind die Mapping-Tabellen wie folgt benannt und unter entsprechender Verlinkung im ANTICOVIS Wiki zu finden:

* [Mapping-Faktentabelle "f_erkrankungsverlauf"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Faktentabelle-%22f_erkrankungsverlauf%22)
* [Mapping-Dimensionstabelle "d_patients"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_patients%22)
* [Mapping-Dimensionstabelle "d_devices"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)
* [Mapping-Dimensionstabelle "d_medications"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)
* [Mapping-Dimensionstabelle "d_procedures"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)
* [Mapping-Dimensionstabelle "d_conditions"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)

In die zentrale Faktentabelle werden externe Graduierungs- und Klassifizierungsdaten als jeweilige Spalten integriert, um eine einfache Zuordnung der Symptom- und Prozedurencodes sowie der Medikationsklassen zu ermöglichen. Der Bedeutungshintergrund dieser Graduierung und Klassifizierung wird nicht direkt in das Data Warehouse geladen. Hintergrund ist die Absicht einer Entkoppelung von klinischer Wertung der Daten und dem Datensatz an sich, um mögliche Sekundärbetrachter:innen, welche mittels Rückverfolgung der Daten eine rasche Information über z.B. Schwere der Erkrankung einer Patient:in erhalten wollen, bei öffentlicher Zugänglichkeit des Data Warehouses eine sinnhafte isolierte Information deutlich zu erschweren und somit die Patient:innensicherheit zu erhöhen.

---
## Externe Daten

### Graduierung des Covid 19-Erkrankungsschweregrades

Aus den Quelldaten gehen Symptome und Prozeduren hervor, die bei Covid 19-Erkrankung bei den Patient:innen dokumentiert wurden. Dennoch fehlt hier eine Einteilung in Schweregrade, sodass externe Daten, die in Form einer Literaturrecherche identifiziert wurden, zur Unterteilung der in den Quelldaten angegebenen Codes herangezogen werden mussten.
Es erfolgte daher eine Einteilung der Symptome und Prozeduren bei Covid 19-Erkrankung nach folgender Schweregradeinstufung nach SNOMED-CT Codes, die in den Quelldaten der Tabellen [d_procedures](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22), [d_conditions](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22) und [d_devices](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22) aufgeführt sind. Untenstehend ist eine Auflistung der Einteilung zu finden. Zu jeder der Schweregrade sind zudem die zugehörigen SNOMED-CT-Codes aus den jeweiligen Quelldatenbank-Tabellen bzw. Dimensionstabellen aufgelistet.

| Ziffer | Schweregrad / Einteilung | SNOMED-CT Codes | Beispiel
| -- | -- | -- | --
| 1 | mild | 386661006, 25064002, 36955009, 267102003, 261352009 | Sore throat symptom (finding)
| 2 | moderat | 43724002, 49727002, 267060006, 84229001, 57676002, 68962001, 68235000, 422587007, 249497008 | Joint pain (finding)
| 3 | schwer | 234466008, 132281000119108, 267036007, 233604007, 56018004, 371908008 | Oxygen administration by mask (procedure)
| 4 | sehr schwer| 706870000, 66857006, 389087006, 86175003, 40095003, 271825005, 112798008, 433112001, 431182000 | Placing subject in prone position (procedure)
| 5 | kritisch | 67782005, 65710008, 84114007, 770349000, 76571007, 36965003, 449071006, 26763009, 180325003, 302497006 | Sepsis caused by virus (disorder)
| 0 | nicht Covid 19-relevant**| alle anderen Codes mit Ausnahme von 840539006 (kodiert Covid 19-Erkrankung) |

** Die Angabe der Ziffer "0" für nicht Covid 19-relevante Codes ist erforderlich, um eine Differenzierung zu den Codes der Schweregrade durchzuführen, da die oben aufgeführten Tabellen entsprechend alle zu den Patient:innen dokumentierten Codes umfassen, hinter denen Informationen unabhängig von einer Aussage zum Schweregrad der Covid 19-Erkrankung der jeweiligen Patient:innen vorliegen.


**Quellen der Graduierungsinformation und Synopsis:**
* Centers for Disease Control and Prevention. (2022). CDC Science Brief: Evidence used to update the list of underlying medical conditions that increase a person's risk of severe illness from COVID-19. Updated Feb. 15. https://www.cdc.gov/coronavirus/2019-ncov/science/science-briefs/underlying-evidence-table.html.
* https://www.canada.ca/en/public-health/services/diseases/2019-novel-coronavirus-infection/guidance-documents/signs-symptoms-severity.html
* Centres for Effective Practice. COVID-19: Clinical Guidance for Primary Care Providers. https://tools.cep.health/tool/covid-19/#screening-covid19.
* De Giorgi, F., Fabbian, F., Greco, S., Di Simone, E., De Giorgio, R., Passaro, A., …COMorbidity Evaluation of INTernal MEDicine COVID19 (OUTCOME-INTMED-COV19) Study Collaborators. (2020). Prediction of in-hospital mortality of patients with SARS-CoV-2 infection by comorbidity indexes: an Italian internal medicine single center study Eur Rev Med Pharmacol Sci., 24(19), 10258-10266.
* Gates, M., Pillay, J., Wingert, A., Guitard, S., Rahman, S., Zakher, B.,... Hartling, L. (2021). Risk factors associated with severe outcomes of COVID-19: An updated rapid review to inform national guidance on vaccine prioritization in Canada. medRxiv. https://doi.org/10.1101/2021.04.23.21256014.
* Gold, J.A.W., Wong, K.K., Szablewskiet, C.M., Patel, P.R., Rossaw, J., da Silva, J., …Jackson, B.R. (2020). Characteristics and Clinical Outcomes of Adult Patients Hospitalized with COVID-19 - Georgia, March 2020. MMWR Morb Mortal Wkly Rep. 2020. 69(18);545-550.
* Lechien, J.R., Chiesa-Estomba, C.M., Place, S., Laethem, Y.V., Cabaraux, P., Mat, Q.,... COVID-19 Task Force of YO-IFOS. (2020). Clinical and epidemiological characteristics of 1,420 European patients with mild-to-moderate coronavirus disease. 2019. J Intern Med, 288(3):335-344. doi: 10.1111/joim.13089.
* Zue, Z.Y., Jiang, M.D., Xu, P.P., Chen, W., Ni, Q.Q., Lu, G.N., Zhang, L.J. Coronavirus Disease 2019 (COVID-19): A Perspective from China. 2020. Radiology, 296(2):E15-E25. doi: 10.1148/radiol.2020200490.
---
### Klassifizierung der Medikation

Um zu beurteilen, ob ein Medikament zu der Gruppe der Antikoagulantien gehört, waren externe Daten bzw eine Klassifizierung erforderlich, um die Stratifizierung für jede einzelne Patient:in so einfach wie möglich zu gestalten.
Es erfolgte daher eine Einteilung der blutverdünnenden Medikamente (Antikoagulation) in drei verschiedene aufgeführte Klassen: Heparine, Thrombozytenaggregationshemmer und Vitamin K-Antagonisten. Weitere Medikamente, die nicht zu Antikoagulatien zählen, werden unter "Andere Medikation" geführt. Symptome und Prozeduren bei Covid 19-Erkrankung nach folgender Schweregradeinstufung nach SNOMED-CT Codes, die in den Quelldaten der Tabellen _procedures_, _conditions_ und _devices_ aufgeführt sind.
Untenstehend ist eine Auflistung der Einteilung zu finden. Zu jeder der o.g. drei Medikamentenklassen sind zudem die zugehörigen Rx Norm-Codes aus der Medikationstabelle der [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Quelldatenbanktabelle-medications) bzw. in der korrespondierenden [Dimensionstabelle](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22) aufgelistet.

| Ziffer | Medikationsklasse | Rx Norm-Codes |  Beispiel
| -- | -- | -- | --
| 1 | Heparin | 854235, 854252, 854228 | Enoxaparin
| 2 | Thrombozytenaggregationshemmer | 309362 | Clopidogrel
| 3 | Vitamin K-Antagonist | 855332 | Warfarin
| 0 | Andere Medikation | alle anderen Codes in [d_medications.code](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22) |

**Quelle:**
* Alquwaizani, M., Buckley, L., Adams, C., Fanikos, J. Anticoagulants: A Review of the Pharmacology, Dosing, and Complications  (2013). Curr Emerg Hosp Med Rep., 1(2), 83-97. doi: 10.1007/s40138-013-0014-6.
---

## ETL-Star-Schema
Entsprechend den oben benannten Extraktions- und Transformationsschritten ergibt sich folgendes Star-Schema (inklusive Pseudonymisierungsvorgang):

#### Bulleted

![Star Schema Abbildung](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/StarSchema_ANTICOVIS_bullets_v3.jpg)

#### Data Warehouse Star Schema

![Data Warehouse Star Schema ](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/StarSchema_ANTICOVIS_v2.jpg)


## Pseudonymisierung der Patienten-ID
Mit dem Ziel einer weiteren Erschwerung der Reidentifizierung von Patient:innen durch Sekundärnutzer:innen wird die Pseudonym-ID in einem weiteren Schritt in unserem DataWarehouse mittels [Python Random choice()](https://docs.python.org/3/library/random.html) Methode pseudonymisiert. Die choice() Methode gibt einen willkürlichen String in Kleinbuchstaben in einer Länge von 10 Buchstaben pro Patienten-ID wieder. Durch Pseudonymisierung der Patienten-ID und belassen lediglich des Pseudonyms inkl. Geschlecht, Geburts- und Sterbedatum, wird Sekundärnutzern die Rückverfolgung der Patient:innen hin zu den Quelldaten und damit Identifizierung maximal erschwert und entspricht für diese quasi einer "Anonymisierung", da keine logische Verbindung zwischen Pseudonym-ID und Patienten-ID besteht. Die [Schlüsseltabelle](https://drive.google.com/drive/folders/1R6IePO4NgtzEbQ0RKjOuiprP5PQKb-d-) wird als CSV Datei im Shared-Drive der Projektleitenden und somit zugriffssicher aufbewahrt.



