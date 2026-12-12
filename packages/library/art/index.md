# Conventions: Library

## Conventions: Library / Public Boundary

:READ `./src/public-boundary.md` for expanded rules and examples.

- **Public Entry Alignment** – Align each documented public import with a source entry, its build output, and a matching manifest export.
- **Private Implementation Boundary** – Export only supported public modules from the manifest; keep implementation modules out of `exports`.

## Conventions: Library / Package Records

:READ `./src/package-records.md` for expanded rules and examples.

- **Library Deployment Record** – Create the appropriate `{kind}-deployment.art` record beside the library package record and list it in the guide's Records Management section.

## Conventions: Library / README

:READ `./src/readme.md` for expanded rules and examples.

- **Adoption Entry Point** – Show the first command or reading step a consumer needs to adopt the resource.
- **Library Templates** – Start library guides and READMEs from this package's templates, adapting their placeholders to the library's record.
