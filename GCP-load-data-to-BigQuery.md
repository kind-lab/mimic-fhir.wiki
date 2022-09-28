The process to load data from a PostgresSQL database to BigQuery.

Steps hopefully:
- dump data out of PostgresSQL
- modify datatypes to match BigQuery datatypes
- import data into Bigquery

For this work we will be migrating the mimic-fhir demo data, but this workflow could be extended to the full data


## Dump Data out of PostgresSQL
Use `pg_dump`

Dump one table:
```sh
pg_dump -d mimic_demo --table mimic_fhir.<tablename> --data-only --column-inserts | sed -E '/(^(SET|SELECT|--))|(^$)/d' > output.dmp
```
Need SED line to remove extra SET, SELECT, comments, and blank lines

OR
use COPY TO:
```sh
COPY mimic_fhir.<table> TO '<path>/<table>.csv' CSV;
```

Dump whole schema: 

## Load data into BigQuery
First create the schema
```sh
bq mk mimic_fhir
```
## Upload CSV data to Google Cloud Storage
- Create a folder
- Upload all CSVs to the folder

## Import into BigQuery
- Create table in Bigquery
  - may need to modify datatypes
  - UUID -> STRING
  - JSONB -> STRUCT
