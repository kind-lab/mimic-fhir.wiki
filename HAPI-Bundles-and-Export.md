# HAPI Bundles and Export
The two main interactions that mimic-fhir has with HAPI is bundling and export. The bundle step sends resources to HAPI and validates on the way. Then to get the resources out the other end, the resources are exported from HAPI.

## 1. Bundling


## 2. Exporting
To export resources from HAPI the [bulk export](https://build.fhir.org/ig/HL7/bulk-data/export.html) feature is used. The `$export` keyword is used to trigger the export. The steps for export are:

- POST export request
  - Example request: http://localhost:8080/fhir/$export?_type<resource>&?_typeFilter=<resource>?_profile=<profile_url>
    - `type`: the resource type
    - `typeFilter`: the resource type followed by filter paramaters
    - `_profile`: One of may filter paramaters. Specifies the profile the resource is set to
  - Response from the server will include a polling location to get the export download location
- GET exported resource download location
  - Send GET request to polling location received in the initial POST request
  - The request to the polling location will return either the resources download location or a message saying not ready yet
  - Keep polling until resources are ready 
- GET exported resources
  - Using the download location URL get the resources
  - The resources will come in a binary format (base64)
- Write resource to NDJSON
  - Decode resources since they come in a binary format from the server
  - Write all resources of the same type to the same NDJSON






