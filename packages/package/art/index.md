# Conventions: Package

**Purpose:** Keep every concrete package's package record authoritative and complete.

**Description:** Rules for creating and maintaining `{package}/_records/package.art` as the source of truth for package name, canonical name, purpose, description, and extension dependency.

## Principles

- The package record is authoritative for package identity and purpose.
- Concrete package rules extend the abstract package shape.
- Record only package concerns; leave other document concerns to their owners.

## Conventions: Package / Package Record

:READ `./src/package-record.md` for expanded rules and examples.

- **Package Record Presence** – Create `{package}/_records/package.art` for every concrete package.
- **Package Identity** – Record the package name and canonical name in the package record.
- **Authoritative Purpose** – Keep `Purpose` and `Description` authoritative in the package record.
- **Abstract Package Extension** – Declare the abstract-package convention as the base dependency.
