The MIMIC tables that are derived from `mimic_icu`. Mappings include:
| MIMIC Table | FHIR Resource |
|--- |---|
|icu_stays|MimicEncounterICU|
|inputevents|MimicMedicationAdministrationICU|
|chartevents|MimicObservationChartevents|
|datetimeevents|MimicObservationDatetimeevents|
|outputevents|MimicObservationOutputevents|
|procedureevents|MimicProcedureICU|

## Table Assumptions
### MimicObservationChartevents
- There are 15 duplicate rows in the `chartevents` table, need to handle these since FHIR resources are built with UUID based on unique entries