The process to load data from a PostgresSQL database to BigQuery.

Steps hopefully:
- dump data out of PostgresSQL
- modify datatypes to match BigQuery datatypes
- import data into Bigquery

For this work we will be migrating the mimic-fhir demo data, but this workflow could be extended to the full data


## Dump Data out of PostgresSQL
Use `pg_dump`

Dump one table:

Dump whole schema: 
