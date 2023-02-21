## Archivierung des Projekts

> Daten sollen langfristig und unabhängig vom Datenerzeuger zugänglich, nachnutzbar und nachprüfbar sein.

Ziel des Projektes ist im Sinne der Data Roadmap nach Briney et al. neben der Datenerhebung, -bearbeitung und -auswertung auch eine langfristige Zugänglichkeit und Nachnutzbarkeit der Daten zu gewährleisten.

![Data Roadmap](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/Data_Roadmap_Briney_coloured.png?raw=true)
Nach: Briney et al. 2015. Data Management for Researchers: Organize, maintain and share your data for research success.

### GitHub

Die Archivierung des Projekts, inklusive der Daten und der Skripte erfolgt auf der GitHub Plattform im [GitHub Repositorium](https://github.com/Fuenfgeld/DMA2023TeamB) und [Wiki](https://github.com/Fuenfgeld/DMA2023TeamB/wiki) des ANTICOVIS-Projekts, die eine Versionierung der gesamten Projektdokumentation ermöglicht. Dies erleichtert die Nachverfolgbarkeit - einerseits bei intentionell schadhaften Änderungen durch Sekundärnutzer:innen, andererseits bei Wunsch der Reproduzierbarkeit und Nachvollziehbarkeit von Datenverarbeitung und -analyse durch ebenjene.
Wie bereits ausführlich in der [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenschutzfolgeabsch%C3%A4tzung) diskutiert, werden die [Synthea Quelldateien für den Covid 19-Datensatz](https://github.com/Fuenfgeld/DMA2023TeamB/tree/main/CSV_Data) aus edukativen Gründen vor dem Hintergrund einer synthetischen Population (ohne Bezug zu realen Personen) ebenfalls im GitHub Repositorium des Projekts öffentlich zur Verfügung gestellt und erfahren keine Zugriffsrestriktion. Das Repositorium des Projekts wird auf GitHub nach Abschluss unter einer Creative Commons lizensiert. Die Synthea Quelldaten selbst sind unter einer Apache License 2.0 lizensiert.

### Zudem erfüllt das Projekt durch seiner Nutzung von GitHub (s. oben) sowie nach Abschluss zusätzlich von Dryad (s. unten) die "FAIR"-Kriterien.

**Durch FAIRes Datenmanagement werden unsere Daten**
* effizienter managebar und prozessierbar
* wissenschaftlich verständlich und nachvollziehbar
* referenzierbar
* unabhängig von der Erzeugersoftware
* leichter gefunden
* nutzbar für Folgeprojekte und Fragestellungen

Im Folgenden sind die FAIR-Kriterien im Einzelnen mit Bezug zu unserem Projekt aufgeführt:

### 1. Findable - Auffindbar: 
GitHub ermöglicht es, Daten und Analysen auf einfache und effiziente Weise zu organisieren und zu verwalten. Durch die Verwendung von Repository-Labels und einer gut strukturierten Ordnerstruktur kann sichergestellt werden, dass die hinterlegten Daten und Analysen leicht zu finden sind. Durch die Verwendung von indexierten Schlagworten wie beispielweise DataWarehouse (DWH) oder SNOWMET-CT werden auch die Anforderungen an Suchmaschinenoptimierung (SEO) erfüllt. (Meta-)Daten erhalten ferner eine global eindeutige und dauerhafte Kennung (ID) und werden mit Verweisen auf Codes und anderen korrespondierenden Daten sowie mittels einer durchsuchbaren Ressource indexiert. Das Projekt stellt neben GitHub (Meta-)Daten auf Dryad mittels einer DOI als dauerhafter identifizierender Nummer bei Veröffentlichung nach Projektabschluss bereit.

### 2. Accessible - zugänglich: 
Auf Github können Daten und Analysen öffentlich oder privat geteilt werden. Wenn die Daten öffentlich zugänglich gemacht werden, können andere Nutzer:innen sie anhand ihrer Kennung unter Verwendung eines standardisierten Kommunikationsprotokolls ohne weitere Authentifizierung (außer sensible Daten) oder Autorisierung herunterladen und weiternutzen. Dies unterstützt die Nachvollziehbarkeit und Überprüfbarkeit der Forschungsergebnisse. Dadurch, dass sowohl GitHub als auch Dryad frei zugänglich sind, können auch Nutzer:innen ohne Benutzerkonto auf sämtliche Inhalte der Plattformen zurückgreifen.

### 3. Interoperable - interoperabel: 
GitHub und Dryad unterstützten eine Vielzahl von Datenformaten, einschließlich CSV, JSON, RDF und mehr. Dies bedeutet, dass Nutzer:innen Daten in einem Format speichern können, das für sie am besten geeignet ist, und es trotzdem anderen Nutzer:innen zur Verfügung stellen können, die dasselbe Format verwenden oder es in ein anderes Format konvertieren können. Die im Google Collabaratory eingsetzten Programmiersprachen SQL und Python können auch in anderen Umgebungen ausgeführt werden. Die Interoperabilität wird ferner durch Verwendung von Standard-Terminologien und -Ontologien wie SNOMED-CT oder Rx Norm gefördert.

### 4. Reusable - wiederverwendbar: 
GitHub bietet eine Versionierungsfunktion, die es Nutzer:innen ermöglicht, Änderungen an Daten und Analysen nachzuverfolgen und zu verwalten. Dies bedeutet, dass Nutzer:innen Daten und Analysen jederzeit wiederverwenden können, wenn sie erneut benötigt werden. Alle Daten und Skripte mit Beschreibungen und Quellcode werden auf GitHub sowie Dryad innerhalb des Projekts für die Nachnutzung abgelegt. 

Zusammenfassend bieten GitHub und Dryad eine flexible, effiziente und zuverlässige Plattform für die Archivierung von Forschungsdaten und Analysen, die die FAIR-Kriterien erfüllt. Eine Übersicht mit Vergleich der öffentlichen Repositorien bietet das [Generalist Repository Comparison Chart](https://zenodo.org/record/7189481#.Y_LERXbMI2w).

![FAIR-Prinzipien](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/FAIR.png)

### Dryad Digital Repository
Außerdem erfolgt zum Abschluss des Projekts einer Veröffentlichung und (Langzeit-)Archivierung des GitHub Repositoriums im Forschungsdatenrepositorium [Dryad](https://datadryad.org/stash).
Dryad ist eine non-profit Plattform zur Veröffentlichung wissenschaftlicher Daten und eine Gemeinschaft, die sich für die Verfügbarkeit und routinemäßige Weiterverwendung aller Forschungsdaten im Sinne der o.g. FAIR-Kriterien einsetzt. Dryad basierte ursprünglich auf der quelloffenen DSpace-Repository-Software, die vom Massachusetts Institute of Technology und Hewlett-Packard entwickelt wurde. Im Jahr 2019 wurde Dryad auf eine quelloffene Ruby-on-Rails-Datenveröffentlichungsplattform namens Stash migriert. 2019 kündigte Dryad zudem eine Partnerschaft mit dem vom CERN betriebenen Daten-Repositorium Zenodo an, um gemeinsam neue Lösungen zu entwickeln, die sich auf die Unterstützung der Arbeitsabläufe von Forschern und Verlegern sowie auf Best Practices in der Software- und Datenkuratierung konzentrieren.
Im Dryad Repositorium können Forschungsdaten unabhängig vom Forschungsfeld und Förderung in beliebigen Formaten gespeichert und veröffentlicht werden. Auch Metadaten können bei Upload der Daten angegben werden. Sie können wiederum in standardisierten Formaten exportiert werden (DataCite, schema.org). Sensitive Daten (nicht pseudo- bzw. anonymisierte Inhalte mit personenidentifizierenden Merkmalen) werden dabei nicht hochgeladen, da die Einschränkung besteht, dass hochgeladene Inhalte nicht den Datenschutz oder das Urheberrecht verletzen bzw. gegen Vertraulichkeits- oder Geheimhaltungsvereinbarungen verstoßen dürfen.
Es können dabei Datensätze von bis zu 300 GB Umfang hochgeladen werden. Dryad ist unter Creative Commons lizensiert. Die Daten werden für die Lebensdauer des Repositoriums, d.h. - den Regeln zur guten wissenschaftlichen Praxis der DFG folgend - für mindestens 10 Jahre aufbewahrt. Es handelt sich um ein Core Trust Siegel-zertifiziertes Merritt-Repositorium mit Speicherung in den USA und der EU: im San Diego Supercomputing Center, DANS und Zenodo.