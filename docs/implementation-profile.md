# z-sop-framework Implementation Profile

**Status:** Source package standardized. A target-platform pilot remains required before broader deployment.

## Identity and Ownership

| Field | Value |
|---|---|
| Owner | ZedBiz |
| Canonical identifier | `z-sop-framework` |
| Authoritative source | [z-sop-framework-Skill](https://github.com/ZedBiz44/z-sop-framework-Skill) |
| Runtime package | `dist/z-sop-framework/` |

## Purpose and Scope

Create, rewrite, consolidate, or review clear, evergreen ZedBiz SOPs that people and AI agents can execute safely.

The skill must stay within the authorization conveyed by its invoking task. It does not grant access, approval, publication authority, or permission to alter unrelated systems.

## Platforms and Packaging

| Field | Requirement |
|---|---|
| Shared core | Codex, OpenClaw, and Hermes-compatible `SKILL.md` frontmatter with `name` and `description` only |
| Build command | `bash scripts/build_package.sh` |
| Structural validation | `python3 scripts/validate_skill.py dist/z-sop-framework` |
| Regression check | `bash scripts/test_default_package_build.sh` |
| Pilot scope | One isolated or explicitly approved target environment before broader rollout |

## Operating Controls

Read relevant procedures and authoritative technical records; draft, revise, consolidate, or review SOP content within the user-authorized scope.

Changes to the skill source, production deployment, privileges, secrets, or external integrations require the approval applicable to that environment. Do not treat this profile as a substitute for environment-specific authorization.

## Completion Evidence

| Evidence | Location |
|---|---|
| Source and static validation | [Validation record](validation-record.md) |
| Security and rollback review | [Security and rollback review](security-rollback-review.md) |
| Pilot and trigger evidence | [Pilot and trigger-test record](pilot-test-record.md) |
| Release source | Git commit and deployment record |
