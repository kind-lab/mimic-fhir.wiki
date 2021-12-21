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