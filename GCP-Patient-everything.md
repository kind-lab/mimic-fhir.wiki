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

#### Setting up PubSub
Create a topic to submit patient-everything requests
```sh
gcloud pubsub topics create patient-everything
```

#### Cloud Function
The cloud function will be triggered by the Topic, and take the patient_id to do the following:
- Start a patient-everything request on the datastore
  - Include resource_types argument if present to narrow the resources to be output
- Store patient bundle in Cloud Storage
- Iterate over pages (if there are more resources than can fit in one page response)
  - store each page as in Cloud Storage with patient_id and page #


#### Storage Notes

