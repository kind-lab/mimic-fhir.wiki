The [MIMIC-ED](https://physionet.org/content/mimic-iv-ed/2.0/) tables were integrated into the mimic-fhir project.

Below are the new fhir resources and the decisions and assumptions that went into them:

### MimicMedicationStatement
- Derived from the `medrecon` table
- Decisions
  - Missing values removed? There are rows that have name=*, gsn=0, and ndc=0. So no value added for them. Could add data absent reason 
    - 91 values have everything missing
    - ~12,000 values have gsn/ndc missing with a name=*<name>
    - There are entries that have the same charttime and name, but DIFFERENT gsn/ndc...
