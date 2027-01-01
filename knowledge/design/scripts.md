# Design: Package Index Scripts

**Purpose:** Define why the package inventory is generated and how that generation is verified.

## Intent

- **Regenerate** the package inventory after adding, removing, or changing a package, so `meta/conventions.json` and `packages/index.md` always describe the current package set.
- **Detect a stale inventory** before it is committed, so CI fails when the checked-in inventory differs from what regeneration produces.
- **Keep one source of truth** — package manifests and directory layout — with both inventory files derived from it.

## Rationale

- Both inventory files are derived data; hand-editing them would let them drift from the packages.
- One generator writes both files, so the machine-readable and human-readable views cannot disagree.
- Verification against git replaces a manual status review with a deterministic gate (`Validation over assumption`, `No silent lifecycle actions` — see `knowledge/principles.md`).
- Record/manifest mismatches are warnings, not failures: the outputs are built from manifest data, so a mismatch does not mean the index is wrong. Failing on them would also mask the check's staleness failure whenever warnings exist.

## Details

### Use case: Regenerate the inventory — `npm run generate:package-index`

- Discover packages under `packages/`, read each `package.json` and `_records/package.art`, and resolve published versions.
- Report unpublished packages and record/manifest mismatches (version, canonical name, description, path) as 🟨 warnings.
- Write `meta/conventions.json` and `packages/index.md`, then print `Done`.
- Succeed whenever both files are written; warnings are informational and do not change the exit code.
- Fail only if the index cannot be updated — discovery, render/format, or write errors.

### Use case: Verify the inventory — `npm run check:package-index`

- Re-run generation with inherited output, reproducing the generator's logs and side effects.
- Run `git diff --name-only` on each output file.
- Fail with `unstaged changes after regeneration. Stage the changes and commit again.` if either file changed; pass with `Package index is up to date.` when there is no diff.
- Propagate a generator failure; when generation fails, the diff guard is never reached.

### Constraints

- Outputs derive from `manifest.name`, `version`, `description`, `dependencies`, `publishedVersion`, and package discovery. Record fields feed warnings only.
- The diff is against the git index, not `HEAD`: a staged regeneration passes, an unstaged one fails. Untracked outputs are invisible to `git diff`, so both files must stay tracked.
- The check rewrites the files in place and does not restore them; regenerate, stage, then check.
- `ci:root` runs the check as part of `npm run ci`.
- The pre-commit hook runs `npm run ci:pre-commit`, which excludes the check so intermediate release-sequence commits (release, generated metadata, lockfile) are not blocked; run `npm run ci` on the final tree.
- The check delegates by npm script name, coupling it to the generator's CLI and exit codes.
