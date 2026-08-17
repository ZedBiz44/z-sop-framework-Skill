---
name: z-sop-framework
description: Create, rewrite, consolidate, or review clear, complete, evergreen ZedBiz SOPs that humans and AI agents can execute.
---

# Z SOP Framework

Write clear, complete, evergreen SOPs that people and AI agents can execute without guessing. Keep explanations short, practical, and focused on current operations.

## Establish the SOP Contract

Before drafting, identify:

- **Who:** the stable role responsible for each outcome;
- **What:** the objective, expected output, and definition of success;
- **When:** the trigger, schedule, frequency, event, and timezone when relevant;
- **Where:** the exact tools, accounts, repositories, servers, paths, databases, websites, and environments;
- **Why:** the current business or operational reason and the risk prevented;
- **Scope:** included work, excluded work, and systems or settings that must not change;
- **Source of truth:** authoritative technical and operational locations;
- **Inputs and access:** permissions, prerequisites, secure credential references, data, and files;
- **Outputs:** deliverable, format, storage location, and recipient;
- **Responsibilities:** human and AI duties, labeled only where they differ;
- **Failure handling:** retries, stop conditions, rollback, escalation, and approver;
- **Verification:** observable evidence proving the objective was achieved;
- **Completion record:** evidence to save, where to save it, and who receives the result.

Do not invent missing facts. Record the gap and the check or decision required to resolve it.

## Inspect Before Writing

- Read the current SOP, related SOPs, source files, tracking records, and authoritative documentation.
- For technical SOPs, use safe read-only checks to confirm current paths, versions, services, commands, startup methods, networks, permissions, and runtime behaviour.
- Respect the assigned operating mode. In Diagnose Mode, investigate and propose a solution without changing the system before confirmation.
- Compare related SOPs and authoritative records. Resolve or clearly flag contradictions.
- Preserve exact organization systems and paths when they are required for execution.

## Write the SOP

- Put one metadata line below the title with the last-updated date, author or agent, and status.
- Use the contract fields as clear sections or combine adjacent fields only when clarity improves.
- Write actions in execution order with real decision points.
- Use stable role names instead of incidental individual names.
- Use `[Human]` and `[AI Agent]` only when responsibilities differ.
- Keep one merged SOP unless separate procedures have independent inputs, actions, and verification and are genuinely easier to execute.
- State permissions, approval gates, destructive actions, and production-impacting steps.
- Define what evidence proves completion, where it is stored, which record is updated, and who receives the result.

## Protect Security and Authority

- Never expose passwords, tokens, private keys, credentials, complete environment files, or other secrets.
- Refer to the approved vault item, secret manager, environment variable, credential file, or secure retrieval process.
- Do not treat an SOP as authorization to change a live system.
- Stop when a required approval, ownership decision, source, path, command, permission, or environment cannot be confirmed.

## Keep It Evergreen

- Write for what must be done now and going forward.
- Remove obsolete tools, superseded procedures, temporary results, expired incidents, chat-history wording, individual-agent anecdotes, and changing fleet snapshots.
- Keep past context only when it explains a current restriction, decision, failure condition, or verification requirement.
- Store changing status and finite rollout history in tracking records rather than the evergreen SOP.
- Link authoritative technical files instead of copying a competing version into operational documentation.

## Align Notion Records

When the SOP is stored in Notion:

- ensure the page date, author or agent, and status match the database properties;
- use the approved parent page or database and preserve required relations;
- link the authoritative GitHub file when technical code, configuration, scripts, or prompts are involved;
- do not claim database alignment unless the properties were checked.

## Handle Failure and Escalation

- Stop after the documented retry limit or after three failed attempts when no lower limit exists.
- Preserve the last known-good procedure and safe state.
- Record the observed failure, attempted fixes, remaining risk, and decision required.
- If a new material risk appears during action, return to Diagnose -> Solution -> Confirmation -> Act.

## Verify Before Completion

Confirm:

- Who, What, When, Where, Why, Scope, and Source of Truth are clear;
- access, inputs, outputs, ordered steps, responsibilities, failures, and escalation are complete;
- current technical details were checked when required;
- related SOPs do not contradict the procedure;
- secrets are protected and approval gates are explicit;
- verification proves the final result rather than an attempted action;
- completion evidence, storage location, tracking record, recipient, and unresolved items are stated;
- Notion metadata matches database properties when applicable;
- obsolete, temporary, duplicated, and invented information is absent.

## Governance and Operational Records

The authoritative technical copy and current deployment evidence are maintained in the [ZedBiz source repository](https://github.com/ZedBiz44/z-sop-framework-Skill). Keep implementation, security and rollback, validation, and pilot records in its `docs/` directory. Those operational records are not runtime instructions and are excluded from the generated package.
