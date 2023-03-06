Vor dem Hintergrund der unter [Datenanalyse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenanalyse) beschriebenen Überlegungen und Herangehensweisen konnten nun die im Folgenden aufgeführten Forschungsergebnisse im ANTICOVIS-Projekt erlangt werden.
Nach einer initialen Analyse der Demographie, wird im Einzelnen auf die Forschungsfrage bzw. formulierten Hypothesen eingegangen.
Zu den Ausführungen der Ergebnisse soll eine klinisch-wissenschaftliche ergänzende Einschätzung für die Ergebnisinterpretation und adäquate Information der Sekundärnutzer:innen angeführt werden.
Bei Interpretation der Ergebnisse ist zu beachten, dass die Quelldaten synthetischer Natur sind und somit reale klinische Zusammenhänge nicht adäquat abgebildet werden könnten. Dennoch können auf Basis der erzielten Ergebnisse bzw. Antworten auf die gestellten Hypothesen Implikationen für eine fiktive Population gezogen werden. Wir bitten die folgenden Ausführungen in diesem Zusammenhang zu betrachten.

## Vorab: Hintergrund der Fragestellung und Hypothesen
Wie unter [Fragestellung und Hypothesen](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Fragestellung-und-Hypothesen) beschrieben, ist Covid 19 eine ansteckende Krankheit, die durch das neuartige Coronavirus SARS-CoV-2 verursacht wird. Die Mehrheit der Infizierten hat milde bis moderate Symptome, aber ein kleiner Teil der Patient:innen kann schwer erkranken und sogar sterben. Die Schwere der Erkrankung hängt von verschiedenen Faktoren ab, einschließlich Alter, Geschlecht, Vorerkrankungen und Immunstatus.

Immunthrombose ist ein Zustand, bei dem Blutgerinnsel in kleinen Gefäßen des Körpers auftreten, was zu einer Verstopfung und Durchblutungsstörung führt. Dies kann zu einer Schädigung von Organen führen. Vor dem Hintergrund der pandemischen SARS-CoV2-Situation konnte in Untersuchungen anderer Forschungsgruppen nachgewiesen werden, dass eine SARS-CoV2-Infektion als biopathologische Grundlage das Phänomen der Immunthrombose aufweist: Immunthrombose beschreibt einen in Gefäßen ablaufenden krankhaften Prozess in Form eines Zusammenspiels von Thrombosierung sowie Entzündung. Hierbei scheinen sich beteiligte Immunzellen, interzelluläre inflammatorische Signalmoleküle wie auch gerinnungsspezifische Faktoren gegenseitig zu beeinflussen und zu potenzieren. Das Resultat dieser COVID-19-induzierten Koagulopathie kann ein schwerer Krankheitsverlauf, z.B. in Form von thromboembolischen pulmonalen Komplikationen und in letzter Instanz auch der Notwendigkeit einer Behandlung an Herz-Lungen-Maschine sein. Immunthrombose ist demnach insbesondere bei schwer erkrankten Patient:innen aufzufinden.

Blutverdünnende Medikamente werden eingesetzt, um die Bildung von Blutgerinnseln zu verhindern und das Risiko von Thrombosen zu reduzieren. Diese Medikamente können bei der Behandlung von Covid 19-Patienten eingesetzt werden, insbesondere bei schwer erkrankten Patient:innen, um das Risiko einer Immunthrombose zu verringern. Die Verwendung von blutverdünnenden Medikamenten kann dazu beitragen, das Risiko einer Schädigung von Organen zu verringern und die Überlebenschancen zu verbessern.

