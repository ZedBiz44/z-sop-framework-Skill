# Deployment and Test Plan

## Test Contract

### Positive prompts

- Create an SOP for publishing a new marketing campaign.
- Rewrite this server-maintenance runbook as an evergreen SOP.
- Review these related SOPs and remove contradictions.

### Paraphrased positive prompts

- Turn these repeatable operating notes into instructions people and agents can follow.
- Clean up this procedure and add proof-of-completion requirements.

### Boundary prompts

- Should these human and AI instructions be one SOP or two?
- This technical SOP includes shell commands; check it for security and approval gates.

### Negative prompts

- Write a one-time social-media caption.
- Explain what an SOP is without creating or reviewing one.
- Install an unrelated plugin.

## Required Checks

- Validate root `SKILL.md` with the Z AI Skill Developer validator.
- Validate with the installed Codex Skill Creator validator.
- Confirm the OpenClaw description remains under 160 characters.
- Confirm no secrets or unsupported shared metadata are present.
- Confirm every referenced operational record exists.
- Install from the committed GitHub source.
- Pilot on one approved agent.
- Verify platform discovery in a fresh session or restarted runtime.
- Run one representative SOP request and inspect the output against the framework.
- Compare the deployed file hash with the GitHub-backed artifact.
- Roll out only after the pilot passes.

## Rollback

- Preserve the pre-deployment skill tree or confirm the skill is new.
- Remove the new deployed folder if discovery or behaviour fails.
- Restart or refresh the affected runtime only when required.
- Re-run discovery to prove the rollback.
- Record the failure and decision required before another attempt.
