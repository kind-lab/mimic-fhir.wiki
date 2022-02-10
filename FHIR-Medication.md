# FHIR Medication
Medication in FHIR is organized into 4 resources
- *Medication*: Stores all medications and medication mixes. 
- *MedicationRequest*: Any prescription or order for medication is stored here.
- *MedicationDispense*: Pharmacy or in hospital dispensation of medication
- *MedicationAdministration*: The actual administration of the requested/dispensed medication

The hospital medicine workflow prescribe -> dispense -> administer in FHIR becomes:  MedicationRequest -> MedicationDispense -> MedicationAdministration.

## Mapping MIMIC medication tables to FHIR
 TO DO


## Medication codes/identifier
- In *emar* when there is no reference to medication, the poe order_type is used. This is for IV/TPN primarily. There are ~1,300,000 *emar* events with null medication and all but 46 are IV/TPN.




