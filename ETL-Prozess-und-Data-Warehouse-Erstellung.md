Diese datenverarbeitende Phase umfasste den ETL-Prozess sowie die Erstellung des Data Warehouses des ANTICOVIS-Projekts.

Die in die zuvor in die ANTICOVIS Quelldatenbank geladenen Daten wurden weiter exploriert und hinsichtlich ihrer Datenqualität analysiert. Es wurde sich dabei auf die für unsere Hypothesenbeantwortung relevanten Quelldaten (COVID-19 Datensatz) sowie darin entsprechende Tabellen konzentriert.
Neben dem Verfassen eines Star-Schemas und Mapping-Tabellen ist in diesem Wiki-Kapitel auch die Implementation der Daten in das ANTICOVIS Data Warehouse beschrieben.
Im Einzelnen besteht das Kapitel des ETL-Prozesses aus folgenden Unterkapiteln:

* [Präliminäre Datenexploration und Datenqualität](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Pr%C3%A4limin%C3%A4re-Datenexploration-und-Datenqualit%C3%A4t)
* [Star-Schema, externe Daten und Datentransformation](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Star-Schema,-externe-Daten-und-Datentransformation)
[Mapping-Faktentabelle "F_ANTICOVIS"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Faktentabelle-%22F_ANTICOVIS%22)

    * [Mapping-Dimensionstabelle "d_patients"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_patients%22)
    * [Mapping-Dimensionstabelle "d_devices"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensiontabelle-%22d_devices%22)
    * [Mapping-Dimensionstabelle "d_medications"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Tabelle-%22d_medications%22)
    * [Mapping-Dimensionstabelle "d_procedures"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_procedures%22)
    * [Mapping-Dimensionstabelle "d_conditions"](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Mapping-Dimensionstabelle-%22d_conditions%22)
* [Implementation in ANTICOVIS-Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamB/wiki/Implementation-in-ANTICOVIS-Data-Warehouse)
