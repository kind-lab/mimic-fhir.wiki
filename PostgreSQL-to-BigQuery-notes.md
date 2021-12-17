- JSONB_BUILD_ARRAY
  - ARRAY(SELECT AS STRUCT ...)
  - ARRAY_AGG - requires more than one element of the array
  - []

TODO:

- Not sure how to create UUID-5 in BigQuery
  - BigQuery lets you define functions, but no variables inside them. So fairly tough/messy to recreate the UUID5 query without a couple variables
  - BigQuery allows standard sql functions, so could just use the same one we generated for SEDAR uuids (standard sql may be slower)
  - BigQuery also allows JavaScript functions, but again no base UUID5 in javascript so would need to rewrite anyways