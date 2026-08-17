# z-sop-framework Validation Record

**Status:** Source and static package validation passed. Target-platform pilot remains required before broader deployment.

## Tested Artifact

| Field | Value |
|---|---|
| Tested source commit | `145839cc93192bd219bf2db2d7fa21e98bd547b0` |
| Runtime artifact | `dist/z-sop-framework/` generated from the tested source commit |
| Test date | 2026-08-17 MDT |
| Result | Passed |

## Commands and Results

- `bash -n scripts/build_package.sh scripts/test_default_package_build.sh` passed.
- `python3 -m py_compile scripts/validate_skill.py` passed.
- `bash scripts/test_default_package_build.sh` built `dist/z-sop-framework/` and passed structural validation.
- `python3 scripts/validate_skill.py dist/z-sop-framework` passed.
- `git diff --check` passed before commit.

## Remaining Deployment Evidence

- Run the target-platform validator when the pilot environment provides one.
- Install only the generated package on one approved pilot target.
- Record fresh-session discovery plus positive, paraphrased-positive, boundary, and negative trigger outcomes in the pilot record.
- Confirm the installed package matches the tested source commit and that the rollback procedure is executable.

## Prior Evidence

The pre-standardization validation record is retained at [2026-08-17 pre-standardization validation record](history/2026-08-17-pre-standardization-validation-record.md). Its commit reference predates this standardized package and must not be treated as validation evidence for the current runtime artifact.
