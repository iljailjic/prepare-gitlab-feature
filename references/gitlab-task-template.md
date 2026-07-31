# GitLab Artifact Templates

Use the project language. Replace every placeholder. Omit a section only when its absence cannot create implementation ambiguity; prefer `Not applicable — <reason>` for expected sections.

## Parent feature issue

```markdown
# Outcome

<Business or user outcome and the observable definition of success>

## Problem and context

<Why the change is needed, affected actors, current behavior, and relevant evidence>

## Requirements source

- <Approved requirements document path or link, or reason none exists>
- <Other authoritative sources>

## Scope

### In scope

- <Included behavior>

### Out of scope

- <Explicitly excluded adjacent behavior>

## Target behavior

<End-to-end happy path and meaningful alternate paths>

## Acceptance criteria

- [ ] <Objectively verifiable criterion>

## Constraints and quality requirements

- <Security, privacy, accessibility, performance, reliability, compatibility, or project constraint>

## Errors and edge cases

- <Scenario and required behavior>

## Delivery plan

- [ ] <Task reference — replace with link after creation>

## Dependencies and rollout

<Prerequisites, execution order, migration, feature flags, rollback, or N/A reason>

## Definition of Done

- [ ] All acceptance criteria are verified.
- [ ] Required automated and manual checks pass.
- [ ] Required documentation is current.
- [ ] Created task relationships match the approved plan.
```

## Implementation task

```markdown
# Objective

<One coherent, independently verifiable implementation outcome>

## Context

- Parent feature: <issue reference>
- Requirements: <approved document path or link>
- Relevant current behavior: <behavior and evidence>

## Scope

### In scope

- <Concrete behavior, component, interface, or data change>

### Out of scope

- <Adjacent work intentionally excluded>

## Implementation requirements

- <Required behavior and constraints>
- <Relevant components, interfaces, files, patterns, or schemas discovered in the project>
- <Required compatibility or prohibited approach>

## Acceptance criteria

- [ ] <Observable, objectively testable result>

## Errors and edge cases

- <Input or state> → <required behavior>

## Tests and verification

- <Automated test type and scenario>
- <Project-prescribed command or check>
- <Manual validation, or N/A reason>

## Dependencies

- Blocked by: <task reference or None>
- Blocks: <task reference or None>
- Other prerequisites: <reference or None>

## Migration, compatibility, and rollout

<Required steps and rollback, or Not applicable — reason>

## Definition of Done

- [ ] Implementation meets every acceptance criterion.
- [ ] Required tests and checks pass.
- [ ] Errors and edge cases are covered.
- [ ] Documentation affected by this task is updated.
- [ ] No unrelated changes are included.
```

## Preview manifest

Before requesting write approval, show a compact manifest:

| Order | Type | Title | Parent | Blocked by | Metadata | Action |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Feature issue | `<title>` | — | — | `<labels/milestone/etc.>` | Create or update |
| 2 | Task | `<title>` | `<feature>` | `<dependencies>` | `<labels/milestone/etc.>` | Create or update |

Follow the manifest with the full rendered description of every item. Approval of summaries alone is insufficient.
