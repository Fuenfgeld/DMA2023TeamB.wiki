# Datenschutzfolgeabschätzung
## ANTICOVIS - Anticoagulation impact on COVID-19 disease severity

## 1. Kurzbeschreibung des Projektes (Zweckbestimmung)
ANTICOVIS ist ein Datenmanagement-Projekt im Rahmen des Zertifikatskurses [Datenmanagement und Archivierung im Umfeld der Forschung](https://www.master-bids.hs-mannheim.de/studienangebot/datenmanagement-und-archivierung-im-umfeld-der-forschung.html), welcher als Modul in den berufsbegleitenden Masterstudiengang [Biomedizinische Informatik und Data Science](https://www.master-bids.hs-mannheim.de/) der Hochschule Mannheim in Kooperation mit dem [MIRACUM-Konsortium](https://www.medizininformatik-initiative.de/de/konsortien/miracum) und der [Graduate School Rhein Neckar](https://gsrn.de/) integriert ist.

ANTICOVIS basiert auf Patient:innendaten, die durch Synthea erzeugt wurden uns als  Quelldaten in eine Datenbank geladen werden. Zudem werden Informationen zu Graduierung und Klassifikation aus externen Datenquellen verwendet, die für sich gesehen keine Patient:innen identifizieren oder datenschutzrechtlichen Aspekten unterliegen und aus Datenschutzgründen nicht in die Datenbank zusammen mit den pseudonymisierten Daten geladen werden. Demnach ist es umso bedeutender datenschutzrechtliche Vorkehrungen hinsichtlich der Quelldaten zu beachten.
Grundsätzlich dient das ANTICOVIS Projekt dem Zweck des Erlernens von Datenmanagement- und technischen Fähigkeiten im Bereich medizinscher Datenverarbeitung auf Basis der oben genannten wissenschaftlichen Fragestellung zur COVID-19-Erkrankung.

## 2. Analyse der Zweckbindung basierend auf [Artikel 5 EU-DSGVO: Grundsätze für die Verarbeitung personenbezogener Daten](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-5/)

Gemäß [Abs. 1b](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-5/) besteht beim ANTICOVIS-Projekt ein zweckgebundenes öffentliches Interesse der wissenschaftlichen Fragestellung. Dieses gilt insbesondere soweit, dass ferner  [Artikel 89 EU-DSGVO Abs. 2.](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-89/) Anwendung findet, welcher Ausnahmen von den Rechten gemäß der Artikel [15](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-15/), [16](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-16/), [18](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-18/) und [21](https://www.datenschutzexperte.de/gesetzestext-eu-dsgvo/artikel-21/) EU-DSGVO erlaubt. Ungeachtet dessen werden mittels weiterer Pseudonymisierung (durch entfernen relevanter personenidentifizierender Merkmale wie Name oder Adresse) sowie Anonymisierung der Pseudonym-ID der Patient:innen vor Laden in ein Data Warehouse personenbezogene Daten mit großer Sorgfalt und nur zweckgebunden verwendet.

## 3. Einordnung geplanter Verarbeitungsvorgänge vor dem Hintergrund von [Art. 35 Abs. 3 DSGVO](https://dsgvo-gesetz.de/art-35-dsgvo/)

Im Falle eines Zutreffens eines der folgenden Punkte ist eine Datenschutzfolgeabschätzung erforderlich.

a) Systematische und umfassende Bewertung persönlicher Aspekte natürlicher Personen, die sich auf automatisierte Verarbeitung einschließlich Profiling gründet und die ihrerseits als Grundlage für Entscheidungen dient, die Rechtswirkung gegenüber natürlichen Personen entfalten oder diese in ähnlich erheblicher Weise beeinträchtigen.
-> trifft nicht zu

b) Umfangreiche Verarbeitung besonderer Kategorien von personenbezogenen Daten gemäß [Artikel 9](https://dsgvo-gesetz.de/art-9-dsgvo/) Absatz 1 oder von personenbezogenen Daten über strafrechtliche Verurteilungen und Straftaten gemäß [Artikel 10](https://dsgvo-gesetz.de/art-10-dsgvo/).
-> **trifft zu** => DSFA notwendig.

Welche personenbezogenen Daten werden erfasst?
> Personenbezogene Daten sind beispielsweise in Form von: Name, Geburtsdatum, Versicherungsmerkmalen (z.B: Versicherungsnummer), Adresse, Ethnie, Geschlecht und Erkrankungsinformationen in den Quelldaten vorhanden. Diese sind in unserem [Quelldatenmodell](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/SQL-Datenbank-und-Datenbankschema) gelistet. NICHT enthalten sind Religionszugehörigkeit, Daten zum Sexualleben oder zur sexuellen Orientierung, strafrechtliche Veurteilungen, Straftaten oder damit zusammenhängende Sicherungsmaßnahmen, Daten über Kinder, genetische oder biometrische Daten oder Standortdaten vorhanden.

c) Systematische umfangreiche Überwachung öffentlich zugänglicher Bereiche.
-> trifft nicht zu

