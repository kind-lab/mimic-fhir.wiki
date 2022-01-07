# FHIR Table Structure
The FHIR tables in mimic_fhir all follow the same structure.

Name | Postgres data type
---- | ----
`id` | uuid
`fhir` | jsonb

## Column details
### `id`
A deterministic uuid5, that can be referenced between FHIR resources.

### `fhir`
The FHIR resource content in JSON format. The `fhir` column is used when extracting the FHIR resource from Postgres into a JSON file.

# MIMIC to FHIR mappings
A combination of MIMIC tables were mapped to each FHIR resource:
FHIR Resource | MIMIC Tables
---- | ----
Condition | diagnsosis_icd
Encounter | admissions, icustays
Medication | prescriptions
MedicationAdministration | emar, inputevents
MedicationRequest | pharmacy
Observation (more subprofiles will be created) | datetimeevents, chartevents, outputevents
ObservationLabs | labevents
ObservationMicro | microbiology
Patient | patients
Procedure | procedures_icd, procedureevents


# FHIR Resource Details
## Condition
The diagnosis_icd table from MIMIC is used as source for the Condition resource.

### Variables used to generate UUID
For diagnosis_icd, `hadm_id`, `seq_num`, and `icd_code`were used to generate the uuid.

### Assumptions
- ClinicalStatus all set to "active".
- Category all set to "encounter-diagnosis".

## Encounter
Both admissions and icustays were used to generate the Encounter resource. Distinct namespaces were used to generate the uuids for the two tables to avoid overlap in uuids.

### Variables used generate UUID
For admissions, `hadm_id` was used to generate the uuid.

For icustays, `stay_id` was used to generate the uuid.

### Assumptions
- Status is fixed as 'finished'. 
- Encounters generated from icustays have a "partOf" variable that point to the encounters generated from the admissions table.

## Medication
MIMIC does not have one data table for medications so distinct medications were derived from the prescriptions table. 

## Variables used to generate UUID
For single medications, the `ndc` was used if available, if not the `drug_id` from `fhir_etl.map_drug_id` was used.
For medication mixes, the `pharmacy_id` was used.

### Assumptions
- NDC was used as a primary identifier because GSN allows for multiple entries for the same medication
- Medication without an NDC were assigned a drug_id in the fhir_etl.map_drug_id process
- Medication mixes were included in this resource since MedicationRequest and MedicationAdministration only allow references to one Medication per event.
- Medication `status` variable set to fixed value 'completed'.

## MedicationAdministration
The two MIMIC tables emar and inputevents are used to generate MedicationAdministration. Distinct namespaces were used to generate the uuids for the two tables to avoid overlap in uuids.

### Variables used to generate UUID
For emar, `emar_id` was used.

For inputevents, `stay_id`, `order_id`, and `itemid` were used.

### Assumptions
- emar
  - Pulling in emar_detail information only for parient_field_ordinal=NULL (has information all in one row vs broken into multiple).
  - Dosage pulled from MIMIC's dose_due vs dose_given.
  - Rate pulled from MIMIC's infusion_rate.
- inputevents
  - For resources generate using inputevents there were no real mapping to medications found in pharmacy/prescription.

## MedicationRequest
The MIMIC pharmacy table was used to generate medication requests in FHIR.

### Variables used to generate UUID
The `pharmacy_id` was used.

### Assumptions
- MedicationRequest `intent` set to a fixed value 'order'

## Observation
MIMIC's chartevents, datetimeevents, and outputevents tables were used to generate the Observation resource. Subprofiles of the Observation resource will need to be created to fully capture and validate the information in the tables.

### Variables used to generate UUID
For chartevents, `stay_id`, `charttime`, `itemid`, and `value` were used.
For datetimeevents, `stay_id`, `charttime`, `itemid` were used.
For outputevents, `stay_id`, `charttime`, `itemid` were used.

### Assumptions
- chartevents
  - No real primary key, so had to use `value` column in uuid creation which will ensure distinct uuids.
- Observation `category` set to d_items `category` (will need to be concept mapped later).
- Observation `code` is set to d_items itemid and label (again will need to be concept mapped later).

## ObservationLabs
The labevents table is used to generate the ObservationLabs resource.

### Variables used to generate UUID
The `labevent_id` was used.

### Assumptions
- Observaiton `effectiveTime` using charttime, not storetime (there was a note that chartime is significantly earlier than the result so may not be as useful as it seems).
- Observation `issued` is storing MIMIC `storetime` when avaialble.
- Observation `status` set to 'final' for all observations.
- Observaiton `category` set to 'laboratory' for all observations.

## ObsevationMicro

