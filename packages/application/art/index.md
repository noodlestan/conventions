# Conventions: Application

## Conventions: Application / Package Records

:READ `./src/package-records.md` for expanded rules and examples.

- **Application Deployment Record** – Create the appropriate `{kind}-deployment.art` record beside the application package record and list it in the guide's Records Management section.
- **Application Environment Records** – Create the appropriate `{env}-environment.art` record(s) for each environment and list them in the guide's Records Management section.
- **Application Deployment Infrastructure Record** – Create `deployment-infrastructure.art` for the application's provisioned infrastructure and list it in the guide's Records Management section.

## Conventions: Application / Scaffold

:READ `./src/scaffold.md` for expanded rules and examples.

- **Package-Manager Conventions** – Install the chosen package-manager conventions as a development dependency of the governing repository or standalone application.
- **Private Manifest** – Mark an application manifest private so it is not published as a library package.