**Zusammenfassend ist aufgrund des Zutreffens von Artikel 35 DSGVO Abs. 3b eine Datenschutzfolgeabschätzung für das ANTCOVIS-Projekt unerlässlich.**

## 4. Auflistung und Beantwortung gemäß [Art. 35 DSGVO Abs. 7](https://dsgvo-gesetz.de/art-35-dsgvo/) geforderter Inhalte einer Datenschutzfolgeabschätzung bei Zutreffen von Art. 35 DSGVO Abs. 3

### 4.1. Systematische Beschreibung geplanter Verarbeitungsvorgänge und Zwecke der Verarbeitung.
Siehe Punkte (1.) und (2.) unserer Datenschutzfolgeabschätzung.
Die intern erhobenen persönlichen Daten sind unter Punkt (3.b) aufgeführt.

Zugang zu unverschlüsselten Daten haben nur die folgenden Projektbearbeitenden:
- Glenn Geidel
- Jonathan Takoh
- Anastasia Viebock

Nach Laden der selektierten Quelldaten aus dem Pool aller vorhandenen Quelldaten in eine Datenbank erfolgt im Rahmen eines Extraktions- und Transformationsprozesses die Entfernung aller patientenidentifizierenden Merkmale, z.B. also von Namen, Adresse, Versicherungsnummer. Das zuvor bereits bestehende Pseudonym wird alleinig mit dem Geschlecht und Geburts- bzw. ggf. Sterbedatum in den Quelldaten belassen. Zudem ist ein weiterer wesentlicher Punkt eine Anonymisierung der Pseudonym-ID der Patietn:innen mithilfe des [ARX Daten-Anonymisierungs-Tools](https://arx.deidentifier.org/). Diese Anonymisierung ist irreversibel.
Die anonymisierten Daten werden in das ANTICOVIS Data Warehouse geladen, welches öffentlich zugänglich ist. Eine Rückverfolgung auf die ursprünglichen Patient:innen und eine Identifizierung ist nur mit erheblichem Aufwand und Zugriff auf nicht-pseudonymisierte Quelldaten möglich.

### 4.2. Bewertung der Risiken für die Rechte und Freiheiten der betroffenen Personen gemäß Abs. 1 und die zur Bewältigung der Risiken geplanten Abhilfemaßnahmen, einschließlich Garantien, Sicherheitsvorkehrungen und Verfahren, durch die der Schutz personenbezogener Daten sichergestellt und der Nachweis dafür erbracht wird, dass diese Verordnung eingehalten wird, wobei den Rechten und berechtigten Interessen der betroffenen Personen und sonstiger Betroffener Rechnung getragen wird.

Gemäß [Erwägungsgrund 75](https://dsgvo-gesetz.de/erwaegungsgruende/nr-75/) der DSGVO ist zu beachten:
"**Die Risiken für die Rechte und Freiheiten natürlicher Personen [...] können aus einer Verarbeitung personenbezogener Daten hervorgehen, die zu einem physischen, materiellen oder **immateriellen Schaden führen könnte**, insbesondere wenn die Verarbeitung zu einer Diskriminierung, einem Identitätsdiebstahl oder -betrug, [...] einem **Verlust der Vertraulichkeit von dem Berufsgeheimnis unterliegenden personenbezogenen Daten**, der unbefugten Aufhebung der Pseudonymisierung oder anderen erheblichen wirtschaftlichen oder gesellschaftlichen Nachteilen führen kann,
wenn die betroffenen Personen um ihre Rechte und Freiheiten gebracht oder daran gehindert werden, die sie betreffenden personenbezogenen Daten zu kontrollieren, wenn personenbezogene Daten, aus denen die rassische oder ethnische Herkunft, politische Meinungen, religiöse oder weltanschauliche Überzeugungen oder die Zugehörigkeit zu einer Gewerkschaft hervorgehen, und genetische Daten, Gesundheitsdaten oder das Sexualleben oder strafrechtliche Verurteilungen und Straftaten oder damit zusammenhängende Sicherungsmaßregeln betreffende Daten verarbeitet werden, wenn persönliche Aspekte bewertet werden, insbesondere wenn Aspekte, die die Arbeitsleistung, wirtschaftliche Lage, **Gesundheit**, persönliche Vorlieben oder Interessen, die Zuverlässigkeit oder das Verhalten, den Aufenthaltsort oder Ortswechsel betreffen, analysiert oder prognostiziert werden, um persönliche Profile zu erstellen oder zu nutzen, wenn personenbezogene Daten schutzbedürftiger natürlicher Personen, insbesondere Daten von Kindern, verarbeitet werden oder **wenn die Verarbeitung eine große Menge personenbezogener Daten und eine große Anzahl von betroffenen Personen betrifft**."

#### 4.2.1. Risikobewertung
* Risiken
Obwohl die DSGVO nicht definiert, was unter einem (Betroffenen-) Risiko zu verstehen ist, liefern die Erwägungsgründe dazu konkretere Hinweise. Oben aufgeführter Erwägungsgrund 75 nennt jedoch hierzu einzelne Datenschutzrisiken, zu denen gehören:
    * Diskriminierung: allenfalls bezüglich Gesundheitsinformationen und Krankenversicherungsinformationen (z.B. Patient:innen können sich nur Basis-Versorgungspläne finanziell leisten).
    * Identitätsdiebstahl oder -betrug: Dies ist in jedem Fall ein ernst zu nehmender Punkt, der auch bezüglich der internen Quelldaten von ANTICOVIS zu beachten ist.
    * Finanzieller Verlust: nicht zutreffend
    * Rufschädigung: nicht zutreffend
    * Verlust der Vertraulichkeit oder Kontrollmöglichkeit von Daten, die dem Berufsgeheimnis unterliegen, von Gesundheitsdaten oder Profiling-Daten (vgl. Art. 4 Abs. 4 DSGVO): zutreffend und zentrales Risiko der internen Quelldaten.

Weiterhin sind für das ANTICOVIS-Projekt anzuführen:

* Datenverlust: Datenverlust von Quelldaten kann zu Dysfunktionalität und Nicht-Auswertbarkeit der Analysen führen. Nachgelagerte Prozesse stehen jedoch nicht in Abhängigkeit zu personenbezogenen Daten, sodass bezüglich des Datenschutzes das Risiko eines Datenverlusts als gering erachtet wird.
* Nach Modulabschluss erfolgt kein Update oder Überprüfung der dokumentierten Codes, sodass eine Kontamination mit Malware oder Schadsoftware möglich sein kann. Die öffentlich zugänglichen Daten bestehen jedoch weiterhin nur in der anonymisierten Form, sodass dieses Risiko als überschaubar erachtet wird, insbesondere unter Berücksichtigung unten genannter Aspekte der Eintrittswahrscheinlichkeit.

Neben den abstrakten Risiken materieller oder immaterieller Schäden ist jedoch für eine realitätsgetreue qualitative Risikobewertung die Einschätzung der Eintrittswahrscheinlichkeit und Auswirkungsschwere aus Patient:innensicht unerlässlich:

* (1) Missbrauchsinteresse - Wahrscheinlichkeit eines Interesses unbefugter Dritter, die Daten bestimmungswidrig, z.B. für Identitätsbetrug, zu nutzen?
* (2) Aufwand, um Schaden herbeizuführen - z.B. in Form der Überwindung technischer Barrieren durch Ausspähen von Zugangsberechtigungen?
* (3) Entdeckungsrisiko - Wahrscheinlichkeit einer Entdeckung eines Missbrauchs durch unbefugte Dritte?
* (4) Verarbeitungshäufigkeit -Wie häufig findet eine Verarbeitung / Übertragung betroffener Daten statt?

Zur Beantwortung dieser Fragen ist eine Einschätzung der Risikoschwere erforderlich. Hierfür führt das [Bayerische Landesamt für Datenschutzaufsicht](https://www.lda.bayern.de/de/risiko.html) folgende Risikoeingruppierung auf:

![image](https://user-images.githubusercontent.com/122311381/216714842-dc14f450-8893-4e46-a6f5-48dcd17ccec8.png)

_Definition Geringes Risiko:_
- Weder die mögliche Schwere des Schadens für den Betroffenen noch die Eintrittswahrscheinlichkeit sind hoch und in Kombination weder mittel noch hoch.
- Bei einer Datenschutzverletzung ohne Risiko (z. B. harmloser Fehlversand innerhalb einer Organisation) muss die Datenschutzaufsichtsbehörde nicht informiert werden.
- Ein Verzeichnis der Verarbeitungstätigkeiten ist (unter Berücksichtigung anderer Faktoren wie z. B. unregelmäßige Verarbeitung) bei geringem Risiko nicht zu erstellen.

_Definition Normales Risiko:_
- Auch bei rechtmäßiger Verarbeitung personenbezogener Daten entstehen Risiken für betroffene Personen, z.B. bei Verarbeitung von Adresslisten.
- Bei der Verarbeitung besonderer Arten personenbezogener Daten, d.h. sensibler Daten, ist das Risiko nicht immer gleich als hoch einzustufen. Die Risiko-Stufe „normal" kann also dort auch erreicht werden wie z. B. bei Angaben zur Religionszugehörigkeit „Römisch-Katholisch" oder der Diagnose eines „Schnupfens" beim Hausarzt.

_Definition Hohes Risiko:_
- Umfasst potentielle Schäden, deren Ausmaß für Rechte und Freiheiten betroffener Personen gravierend und/oder ziemlich wahrscheinlich sind.
- Unter der DSGVO wird dieses Risiko-Level im Verhältnis aller Verarbeitungen eher selten vorkommen. Da ein hohes Risiko aber wesentliche Rechtsfolgen für den Verantwortlichen hat, muss das mögliche Vorkommen eines hohen Risikos zwangsläufig im Blick behalten werden.

**Bewertung von Eintrittswahrscheinlichkeit und Risikoschwere:**
- Die Wahrscheinlichkeit eines Interesses Dritter die personenidentifizierenden Daten für diese wissenschaftliche Fragestellung explizit zu nutzen (1) und dafür den oben beschriebenen erheblichen Aufwand zu betreiben, um diesen Schaden herbeizuführen (2) durch z.B. Ausspähen von Zugangsberechtigungen wird als gering eingeschätzt. Die Wahrscheinlichkeit der Entdeckung eines solchen Missbrauchs durch unbefugte Dritte ist aufgrund einer überwiegenden Dokumentation und Lagerung der öffentlich zugänglichen Dateien mit ausführlicher Versionierung und Nachverfolgungsmöglichkeit auf GitHub eher gering. Dennoch könnte ein Ausspähen von Zugangsberechtigungen ohne Nachverfolgungsmöglichkeit geschehen, sofern die entsprechenden Zugangspfade bekannt sind, sodass (3) als mittelgradig eingeschätzt wird. Die Verarbeitungshäufigkeit der Quelldaten ist sehr gering, da unverschlüsselte personenbezogene Daten lediglich in die zugriffsbeschränkte Datenbank von ANTICOVIS geladen werden. Nach Anonymisierung wird die Verarbeitungshäufigkeit aufgrund der Entkoppelung von identifizierenden Merkmalen und weiterverarbeiteter Informationen nicht mehr als wesentlich für die Eintrittswahrscheinlichkeit eines schädigenden Ereignisses erachtet.
=> Insgesamt wird die Eintrittswahrscheinlichkeit als geringfügig erachtet.
=> Risikoschwereeinschätzung: Es handelt sich prinzipiell um eine Verarbeitung sensibler personenbezogener Daten, deren Risikoschwere gemäß obiger Definition als geringfügig bis überschaubar einzuschätzen ist.

**Zusammenfassend lautet die Risikoeinschätzung nach Risikoanalyse: Geringes Risiko**

Bei einer Datenschutzverletzung ohne Risiko muss demnach die Datenschutzaufsichtsbehörde nicht informiert werden.
Ein Verzeichnis der Verarbeitungstätigkeiten ist entsprechend nicht zu erstellen. Dennoch wird dies im Rahmen des ANTICOVIS-Projekts aufgrund der Lehr- bzw. Lernzwecke durchgeführt und ist unter [GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/%C3%9Cbersicht-GitHub-Repository) sowie dokumentiert im [ANTICOVIS Wiki](https://github.com/Fuenfgeld/DMA2023TeamB/wiki) einsehbar.

#### 4.2.2. Schutzmaßnahmen
Es sind keine weiteren Schutzmaßnahmen erforderlich.

### 4.3. Bewertung der Notwendigkeit und Verhältnismäßigkeit der Verarbeitungsvorgänge in Bezug auf den Zweck

Die oben beschriebenen Verarbeitungsvorgänge der erweiterten Pseudonymisierung und Anonymisierung sind insofern erforderlich, da personenidentifizierende Daten unter keinen Umständen öffentlich zugänglich sein dürfen. Die oben aufgeführten geplanten Verarbeitungsvorgänge werden als verhältnismäßig eingestuft.