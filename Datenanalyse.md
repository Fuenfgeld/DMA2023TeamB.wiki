## Einleitung Datenanalyse
Die Datenanalyse basiert auf dem [ANTICOVIS Datawarehouse](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Codes/ETL_and_Implementing_DWH.ipynb), in welchem bereits die im [ANTICOVIS Star-Schema](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/StarSchema_ANTICOVIS_v2.jpg) hinterlegten Tabellen geladen wurden.

Zur Übersicht wird das Star-Schema hier nochmals aufgezeigt:

![Star-Schema](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/StarSchema_ANTICOVIS_v2.jpg)

Die in den Spalten "COV_GRADING" und "MED_CLASSIFICATION" hinterlegten Ziffern bzw. deren Code-Korrespondenzen wurden genauer unter [Externe Daten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation#externe-daten) erläutert.

Obwohl die [Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Ergebnisse) didaktisch strukturiert wurden, ist im Rahmen der Datenanalyse ein differenziertes initiales Vorgehen auf Basis des Codes erforderlich gewesen. Die einzelnen Schritte werden im Folgenden erläutert.

## Schritte der Datenanalyse im ANTICOVIS-Skript

* Überprüfung der Tabellen im DWH inkl. Anzeigen der Attributinformationen und Darstellung der Faktentabelle bzw. ihrer Spalten zur Überprüfung der geladenen Daten.
* Anweisung zur Selektion von Patient:innen, bei denen Covid 19 diagnostiziert wurde mit "all_patients_that_had_covid" aus der Faktentabelle über "conditions_code = 840539006".
* Diese Patient:innen werden sodann nach Behandlung grob aufgeschlüsselt: Darstellung der Patient:innen ohne Antikoagulation (MED-CLASSIFICATION "0") bzw. mit Antikoagulation (MED_CLASSIFICATION "!= 0")
* Abfrage der Schweregrade des Covid 19-Verlaufs für jede Patient:in über jeweils maximale COV_GRADING Ziffer pro Pat. (Rationale: Eine Patient:in mit mehreren Ziffern weist den Schweregrad der höchstgenannten Ziffer auf).
* Erstellen einer zusammengesetzten Tabelle (JOINS über patients_ID) über das Data Frame, indem zunächst eine Covid 19 Erkrankungsspalte generiert wird, die eine eindeutige Differenzierung der einzelnen Patient:innen erlaubt (distinct_patients) sowie den Schweregrad und Antikoagulationsstatus angibt.
* Letztere Operation ermöglichst die Darstellung der Verteilung der Schweregrade nach Behandlungsstatus der Patient:innen (PMG-Tabelle im Skript). Es kann somit
    * ein Barplot der Schweregrade behandelter und unbehandelter Patient:innen,
    * eine behandlungsabhängige Darstellung der Geschlechterverteilung
    * und Altersverteilung der Covid 19-Population (wobei ja bereits vorher eine allgemeine Darstellung der Geschlechterverteilung möglich gewesen wäre, diese aber eben erst nach Erstellung der PMG-Tabellenübersicht möglich wurde) sowie
    * eine Aufteilung der Schweregrade stratifiziert nach Art der Antikoagulation (Heparinderivate, Thrombozytenaggregationshemmer und Vitamin K-Antagonisten) in Form einer Heatmap erzeugt werden.
* Die o.g. Darstellungen erfolgen mit Entsprechenden Berechnungen und Prüfen des Signifikanzniveaus, d.h. wo zutreffend z.B. über Chi-Quadrattest oder t-Test.


## Verweis zum Datenanalyse-Skript des ANTICOVIS-Projekts

Das Skript zur Datenanalyse umfasst die genannten Prozesse inkl. Codes und Erklärungen und ist im [ANTICOVIS Git-Repositorium](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Codes/Auswertung_DWH.ipynb) hinterlegt.
