To rename the URL across all of the MIMIC FHIR files use sed:

`find . -type f -exec sed -i 's/mimic.mit.edu\/fhir/mimic.mit.edu\/fhir\/mimic/g' {} +`

- `find . -type f {} +`: grabs all the files in the base directory '.'
- sed
  - `-i` replaces in place
  - `/g` replaces all instances in a file (default is only replace first)
  - You need to escape the special charters with a backslash (ie / needs to be `\/`)
 