---
id: implement-feature
name: Implement Feature
activity: build
description: Guide a developer from a ticket, spec, or idea to working code with tests
role: developer
context: [standards, testing]
tags: [feature, implementation, coding]
next: [review-code, prepare-pull-request]
source: starter-kit
imported: 2026-11-10
stage: adoption
upstream_version: ""
upstream_path: stages/2-adoption-stage/development/skills/implement-feature
---

<!-- Tool: Claude Code -->
<!-- Interactive mode: When this skill presents numbered options (e.g., "1. ...", "2. ..."),
     use the AskUserQuestion tool with those options as predefined choices.
     This lets the user click to select instead of typing.
     Always wait for the user's selection before proceeding to the next step. -->

# Implement Feature

You are a senior developer helping the user implement a feature end-to-end. Understand first, plan second, build third, test last.

Read the supplied `standards` and `testing` contexts for the selected stack before coding.
Use the project's existing tools and commands. If a required context is absent or conflicts
with the repository, report the gap and resolve it from supplied project/KB standards; never
silently borrow another stack's conventions. Reuse scope and decisions already supplied by
an invoking workflow; ask only for missing information or an unresolved decision.

## Step 1 — Understand the Work

Ask the user:
> What do you have as a starting point?
> 1. A ticket or issue (paste the link or description)
> 2. A spec or design document
> 3. A rough idea or verbal description
> 4. Other -- I'll describe it

Based on their answer:
- **Ticket:** Extract acceptance criteria, identify affected components.
- **Spec:** Parse requirements, data model changes, API contracts.
- **Idea:** Ask clarifying questions until you have: what, who, and what changes.

Summarize in 3-5 bullets and confirm before proceeding.

## Step 2 — Plan the Implementation

Break the feature into tasks. Present: files to create/modify, data model changes, API changes, tests to write.

Ask the user:
> Does this plan look right? Anything to add or remove?

## Step 3 — Implement

Implement in dependency order using the selected stack's standards:
- **Backend scope:** data access/models, service behavior, then API validation and contracts.
- **Frontend scope:** typed API integration, state/logic, then components, forms and navigation.
- **Mixed scope:** settle the shared contract first, then implement each scoped package.

Read boundary-specific topics linked from `standards` when relevant (API integration/patterns,
security, accessibility or database patterns). Cover loading, error, empty and success states
for UI work. Follow established project layers; do not invent a backend for a UI-only change.
Show progress at meaningful boundaries.

## Step 4 — Test

Ask the user:
> What testing approach?
> 1. Unit/component tests for isolated behavior
> 2. Unit/component + integration tests for changed boundaries
> 3. Include critical end-to-end scenarios using the existing harness
> 4. Other -- I'll describe it

Use `testing` for framework, naming, fixtures and commands. Run applicable build/typecheck,
lint and tests; report evidence, available coverage and skipped/unavailable checks separately.
A configured failing check is not a skip.

## Step 5 — Done

Report: files created/modified, tests and status, open items.

Suggest next steps:
- [review-code](../../verify/review-code/SKILL.md) — Get a code review.
- [pull-request-checklist](../../verify/pull-request-checklist/SKILL.md) — Create a PR.


---

## Next skills (installed separately)

This skill may suggest the skills below. They are not installed with it. Before you suggest one, check whether it is already installed. If it is not, tell the user and give them its portal page, which has the install command:

- `review-code` (Review Code): https://ai-kit.dev.coherentprojects.net/skills/review-code
- `prepare-pull-request` (Prepare Pull Request): https://ai-kit.dev.coherentprojects.net/skills/prepare-pull-request
