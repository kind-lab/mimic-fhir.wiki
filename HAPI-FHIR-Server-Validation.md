# HAPI FHIR Server Validation
The HAPI FHIR server is used to process the FHIR resources and bundles. 

## Set up FHIR SERVER locally:
- Git clone the hapi-fhir-jpaserver-start
- Start the HAPI FHIR server from the command line by running: mvn jetty:run

## Validating resources against FHIR Server
Use the notebook [fhir_server_commands.ipynb](https://github.com/kind-lab/mimic-fhir/blob/fhir-server-testing/notebooks/fhir_server_commands.ipynb) to validate resources

## Updating the implementation guide to validate against
Add reference implementation guides:
- Update the src/main/resources/application.yaml, add desired implementation guide:
- Example yaml update for implementation guide:     
```yaml
hapi:
  fhir:
    implementationguides:
      us-core:
        name: hl7.fhir.us.core
        version: 4.0.0
```
## Attaching a postgres DB
Default HAPI FHIR will use a H2 database stored in a local file in the project. To set up a postgres DB:
- Create new DB in postgres called 'hapi_r4' 
- Update pom.xml dependency 
  - Default is h2, update the  
    - GroupId -> org.postgresql 
    - ArtifactId -> postgresql 
- Update the application.yaml by removing H2 references and including:
```yaml
spring:
  datasource:
    url: 'jdbc:postgresql://localhost:5432/hapi_r4'
    username: postgres
    password: postgres
    driverClassName: org.postgresql.Driver           
```
- Run `mvn jetty:run` and it will initialize the postgres DB  
  - First run after setting up postgres DB will be longer ( ~15 min) 
  - Second run will be fairly quick (<5 min) 

## Useful tables in HAPI FHIR DB
- HAPI FHIR DB stores packages, valuesets, codesystems and resources 
- Useful tables https://hapifhir.io/hapi-fhir/docs/server_jpa/schema.html  
  - Hfj_forced_id: If a resource is added with a user defined ID, it will be referenced here 
    - Gives you the internal resource_pid to find it in other tables 
  - Hfj_resource: Where every resource is stored 
    - All the resource content is hashed with SHA-256 
    - Has date of last updated 
  - Hfj_res_ver: Contains text from the resources, encoded 
    - Use res_id to find a specific resource 
    - The resource is serialied using FHIR JSON encoding and then compressed into a byte stream using GZIP compression. (so not readable in postgres, must be decoded in Java pipe) 
  - Hfj_res_link: Links from a resource to other resources 