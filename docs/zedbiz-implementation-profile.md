# ZedBiz Skill Implementation Profile

## Identity and Ownership

- Organization: ZedBiz
- Publisher and owner: ZedBiz
- Approved namespace: `z-`
- Canonical skill identifier: `z-sop-framework`
- Client-owned skills: follow the client's approved naming and ownership policy
- Third-party skills: preserve upstream identity, source, attribution, and license
- License policy: no public reuse license is granted unless ZedBiz explicitly publishes one

## Sources of Truth

- Technical repository: `ZedBiz44/z-sop-framework-Skill`
- Authoritative branch: `main`
- Authoritative skill file: `/SKILL.md`
- Operational documentation: ZedBiz Notion `z-sop-framework-Skill` hub and `z-sop-framework-SOP`
- Technical journal and completion record: ZedBiz Notion Technical Journal
- Implementation tracking: GitHub issues and commits in the technical repository

## Supported Platforms

- Codex
- OpenClaw on the ZedBiz VPS1, VPS2, and VPS4 lanes
- Hermes on the ZedBiz VPS3 lane
- Canonical shared package: root `SKILL.md`
- Codex metadata: `agents/openai.yaml`
- Platform-only metadata must remain outside the shared frontmatter

## Operating Controls

- Default mode: use the mode assigned by the owner; apply DSCA in Diagnose Mode
- Publication and production-impacting changes require the authority defined by the active assignment
- Pilot rule: deploy to one agent and verify before fleet rollout
- Retry limit: three attempts unless a lower operational limit applies
- Stop when access, approval, ownership, source-of-truth, platform behaviour, or security remains unresolved
- Rollback: remove or restore the deployed copy to the last GitHub-backed known-good version

## Security

- Approved secrets process: secure references through the applicable ZedBiz vault, credential file, environment variable, or platform setup flow
- Never place secret values or complete environment files in the skill, documentation, logs, or fixtures
- Review every command and remote write before deployment
- Do not allow the skill to grant authority beyond the active operating mode

## Completion Evidence

- Validator results for the canonical source
- Positive, paraphrased, boundary, and negative trigger review
- Git commit and authoritative file link
- Pilot discovery and representative-task result
- Fleet inventory and deployed-file hash comparison
- Notion hub, SOP, and Technical Journal updates
