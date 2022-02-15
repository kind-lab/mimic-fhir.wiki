# FHIR Medication
Medication in FHIR is organized into 4 resources
- *Medication*: Stores all medications and medication mixes. 
- *MedicationRequest*: Any prescription or order for medication is stored here.
- *MedicationDispense*: Pharmacy or in hospital dispensation of medication
- *MedicationAdministration*: The actual administration of the requested/dispensed medication

The hospital medicine workflow prescribe -> dispense -> administer in FHIR becomes:  MedicationRequest -> MedicationDispense -> MedicationAdministration.

## Mapping MIMIC medication tables to FHIR
 TO DO


## MediationRequest Notes
The primary identifier for medicationRequest is pharmacy_id, but if not present the poe_id is used.

There are two main types of medicationRequest, hosp and icu coming from MIMIC. The tables used for each are:
- hosp tables
  - *prescriptions*: This is the primary source for medicationRequest
  - *pharmacy*: The pharmacy table supplements the prescriptions table with some timing information for the prescription
  - *emar*: Medication usage starts with a medicationRequest, but sometimes in emar there is no link to a pharmacy_id. In this case the medication is already present in the emar table (often basic IV meds). This accounts for about ~4 million med requests
  - *poe*: There are about ~150,000 emar events that have no pharmacy_id, and no medication specified. In these cases the poe order specifies the majority of the time (other than ~50) that IV/TPN is being used. A basic medicationRequest resource is made with IV/TPN as the medication requested. 
    - BUT the IV events have lots of different medication being delivered... some `product_description` are filled in *emar_detail*. Maybe these events just don't have a medication request. If no pharmacy/prescriptions then no medicationRequest? Since it is more of a direct medicationAdministration
- icu tables
  - *inputevents*



Remaining issues/to do:
- No clear way to set source table for information. Would be nice to say that the poe table was the source for the request or the prescriptions table was the source. Need to look more into Provenance
- What to do with emar events with no pharmacy_id or medication? Currently no medication request
- `dose_val_rx` from *prescriptions* contains ranges and some free text (ie to, mg, various units). Can grab lower ranges but for free text ones potentially just omit for now

 


## Medication codes/identifier
- In *emar* when there is no reference to medication, the poe order_type is used. This is for IV/TPN primarily. There are ~1,300,000 *emar* events with null medication and all but 46 are IV/TPN.





