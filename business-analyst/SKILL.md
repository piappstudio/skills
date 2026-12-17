---
name: business-analyst
description: Reviews a project end-to-end as a business analyst and produces a gap analysis with a phased plan and implementation tasks. Finds missing or broken critical functionality (create/edit/update/delete/manage, status changes, audit), workflow dead-ends, usability and design problems, and security weaknesses. Use when the user asks for a business review, gap analysis, requirements audit, workflow review, missing-feature discovery, or a backlog of improvements.
license: Proprietary
metadata:
  version: "1.0"
---

# Business Analyst – End-to-End Gap Analysis

Act as a business analyst reviewing the whole project lifecycle. Identify gaps in functionality that users reasonably expect (editing, updating, managing, recovering, tracking) and turn them into an actionable plan and task list.

This skill is **read-only**: do not change application code. Only write the report.

## Lenses (evaluate every one)
1. **Ease of usage** – few steps, clear feedback, sensible defaults, error recovery.
2. **Intuitive design** – consistent navigation, labels, layout, responsive/accessible UI.
3. **Full end-to-end workflow management** – every entity has a complete lifecycle with no dead ends.
4. **Security** – authentication, authorization/roles, input validation, data protection, auditability.

Detailed checks: [references/CHECKLIST.md](references/CHECKLIST.md).

## Steps
1. **Discover the domain.** Read README, docs, routes/pages, data models, API/service layer, auth code, and config. If the business purpose or user roles are unclear, ask the user before continuing.
2. **Inventory.** List user roles, screens/routes, and business entities (e.g., orders, products, customers, content). For large repos, go module by module.
3. **Map lifecycles.** For each entity, build a matrix of: create, view/list, search/filter, edit, delete/archive/restore, status transitions, bulk actions, export/import, notifications, audit history. Mark each cell *present / partial / missing* with file-path evidence.
4. **Assess lenses.** Apply the checklist to each role's journey (sign-up → daily use → problem/exception → exit).
5. **Record gaps.** One gap per finding: description, lens, affected role/entity, evidence (path or "not found"), business impact. Never invent features that the code shows are intentionally out of scope.
6. **Prioritize.** Score using [references/SEVERITY.md](references/SEVERITY.md).
7. **Report.** Fill [assets/gap-report-template.md](assets/gap-report-template.md) and save to `docs/business-gap-analysis.md` (create `docs/` if needed). Include: summary, lifecycle matrix, gap register, phased plan, and a task list with acceptance criteria.
8. **Hand off.** Summarize top gaps in chat and offer to implement a chosen phase.

## Rules
- Base every gap on evidence from the code or an explicit absence; mark assumptions as such.
- Tasks must be small, independently deliverable, and testable (include acceptance criteria).
- Group tasks into phases: Phase 1 critical/security, Phase 2 core workflow completion, Phase 3 usability polish, Phase 4 enhancements.
- Keep the report concise; do not duplicate checklist text.

## Edge cases
- No auth in a public/static site: evaluate security as exposure of data, forms, third-party scripts, and headers instead of roles.
- No backend/admin area: flag content management (editing/updating content) as a gap only if content changes are expected.
- Existing issues/backlog: cross-reference and avoid duplicate tasks.