> **Für jede Abbildung ist der Codeblock verlinkt. Es ist hier jedoch zu beachten, dass bei Sichtung bzw. Versuch des Nachvollziehens einzelner Codeblöcke das aufeinander aufbauende Prinzip des Codes gemäß Beschreibung im Wiki-Eintrag Datenanalyse im Unterkapitel [Schritte der Datenanalyse im ANTICOVIS-Skript](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Datenanalyse#schritte-der-datenanalyse-im-anticovis-skript) gilt.**

## Demographische Daten der Covid19-Population

### Gesamtzahl der von Covid 19 betroffenen Patient:innen und Übersicht der Antikoagulation
* In der zugrundeliegenden Population konnten 865 Patient:innen mit der Diagnose "Covid 19" identifiziert werden.
* Davon erhielten 182 Patient:innen blutverdünnenden Medikamente; 683 Patient:innen erhielten keine oder eine andere, nicht blutverdünnende Medikation.
* Unter den blutverdünnenden Medikamenten wurden 107 Patient:innen mit Heparinen, 49 Patient:innen mit Thrombozytenaggregationshemmern und 33 Patient:innen mit Vitamin K-Antagonisten therapiert.**

### Geschlechterverteilung der Covid 19-Patient:innen
* Es liegt eine Geschlechterverteilung von 430 Männern zu 435 Frauen vor. Dies entspricht einer gleichmäßigen Geschlechterverteilung (p-Wert 0,139).
* Die Geschlechterverteilung zwischen mit blutverdünnenden Medikamenten behandelten Patient:innen versus nicht behandelten Patient:innen ist vergleichbar.

![Geschlechterverteilung](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Ergebnisse/Geschlechtsverteilung_Covid19.png)

Siehe auch [Codeblock für Abbildung Geschlechterverteilung](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamB/blob/main/Codes/DWH_Analysis.ipynb#scrollTo=gjmk0rMU_fD5&line=1&uniqifier=1).

### Altersverteilung der Covid 19-Patient:innen
* Die Altersverteilung unbehandelter Covid 19-Patient:innen zeigt Populationsspitzen in eher jüngeren Jahren, betont um das 15.-35. Lebensjahr. Insgesamt spiegelt sich, wie auch aus der Geschlechterverteilung oben, wider, dass die Anzahl unbehandelter Patient:innen deutlich größer ist, als die der behandelten Patient:innen. Schaut man sich die im Histogramm überlagerten behandelten Patient:innen an, so werden Populationsspitzen eher um das 50.-75. Lebensjahr verortet. Dieser Unterschied in der Altersverteilung zwischen behandelten und unbehandelten Patient:innen ist mit p < 0,05 signifikant.

![Altersverteilung](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Ergebnisse/Altersverteilung_Covid19.png)

Siehe auch [Codeblock für Abbildung Altersverteilung](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamB/blob/main/Codes/DWH_Analysis.ipynb#scrollTo=vUqO_AIEhV9l&line=4&uniqifier=1).

Ein Grund für den signifikanten Unterschied kann einerseits die große Differenz in der Anzahl behandelter versus nicht behandelter Patient:innen liegen. Andererseits - und hier gilt es zu beachten, dass explizit mit "behandelt" solche Patient:innen unter Antikoagulation selektiert wurden - ist aufgrund vieler Komorbiditäten die Behandlung mit blutverdünnenden Medikamenten im Alter deutlich häufiger als in jungen Jahren. Leider lässt der Quelldatensatz zu den Komorbiditäten der Patient:innen keine entsprechende Auswertung zur Verifizierung dieser Vermutung zu.

---

## **Hypothese 1:** Patient:innen mit Antikoagulation weisen im Vergleich zu nicht-antikoagulierten Patient:innen einen leichteren klinischen Covid 19-Erkrankungsverlauf auf.

Die Schwere des Erkrankungverlaufs wurde nach einem Grading-System bestimmt, unterdessen mit 1-5 ein zunehmender Schweregrad anhand von Symptomen und Prozeduren beschrieben ist. Bei mehreren Prozeduren oder dokumentierten Symptomen pro Patient:in wird jeweils der höchste Schweregrad gewählt, um eine korrekte Einteilung zu ermöglichen.

Im untenstehenden Balkendiagramm sind mit Antikoagulation behandelte und unbehandelte Patient:innen nach Schweregradeinteilung aufgelistet.

![Verteilung Schweregrade](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Ergebnisse/Covid19_Schweregrad_Behandlungsstatus.png)

Siehe auch Codeblock für [Schweregrad von Covid Patient:innen nach Behandlungsstatus](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamB/blob/main/Codes/DWH_Analysis.ipynb#scrollTo=gjmk0rMU_fD5&line=1&uniqifier=1).

* Es fällt hierbei auf, dass insgesamt leichte Schweregrade häufiger waren als ein schwerer Erkrankungsverlauf.** Dies gibt die in der Literatur beschriebenen Häufigkeiten wieder.
* Schlüsselt man nun die Schweregradeinteilung nach Patient:innen mit blutverdünnender Medikation versus keine blutverdünnende Medikation auf, kann ein signifikanter Unterschied (p < 0,05) zwischen diesen beiden Gruppen festgestellt werden: In der fiktiven Population weisen Patient:innen mit blutverdünnender Medikation eine signifikant höhere Erkrankungsschwere auf.

> **Hypothese 1 kann somit widerlegt werden.**

Ein möglicher Grund für dieses Ergebnis kann das synthetische Naturell der Quelldaten darstellen, welches keine natürlichen bzw. physiologischen und biopathologischen Beziehungsgefüge widerspiegelt, sondern lediglich Daten artifiziell generiert.
Ein weitere Grund für dieses Ergebnis könnte sein, dass - wie oben beschrieben - die Patient:innen mit Antikoagulation signifikant älter sind und deutlich mehr Komorbiditäten haben könnten als unbehandelte Patient:innen. Komorbiditäten werden als relevanter Faktor für die Covid 19-Erkrankungsschwere erachtet. Leider lässt sich der Grad und die Art der Komorbiditäten für die Patient:innen nicht aus den Quelldaten gewinnen bzw. diese Begründung daher nicht verifizieren. 

---
## **Hypothese 2:** Heparinderivate sind mit einem besseren klinischen Covid 19-Verlauf als andere Antikoagulantien assoziiert.

Unter den betrachteten Antikoagulantien sind (1) Heparinderivate, (2) Vitamin K-Antagonisten und (3) Thrombozytenaggregationshemmer zu nennen. Anbei folgt eine Heatmap des Schweregrads einer Covid 19-Erkrankung in Abhängigkeit von der Art der Antikoagulation (1-3) bzw. ohne Antikoagulation (0).
Mittels Farbkodierung ist der Schweregrad der Covid-Erkrankung dargestellt. Zunächst sieht man eindeutig den zuvor beschriebenen signifikant leichteren Schweregrad bei unbehandelten Patient:innen (hier unter "0") durch hellere bzw. Türkisfarbtöne.

![Heatmap Schweregrad vs. Antikoagulation](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Ergebnisse/Heatmap_Antikoagulation_Schweregrad_Covid19.png)

Siehe auch Codeblock für [Heatmap Schweregrad vs. Antikoagulation](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamB/blob/main/Codes/DWH_Analysis.ipynb#scrollTo=HBmr9kmL7zRb&line=4&uniqifier=1).

Auf die behandelten Patient:innen unter "1", "2" und "3" blickend, konnte festgestellt werden:

* Der Schweregrad der Erkrankung bei Patient:innen, welche mit Heparinderivaten behandelt worden sind, ist signifikant höher (p-Wert < 0,05), als der Patient:innen, welche mit anderen Antikoagulantien behandelt worden sind.

> **Hypothese 2 kann somit widerlegt werden.**

Der Grund für das oben beschriebene Ergebnis kann wiederum das synthetische Naturell der Quelldaten darstellen, welches keine natürlichen bzw. physiologischen und biopathologischen Beziehungsgefüge widerspiegelt, sondern lediglich Daten artifiziell generiert.
Zudem ist anzuführen, dass die Anzahl der antikoagulierten Patient:innen ungleich ist: Unter den blutverdünnenden Medikamenten wurden 107 Patient:innen mit Heparinen, 49 Patient:innen mit Thrombozytenaggregationshemmern und 33 Patient:innen mit Vitamin K-Antagonisten therapiert. Hierin könnten Verzerrungen in der Auswertungen begründet liegen.

# Abschließende Einschätzung und Bewertung der Fragestellung

Zusammenfassend lässt sich sagen, dass Covid 19 eine ansteckende Krankheit ist, die bei einem kleinen Teil der Patienten schwer verlaufen kann. Die Immunthrombose ist ein Zustand, der bei Covid 19-Patient:innen auftreten kann und das Risiko einer Schädigung von Organen erhöht.
Entgegen der initial erwarteten wissenschaftlichen Hypothese, konnte in diesem Projekt klar gezeigt werden, dass blutverdünnende Medikamente in der betrachteten fiktiven Population mit einem schwereren Verlauf und folglich auch mit schlechteren Überlebenschancen verbunden sind. Besonders schwer ist der Verlauf bei Patient:innen unter Medikation mit Heparinderivaten.
Es ist wichtig zu beachten, dass jeder Patient individuell betrachtet werden muss und dass Ärzte die beste Vorgehensweise für die Behandlung bestimmen sollten. Dennoch kann aus diesen Ergebnissen für eine fiktive Population hergeleitet werden, dass bei Covid 19 Erkrankung nicht empfohlen werden sollte, eine gleichzeitige Antikoagulation zu verabreichen, insbesondere nicht mit Heparinderivaten.
In der Analyse sind zahlreiche Limitationen zu beachten, hierzu zählen die oben diskutierte Möglichkeit der Komorbiditäten in behandelter versus unbehandelter Population sowie der fiktive und damit ggf. nicht realitätsgetreue biologische bzw. biopathologische Zusammenhang hinter den Quelldaten.

