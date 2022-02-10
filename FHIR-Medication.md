# FHIR Medication
Medication in FHIR is organized into 4 resources
- *Medication*: Stores all medications and medication mixes. 
- *MedicationRequest*: Any prescription or order for medication is stored here.
- *MedicationDispense*: Pharmacy or in hospital dispensation of medication
- *MedicationAdministration*: The actual administration of the requested/dispensed medication

The hospital medicine workflow prescribe -> dispense -> administer in FHIR becomes:  MedicationRequest -> MedicationDispense -> MedicationAdministration.

## Mapping MIMIC medication tables to FHIR





