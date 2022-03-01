# FHIR Microbiology
The MIMIC data is mapped into three microbiology profiles in FHIR. The microbiology framework is:
- Test: The test being completed
- Organism: The organism the test is completed on
- Susceptibility:The organisms antibiotic susceptibility result 

In FHIR the test->organism->susceptibility framework becomes ObservationMicroTest->ObservationMicroOrg->ObservationMicroSusc. Each of the profiles is based on the US Core [ObservationLabs profile](https://www.hl7.org/fhir/us/core/StructureDefinition-us-core-observation-lab.html).

## Notes for ObservationMicroTest
The primary information stored in the test profile is the test id, timing, and references to ObservationMicroOrg

Notes
- The time stored in fhir, `effectiveDateTime`, is the `charttime` from MIMIC. This is the time the specimen was collected
- There are tests with no links to organisms. These tests are kept since they specify why the test could not be completed. The majority of the time this is a simple as no growth occuring. The `comments` column from *microbiologyevents* is pulled in as `valueString` to provide a value for the tests with no organism
- specimen is stored here

## Notes for ObservationMicroOrg

## Notes for ObservationMicroSusc