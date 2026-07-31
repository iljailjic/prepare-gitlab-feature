# Feature Completeness Checklist

Resolve every row before declaring shared understanding. Mark a row `N/A` only with a short reason grounded in the feature and project.

| Area | Required evidence |
| --- | --- |
| Problem and value | The problem, affected users or systems, desired outcome, and reason to do the work are explicit. |
| Current behavior | Relevant existing behavior and its source in code, documentation, tests, or user confirmation are known. |
| Target behavior | Observable behavior after implementation is unambiguous. |
| In scope | Included workflows, surfaces, data, integrations, and supported variants are listed. |
| Out of scope | Plausible adjacent work that must not be implemented is listed. |
| Actors and permissions | Users, roles, systems, authorization rules, and ownership are defined. |
| User and system flows | Happy paths and meaningful alternate paths are described end to end. |
| Acceptance criteria | Each outcome is objectively testable and covers all promised behavior. |
| Errors and edge cases | Validation, empty states, failures, retries, concurrency, partial success, and recovery are resolved where relevant. |
| Data | Models, fields, lifecycle, validation, retention, privacy, migration, and backward compatibility are resolved where relevant. |
| Interfaces | API, event, command, UI, file, and integration contracts are resolved where relevant. |
| Quality attributes | Security, privacy, accessibility, performance, reliability, observability, localization, and compliance expectations are resolved or marked N/A. |
| Technical constraints | Architecture rules, supported versions, dependencies, coding conventions, and prohibited approaches are known. |
| Compatibility and rollout | Migration, feature flags, deployment order, rollback, and compatibility expectations are resolved or marked N/A. |
| Testing | Required unit, integration, end-to-end, regression, manual, and non-functional validation is specified as relevant. |
| Documentation | User, operator, developer, API, and requirements documentation impacts are resolved. |
| Dependencies | Prerequisites, external teams or systems, ordering, and blocked work are explicit. |
| Delivery boundaries | The decomposition produces coherent, independently verifiable tasks suitable for focused merge requests. |
| Definition of Done | Completion evidence, commands or checks, documentation state, and acceptance verification are explicit. |
| Sensitive information | The planned artifacts contain no secrets or inappropriate personal or internal data. |
| Source consistency | Input files, session decisions, project rules, code, and documentation contain no unresolved contradiction. |

## Completeness decision

The feature is ready only when:

- every applicable row has evidence;
- every N/A row has a reason;
- there are no unresolved decisions, contradictions, or material assumptions;
- task boundaries and dependencies are known;
- the user explicitly confirms shared understanding.
