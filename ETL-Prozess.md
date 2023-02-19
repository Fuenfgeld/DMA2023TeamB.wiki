In diesem Kapitel haben wir den ETL-Prozess des ANTICOVIS-Projekts dokumentiert.

![ETL_Schema_ANTICOVIS](https://github.com/Fuenfgeld/DMA2023TeamB/blob/main/Darstellungen/ETL_Schema_ANTICOVIS.jpg)
*_modifiziert nach [Artha Solutions](https://www.thinkartha.com/blog/etl-processes-helps-you-uncover-business-intelligence/)_


1. Zunächst beschreiben wir in [Präliminäre Datenexploration und Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Pr%C3%A4limin%C3%A4re-Datenexploration-und-Datenqualit%C3%A4t) unsere Datenexploration des Datenstatzen in der Quelldatenbank mit unseren Überlegungen hinsichtlich Datenstrukturen und Datenqualität sowie unsere Extraktion von Merkmalen für das geplante Data Warehouse.
2. Anschließend beschreiben wir den [Transformationsprozess der extrahierten Daten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation) und die Konzeption der Fakten- und Dimensionstabellen für das geplante Data Warehouse. Ebenso ist in diesem Subkapitel das entworfene [Star-Schema](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation#etl-star-schema) unseres Data Warehouses aufgeführt.
3. In dem Subkapitel [Externe Daten](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation#externe-daten) ist unsere Literaturrecherche bzw. die nähere Erläuterung der Schweregradeinstufung (Grading) der Covid19 Symptom- und Prozedurendaten aufgeführt. Ebenfalls ist hier die Erläuterung der Klassifikation der Medikation des Quelldatensatzes zu finden.
4. In dem Subkapitel ["Pseudonymisierung"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation#pseudonymisierung-der-patienten-id) wird die Methode der Pseudonymisierung der Pseudonym-ID der Patient:innen näher erläutert.
4. Die einzelnen Mapping-Tabellen sind zur benutzerfreundlichen Übersicht ebenfalls dokumentiert und unter den folgenden Links direkt abrufbar:
    * [Mapping-Faktentabelle "f_erkrankungsverlauf"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Faktentabelle-%22f_erkrankungsverlauf%22)
    * [Mapping-Dimensionstabelle "d_patients"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_patients%22)
    * [Mapping-Dimensionstabelle "d_devices"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)
    * [Mapping-Dimensionstabelle "d_medications"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)
    * [Mapping-Dimensionstabelle "d_procedures"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)
    * [Mapping-Dimensionstabelle "d_conditions"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)
5. Abschließend beschreiben wir in diesem Kapitel die [Implementation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Implementation-in-ANTICOVIS-Data-Warehouse) bzw. das Laden der transformierten Daten in das ANTICOVIS Data Warehouse.