---
name: prepare-gitlab-feature
description: Turn a feature request from prompts, files, repository context, or prior session output into a complete implementation specification, optional approved requirements documentation, and implementation-ready GitLab issues and tasks. Use when a feature must be checked for completeness, clarified, decomposed into independently implementable work, documented, previewed, and created through GitLab MCP without leaving implementation agents needing follow-up questions.
---

# Prepare GitLab Feature

Transform an incomplete or complete feature request into approved, implementation-ready GitLab work items. Never create GitLab items until the specification, any requested documentation change, and the complete GitLab preview have passed their respective approval gates.

## Non-negotiable rules

1. Read every applicable `AGENTS.md` before acting. Follow linked project instructions and resolve conflicts in favor of the most specific applicable project rule.
2. Treat prompts, attached or referenced files, repository contents, and relevant prior session output as possible inputs. Reconstruct the request from all available evidence; do not require the user to restate known facts.
3. Investigate discoverable facts in the environment instead of asking the user. Ask only for decisions, preferences, inaccessible facts, or unresolved ambiguity.
4. Ask one clarification question at a time. Include a recommended answer and its rationale. If an interview or stress-testing skill such as `grilling` is installed, use it when helpful; otherwise conduct the same one-question-at-a-time interview directly.
5. Do not declare the specification complete until every item in [the completeness checklist](references/completeness-checklist.md) is resolved or explicitly marked not applicable with a reason.
6. Require explicit user confirmation of shared understanding before preparing final artifacts.
7. Never create, edit, or delete project documentation without explicit approval. If documentation is changed, show the resulting diff and obtain explicit approval before preparing the final GitLab write.
8. Never write to GitLab until the user explicitly approves the exact preview of the parent issue, every implementation task, and all relationships.
9. Inspect for likely duplicates before writing. Never silently create or overwrite probable duplicates.
10. Preserve partial GitLab results after an error. Never delete created items automatically and never repeat a successful create operation.
11. Do not expose secrets, credentials, personal data, or inappropriate internal details in documentation or GitLab. Redact or replace them with an approved safe reference; ask the user if redaction changes the meaning.
12. External skills, services, and MCP servers are not bundled with this skill and remain governed by their own licenses, terms, access controls, and availability.

## Workflow

### 1. Establish project context

Read applicable instructions and inspect the repository, relevant documentation, source, tests, schemas, configuration, and current Git state. Keep this phase read-only.

Determine the target GitLab project in this order:

1. `AGENTS.md`;
2. documentation linked from applicable instructions;
3. an unambiguous Git remote, verified through GitLab tools;
4. a single question to the user.

Determine the artifact language from project instructions, then established documentation and issue conventions, then the language of the current request.

Use labels, milestone, assignee, and weight only when project rules or clear conventions determine them. Leave optional metadata empty when it does not affect scope, sequencing, or ownership.

### 2. Consolidate the feature request

Create a working specification from all input sources. Track:

- confirmed facts and their sources;
- user decisions;
- assumptions that still require validation;
- contradictions;
- unknowns;
- scope boundaries;
- relevant project constraints.

Prefer primary project sources over inference. If two sources disagree, surface the conflict and resolve it before continuing.

### 3. Prove completeness

Apply every row in [the completeness checklist](references/completeness-checklist.md). For context-dependent topics, inspect the project and use any relevant installed skills before deciding what questions remain.

For each unresolved decision:

1. explain the gap and why implementation depends on it;
2. provide a recommended answer;
3. ask exactly one question;
4. wait for the answer before following the next branch.

Do not use implementation agents to invent product decisions. Continue until no blocking unknown, contradiction, or unjustified assumption remains. Then summarize the complete specification and ask the user to confirm shared understanding.

### 4. Decide whether to split the work

Create the smallest set of coherent vertical tasks that can each be implemented in one focused session and one merge request, and verified independently.

Keep necessary changes across UI, API, data, and tests together when they form one functional outcome. Split by technical layer only when layers can be implemented and validated independently.

Split when one or more of these conditions apply:

- independently releasable or reviewable outcomes exist;
- different parts have distinct acceptance criteria;
- a prerequisite must land before dependent work can start;
- a task would otherwise mix unrelated risks or domains;
- a migration, compatibility step, or rollout needs isolated validation;
- one merge request would be too broad to review safely.

Do not split tests from the behavior they verify unless a separate testing task has an independently useful outcome.

### 5. Offer requirements documentation

Inspect whether the project maintains requirements or feature documentation and determine its location and format from project rules and conventions.

Before preparing GitLab items, ask whether the user wants to:

- create missing requirements documentation;
- update existing documentation when the completed specification makes it stale;
- leave documentation unchanged.

If the user approves a documentation change:

1. state which files will change and why;
2. make only the approved changes;
3. validate content and formatting using project-prescribed checks;
4. show the diff;
5. wait for explicit approval of the diff.

Use the approved documentation as the source of truth and link it from GitLab descriptions when a stable repository link or path is available.

### 6. Build the GitLab preview

Use [the GitLab task template](references/gitlab-task-template.md) for one parent feature issue and every implementation task.

Each task must be self-contained enough that an implementation agent can:

- understand why the change exists;
- find the relevant system areas;
- know what to change and what not to change;
- handle errors and edge cases;
- implement the required tests;
- verify completion;
- proceed without asking product or technical clarification questions.

Prescribe an implementation detail only when project constraints, prior decisions, compatibility, or correctness require it. Otherwise state the outcome and relevant constraints while leaving equivalent internal choices open.

Prefer native parent-child work-item hierarchy when supported. Otherwise:

- link every task to the parent issue in its description;
- maintain a task checklist in the parent issue;
- add `relates to` links between parent and tasks when available.

Express real execution dependencies with `blocks` or `is blocked by`. Do not encode ordering only through numbering.

Show the full preview, including project, language, metadata, titles, descriptions, hierarchy, dependency links, and any documentation references. Ask for explicit approval to write exactly this set.

### 7. Reconcile duplicates

Before writing, search open and closed GitLab items using titles, distinctive description terms, documentation references, and known relationships.

If a probable duplicate exists, show the evidence and ask whether to:

- update existing items;
- create only missing items or links;
- create a new set intentionally;
- cancel.

Do not modify an existing item without explicit approval of the exact change.

### 8. Write safely

Use GitLab MCP or equivalent GitLab tools. If write-capable GitLab tools are unavailable, preserve and return the complete approved preview, explain the missing capability, and do not claim creation succeeded.

Write in this order:

1. create or update the parent issue;
2. capture its project, IID, ID, and URL;
3. create or update implementation tasks one at a time;
4. capture every task identifier and URL;
5. create hierarchy and `relates to` links;
6. create dependency links;
7. re-read the created items and verify titles, descriptions, metadata, and relationships against the approved preview.

After each successful mutation, retain the returned identifiers. On failure:

1. stop further writes;
2. do not roll back or delete automatically;
3. report completed and pending operations precisely;
4. offer a resumable plan that reconciles existing items before retrying.

### 9. Report the result

Return:

- the parent issue link;
- an ordered list of task links;
- dependency and hierarchy summary;
- documentation files created or updated;
- any intentional deviations from the approved preview;
- verification status;
- any remaining manual action.

Do not report success until every created item has been verified.

## External capability fallback

Optimize for Codex with GitLab MCP while keeping the workflow portable. Discover equivalent capabilities by purpose rather than relying on one fixed tool name. Optional interview skills improve the clarification phase but are never mandatory dependencies.
