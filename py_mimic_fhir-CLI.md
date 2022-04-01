# py_mimic_fhir CLI
The py_mimic_fhir package is best run using the command line interface (CLI). Individual functions can be run in the tests folder using pytest, but for normal runs the CLI should be used.

## py_mimic_fhir modes
There are three modes:
1. `validate` - Allows the user to validate N patients
    - `--num_patients` specifies number of patients to validate.
    - `--export` allows user to export resources after validation completes.
    - `--export_limit` specifies the limit of resources exported. If not specified will export all resources.
2. `export` - Allows the user to export resources to file. 
    - `--export_limit` specifies the limit of resources exported. If not specified will export all resources.
3. `terminology` - Generate CodeSystems and ValueSets for the latest MIMIC version
    - `--version` specifies the version of the terminology. This should be synced up with the MIMIC-IV version
    - `--status` specifies the status either as draft or complete. Defaults to complete

A couple example calls:
- Validation call: `py_mimic_fhir validate --num_patients 5`
- Validation call with export: `py_mimic_fhir validate --num_patients 5 --export`
- Export all: `py_mimic_fhir export`
- Export limited amount: `py_mimic_fhir export --export_limit 1`
- Terminology call: `py_mimic_fhir terminology --version 0.4 --status complete` 

## py_mimic_fhir environement variables
Along with the main arguments that the user enters, there are expected environment variables. The user should export all environment variables found in their *.env* to the bash using `export $(grep -v '^#' .env | xargs)`. The variables pulled into py_mimic_fhir are:
| Argument  | Environment variable  |  Notes |
|---|---|---|
| --sqluser | SQLUSER | The SQL database username |
| --sqlpass | SQLPASS | The SQL database password |
| --dbname_mimic | DBNAME_MIMIC | The name of the mimic database locally |
| --host | HOST | Where the database is hosted (typically localhost) |
| --fhir_server | FHIR_SERVER | The fhir server, in our case HAPI |
| --output_path | MIMIC_JSON_PATH | The output path for exported resources |
| --log_path | MIMIC_FHIR_LOG_PATH | The path to the log files |
| --dbname_hapi | DBNAME_HAPI | The name of the hapi database locally |
| --terminology_path | MIMIC_TERMINOLOGY_PATH | The directory to output terminology to |

## Debug arguments
Currently all logging will be written to the log file, but during debugging it can be useful to output to stdout. To output to stdout just add the `--stdout` argument. A validation call with stdout would then be:
- `py_mimic_fhir --stdout validate --num_patients 5`

