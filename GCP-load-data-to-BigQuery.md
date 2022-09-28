The process to load data from a PostgresSQL database to BigQuery.

Steps hopefully:
- dump data out of PostgresSQL
- modify datatypes to match BigQuery datatypes
- import data into Bigquery

For this work we will be migrating the mimic-fhir demo data, but this workflow could be extended to the full data

Set up some environment variables first:
```sh
export OUTPUT_DIR = <path to out CSVs>
export GS_CSV_PATH = <cloud storage bucket path ie gs://some/path>
```
- OUTPUT_DIR must include trailing slash (ie /path/to/file/)


## Copy data out of PostgresSQL into CSV



Then run the CSV generation script:
```sh
psql -d mimic_demo --set output_dir=$OUTPUT_DIR -f psql_export_fhir_to_csv.sql
```

## Upload CSVs to Cloud Storage
```sh
gsutil -m cp -r $OUTPUT_DIR/* $GS_CSV_PATH
```
- this step will take ~5-10 minutes due to the size of chartevents/labevents
- look into enabling parallel_composite_upload_threshold
  - update in .boto configuration file

## Load data into BigQuery
First create the schema
```sh
bq mk mimic_fhir
```

## Create mimic_fhir schema in BigQuery
- Create table in Bigquery
  - may need to modify datatypes
  - UUID -> STRING
  - JSONB -> STRUCT

Create schema first:
```sh
bq mk mimic_fhir
```

Then generate tables:
```sh
bq query < bq_create_fhir_tables.sql --use_legacy_sql=false
```

## Load data into BigQuery
Load the data from Cloud Storage into BigQuery.

Use the shell script:
```sh
./bq_load_fhir_tables
```

The script is a bq load command for each table:
```sh 
bq load --source_format=CSV mimic_fhir.<table> $GS_CSV_PATH/<table>.csv
```