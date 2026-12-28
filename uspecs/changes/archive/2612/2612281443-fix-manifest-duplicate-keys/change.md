---
change_id: 2612281434-fix-manifest-duplicate-keys
type: fix
scope: [manifests, scripts]
issue_url: https://untill.atlassian.net/jira/browse/AIR-5581
---

# Change request: Reject duplicate keys in the version manifest

Refs:

- [AIR-5581: air-app-vers: a duplicate key in pos--live.yml stops the POS update notices](./issue-AIR-5581.md)

## Why

The live POS manifest has contained a duplicate key since 2026-06-19, and the POS rejects the whole file because of it, so update notices do not work for any version. The repository validation accepts such files, so the same mistake can reach `main` again, where the POS reads the manifest directly without a release.

## What

Symptom: the POS shows no update notice for any version, as if no update existed.

```text
version 1.16.5 is added to manifests/pos--live.yml with severity twice
      |
      v
scripts/validate_manifest.py     <-- fault: yaml.safe_load silently keeps the last duplicate key
      |
      v
validation passes, the manifest is merged to main
      |
      v
POS reads manifests/pos--live.yml from main
      |
      v
Dart yaml parser rejects the whole file: "Duplicate mapping key"
      |
      v
VersionManifestService (airc-pos) catches the error, writes only a debug message
      |
      v
POS shows no update notice for any version   (symptom)
```

Corrected behavior: the live manifest contains no duplicate keys, so the POS can parse it and show update notices, and the validation rejects any manifest that contains a duplicate key.

## How

Decisions:

- Detect duplicate keys while the YAML is parsed, because the parsed dictionary no longer contains the lost key
- Apply the check to every mapping in the manifest, at any depth, so that a repeated version is rejected as well as a repeated matcher field
- Extend the safe loader of PyYAML inside the manifest validator, and add no new dependency and no separate lint step
- Report a duplicate key through the existing YAML error path, with the key and its line, so that the validation entry point and the CI workflow stay unchanged
- Deliver the manifest correction and the stricter validation in one pull request, because the stricter validation fails on the current live manifest
- Get the maintainer's confirmation of versions and severities before the pull request is opened, because the CI workflow merges it automatically when validation passes

Assumptions:

- The duplicate key is the only reason that the POS rejects the live manifest
- The pull request is merged before 2027-01-15, when version 1.1.0 becomes older than the 12-month limit and validation fails for a different reason

Out of scope:

- Duplicate key detection in the notes files and in `config.yml`, which have no duplicate keys now
- Changes to the automatic merge in the CI workflow

References:

- [manifest parsing and error reporting](../../../../../scripts/validate_manifest.py)
- [validation entry point](../../../../../scripts/validate.py)
- [manifest validation tests](../../../../../scripts/test_validate_manifest.py)
- [validation and automatic merge workflow](../../../../../.github/workflows/validate-manifest-pr.yml)
- [live manifest](../../../../../manifests/pos--live.yml)
- [PyYAML loader documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)

## Construction

- [x] update: [scripts/test_validate_manifest.py](../../../../../scripts/test_validate_manifest.py)
  - update: replace the case `duplicate_versions_yaml_overwrites`, which expects a repeated version to be accepted, with a case that expects it to be rejected
  - add: case for a matcher with `severity` twice and the same value, as in the live manifest
  - add: check that the error contains the repeated key and the line of its second occurrence
- [x] update: [scripts/validate_manifest.py](../../../../../scripts/validate_manifest.py)
  - add: subclass of `yaml.SafeLoader` that raises a `yaml.constructor.ConstructorError` when a mapping contains the same key twice
  - update: `validate_manifest` to load the file with this loader instead of `yaml.safe_load`
  - update: list of validation checks in the module docstring
- [x] update: [manifests/pos--live.yml](../../../../../manifests/pos--live.yml)
  - remove: second `severity: green` of version 1.16.5
