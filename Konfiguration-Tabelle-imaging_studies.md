### Tabelle _imaging_studies_

Die Quelldatei im Covid19 Datensatz enthält hierzu keine Daten.
Instance UID und Procedure Code sind nicht Teil der Datenbank z.B. bei anderen Erkrankungsdatensätzen wie Allergien.

  | Spaltenname | Datentyp | Erforderlich? | Beschreibung
-- | -- | -- | -- | --
  | Id | UUID | true | Non-unique identifier of the imaging study. An imaging study may have multiple rows.
  | Date | iso8601 UTC Date (yyyy-MM-dd'T'HH:mm'Z') | true | The date and time the imaging study was conducted.
🗝️ | Patient | UUID | true | Foreign key to the Patient.
🗝️ | Encounter | UUID | true | Foreign key to the Encounter where the imaging study was conducted.
  | Series UID | UUID | true | Imaging Study series DICOM UID.
  | Body Site Code | String | true | A SNOMED Body Structures code describing what part of the body the images in the series were taken of.
  | Body Site Description | String | true | Description of the body site.
  | Modality Code | String | true | A DICOM-DCM code describing the method used to take the images.
  | Modality Description | String | true | Description of the modality.
  | Instance UID | UUID | true | Imaging Study instance DICOM UID.
  | SOP Code | String | true | A DICOM-SOP code describing the Subject-Object Pair (SOP) that constitutes the image.
  | SOP Description | String | true | Description of the SOP code.
  | Procedure Code | String | true | Procedure code from SNOMED-CT.

