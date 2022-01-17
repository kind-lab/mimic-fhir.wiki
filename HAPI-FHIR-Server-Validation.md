# HAPI FHIR Server Validation
The HAPI FHIR server is used to process the FHIR resources and bundles. 

## Set up FHIR SERVER locally:
- Git clone the hapi-fhir-jpaserver-start
- Start the HAPI FHIR server from the command line by running: mvn jetty:run

## Validating resources against FHIR Server
Use the notebook [fhir_server_commands.ipynb](https://github.com/kind-lab/mimic-fhir/blob/fhir-server-testing/notebooks/fhir_server_commands.ipynb) to validate resources

## Updating the implementation guide (IG)
### Update IG from a package on packages.fhir.org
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
### Update IG from a package stored on Github
Simplifier only allows one package with their free account, so as we expand FHIR work it would become a limitation. (Payed account is around ~$3000 a year)
The alternative is to generate the package using SUSHI and then storing the package in Github
1. Generate package.tgz with SUSHI
- Follow the guide from [FSH School](https://fshschool.org/docs/sushi/running/)
- In short run the two scripts `_updatePublisher.sh` and `_genonce.sh` inside your SUSHI project
- package.tgz is generated to the output folder
2. Upload package.tgz to your Github repository
3. Update the src/main/resources/application.yaml, add reference to Github implementation guide:
  - copy the url from your Github repo for the package download
```yaml
hapi:
  fhir:
    implementationguides:
      test-package:
        url: https://github.com/kind-lab/test-package/raw/main/test-pacakge-0.1.0.tgz
        name: test-package
        version: 0.1.0
```
## Validation process
The two most common issues in the validation process are SQL script issues and FHIR package connection issues.
### SQL script issue found
The steps to validate and fix a SQL script issue are:
1. Validate resource json against PNC package
2. If issue found, update the resource script with fixes
3. Recreate resource table (run sql script)
4. Regenerate resource json (run [create_fhir_json.sql](https://github.com/kind-lab/mimic-fhir/blob/mimic-iv-on-fhir/sql/create_fhir_jsons.sql))
5. Drop new json into validation folder
6. Repeat steps 1-5 until no issues

### FHIR package issue found
The steps to validate and fix a FHIR package issue are:
1. Validate resource json against PNC package
2. If issue found, update package (ie add valueset)
3. Regenerate package using sushi (can follow [fsh tutorial](https://fshschool.org/docs/tutorials/basic/))
4. Upload new package to [fhir-packages] repo
5. Update application.yaml in HAPI FHIR to reference new package URL
6. Restart HAPI FHIR server
7. Repeat steps 1-6 until no issues

## Switching HAPI FHIR database connection
### Attaching a postgres DB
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

### Useful tables in HAPI FHIR DB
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