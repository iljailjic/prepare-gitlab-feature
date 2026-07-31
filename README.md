# Prepare GitLab Feature

[![skills.sh](https://skills.sh/b/iljailjic/prepare-gitlab-feature)](https://skills.sh/iljailjic/prepare-gitlab-feature/prepare-gitlab-feature)

Turn feature ideas, files, repository context, or prior session output into complete specifications and implementation-ready GitLab work items.

The skill verifies that a feature is sufficiently defined, resolves missing decisions one question at a time, optionally updates requirements documentation, decomposes the feature into independently implementable tasks, and creates the approved result through GitLab MCP.

## Install

```bash
npx skills add iljailjic/prepare-gitlab-feature --skill prepare-gitlab-feature
```

The repository follows the open [Agent Skills specification](https://agentskills.io/specification) and can be used by Codex and other compatible agents.

## What it does

1. Reads applicable project instructions and available feature inputs.
2. Investigates repository facts before asking the user.
3. Checks the request against a comprehensive Definition of Ready.
4. Resolves gaps and contradictions one decision at a time.
5. Splits the feature into coherent, independently verifiable tasks.
6. Offers to create or update requirements documentation.
7. Shows the complete parent issue, task, and dependency preview.
8. Writes to GitLab only after explicit approval.
9. Verifies every created item and safely reports partial failures.

## Safety and approval gates

The skill does not:

- invent unresolved product decisions;
- change project documentation without approval;
- create GitLab items before the full preview is approved;
- silently overwrite probable duplicate issues;
- expose credentials or inappropriate sensitive information;
- delete partially created GitLab items after a failure.

## Requirements

- An Agent Skills-compatible coding agent.
- Read access to the target project and its instructions.
- GitLab MCP or equivalent GitLab tools for issue and task creation.
- Write access to the selected GitLab project.

Interview or stress-testing skills such as `grilling` are optional. When none is available, the skill performs the clarification interview directly.

## Skill contents

- [`SKILL.md`](skills/prepare-gitlab-feature/SKILL.md) — workflow and approval rules.
- [`completeness-checklist.md`](skills/prepare-gitlab-feature/references/completeness-checklist.md) — Definition of Ready.
- [`gitlab-task-template.md`](skills/prepare-gitlab-feature/references/gitlab-task-template.md) — parent issue and implementation task templates.
- [`openai.yaml`](skills/prepare-gitlab-feature/agents/openai.yaml) — Codex interface metadata.

## License

Licensed under the [MIT License](LICENSE). External skills, GitLab, MCP servers, and other services remain governed by their own licenses and terms.
