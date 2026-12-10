# transitions-of-care-fsh
FSH files to generate PACIO Transitions of Care FHIR implementation guide

## Build the guide

Use IG Publisher 3.0.11 or newer with the current HL7 template in `ig.ini`.
Place the Publisher JAR at `input-cache/publisher.jar` and run `./_genonce.sh`
or `_genonce.bat`. The template uses the language redirect markup in this
Publisher release to open the English home page from `output/index.html`.

## FHIR package

The IG Publisher writes the standard FHIR R4 package to `output/package.tgz`.
Use this package for local validation. The validator resolves the dependencies
declared in the package manifest.

```sh
java -jar validator_cli.jar resource.json -ig output/package.tgz
```
