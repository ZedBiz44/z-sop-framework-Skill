# z-sop-framework Validation Record

**Status:** Pending execution after this source-standardization change is committed. Do not claim release readiness until this record contains the tested commit and package evidence.

## Required Commands

`bash scripts/test_default_package_build.sh`

`python3 scripts/validate_skill.py dist/z-sop-framework`

## Required Evidence

- Tested source commit and generated package path.
- Command output showing a successful clean build and structural validation.
- Any target-platform validator output and version, when available.
- Fresh-session discovery and positive, paraphrased, boundary, and negative trigger evidence from the pilot record.
- Rollback readiness evidence for the installed target.

## Prior Evidence

The pre-standardization validation record is retained at [2026-08-17 pre-standardization validation record](history/2026-08-17-pre-standardization-validation-record.md). Its commit reference predates this standardized package and must not be treated as validation evidence for the current runtime artifact.
