The process to get patient bundles from the Google Healthcare API. 

### Patient-everything background
Patient-everything requests get all resources associated with a patient resource. The REST request will typically look like:
```sh
GET [base url]/Patient/[id]/$everything
```
The main argument that can be added is `_type`, which allows users to request certain types of resources associated with a patient (ie only Conditions and Procedures). A request with `_type` looks like:
```sh
GET [base url]/Patient/[id]/$everything?_type=Patient,Condition,Procedure
```

### Configuring Patient-everything requests in GCP
#### Initialize project
To start from the command line, initialize gcloud:
```sh
gcloud init
```

Set some environment variables:
```sh
export GOOGLE_LOCATION=us-central1
export GOOGLE_TOPIC='patient-everything'
```

#### Setting up PubSub
Create a topic to submit patient-everything requests
```sh
gcloud pubsub topics create $GOOGLE_TOPIC
```

#### Cloud Function
The cloud function will be triggered by the Topic, and take the patient_id to do the following:
- The cloud function will accomplish:
  - Start a patient-everything request on the datastore
    - Include resource_types argument if present to narrow the resources to be output
  - Store patient bundle in Cloud Storage
  - Iterate over pages (if there are more resources than can fit in one page response)
    - store each page as in Cloud Storage with patient_id and page #
- Create cloud function
  - First move into the directory gcp/functions/patient_everything 
  - Then run the command:
```sh
gcloud functions deploy patient_everything \
--runtime=python39 \
--region=$GOOGLE_LOCATION \
--source=. \
--entry-point=patient_everything \
--trigger-topic=$GOOGLE_TOPIC
```

### Setting up logging
```sh
bq mk -f=true mimic_fhir_log
bq query < pat_everything_pass.sql --use_legacy_sql=false
bq query < pat_everything_error.sql --use_legacy_sql=false
```


#### Storage Notes

