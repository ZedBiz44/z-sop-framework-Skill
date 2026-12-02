# Z SOP Framework

This repository is the technical source of truth for `z-sop-framework`, which creates, rewrites, consolidates, or reviews clear, evergreen ZedBiz procedures that people and AI agents can execute.

Do not use this skill to publish an unapproved procedure or invent a working process. Keep secrets out of SOPs and preserve the applicable approval boundaries.

## Maintained Notion SOP

- [Z-SOP-Framework-Skill-SOP](https://app.notion.com/p/3b2a3e33d5818049b345f8ce1644b78b)

Notion maintains the operating SOP; this repository maintains the skill files and supporting resources. Read the complete current skill folder, including the references required by the task. GitHub publication does not prove installation or a live runtime test.


## When to Use This Skill

- Create a new operational procedure from an approved workflow, notes, or observed practice.
- Consolidate conflicting procedures, remove ambiguity, or review an SOP for gaps and stale instructions.
- Separate human authority steps from automatable agent actions while retaining practical verification points.

## When Not to Use It

- Use it to embed passwords, private keys, or sensitive client data in a broadly readable procedure.
- Write a theoretical policy with no runnable steps, owner, conditions, or completion check.
- Treat a draft SOP as operationally approved when the relevant owner has not authorized it.

## Authoritative Source and Repository Contents

`SKILL.md` is the authoritative runtime guide. The repository root is the authoritative technical source, while operational SOPs or governed business records remain in their approved operational systems.

- `SKILL.md` is the authoritative runtime guide and defines the skill contract.
- `agents/openai.yaml` provides runtime discovery metadata for supported OpenAI-compatible environments.
- `docs/` records implementation, pilot, validation, deployment, or operational context where applicable.
- `scripts/` contains deterministic validation and, where required, package-build helpers.

## Validation and Deployment

Run the repository validation before release or installation. Build a deployable package only when the target runtime or approved rollout requires one.

```bash
python3 scripts/validate_skill.py .
bash scripts/build_package.sh
python3 scripts/validate_skill.py dist/z-sop-framework
```

Validate on the actual target runtime after installation. Do not assume discovery paths, credentials, or platform behaviour without checking the live environment.

## Safety and Approval Boundaries

Preserve authority boundaries, approval steps, and failure stops. Keep procedures evergreen by pointing to authoritative operational records and by verifying referenced systems and steps before publication.

## Status and Contributions

Keep this README aligned with the actual skill contract and file structure. Make changes through version control, validate them before release, and document material deployment or governance decisions in the repository’s approved records.
