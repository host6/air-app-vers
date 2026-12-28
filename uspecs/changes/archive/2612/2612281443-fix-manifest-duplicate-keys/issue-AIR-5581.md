# air-app-vers: a duplicate key in pos--live.yml stops the POS update notices

- URL: https://untill.atlassian.net/jira/browse/AIR-5581
- ID: AIR-5581
- State: in-progress
- Author: Maksim Geraskin
- Labels: none
- Assignees: Denis Gribanov

## Problem

In [manifests/pos--live.yml](https://github.com/untillpro/air-app-vers/blob/main/manifests/pos--live.yml#L46-L51) of `untillpro/air-app-vers`, version 1.16.5 has the key `severity` twice, on lines 50 and 51:

```yaml
"1.16.5":
  released_at: 2026-05-25T08:00:00Z
  matchers:
    - matcher_type: default
      severity: green
      severity: green   # duplicate
```

- The YAML parser of the POS (Dart package `yaml`) rejects the whole file: "Duplicate mapping key"
- `VersionManifestService` of `airc-pos` catches the error and only writes a debug message, so the POS behaves as if there were no update, for any version
- On `main` since 2026-06-19, with [untillpro/air-app-vers#46](https://github.com/untillpro/air-app-vers/pull/46)
- Our validation does not catch it: `scripts/validate_manifest.py` uses `yaml.safe_load`, which silently keeps the last of the two keys

The parser was tried on the published file, and the rest was read in the code. It has not been checked on a running POS.

## What to do

- [x] Delete line 51, the second `severity: green`
- [x] Make `scripts/validate_manifest.py` reject duplicate keys, with a test

## Before merging

The POS reads this file directly from `main`, so a merge takes effect on every POS without a release. POS devices on older versions may all start showing notices, or be asked to update, at about the same time. Check with Yougin Saigachenko, who maintains the manifest, which versions and severities will take effect.

## After merge

- Check on a POS with an older version that the update notice appears (not done yet)
