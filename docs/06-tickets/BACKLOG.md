# Ishaara Master Ticket Backlog

- **Purpose:** Track all Ishaara implementation, spike, and documentation tickets with unique IDs, dependencies, specification links, and status.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [MVP Implementation Plan](../01-product/MVP_PLAN.md) | [PRD](../01-product/PRD.md) | [TRD](../02-architecture/TRD.md) | [Documentation Maintenance](../05-development/DOCUMENTATION_MAINTENANCE.md)

---

## 1. Ticket Conventions

- **Ticket directory:** `docs/06-tickets/tickets/`
- **File naming:** `ISH-NNN-short-kebab-title.md` (for example, `ISH-001-isl-include11-mlp-training.md`)
- **Ticket IDs:** Sequential, unique (`ISH-001`, `ISH-002`, `ISH-003`, ...)
- **Allowed statuses:** `Backlog`, `Ready`, `In Progress`, `Blocked`, `Done`, `Superseded`
- **Traceability requirement:** Every ticket must link to its governing PRD/architecture/technical specifications. Every completed ticket must record implementation changes and any updated docs.

---

## 2. Active Backlog

| Ticket ID | Title | Phase | Status | Blocked By | Spec References | Ticket File |
| --- | --- | --- | --- | --- | --- | --- |
| _None yet_ | _Populate via `to-tickets` or manual planning aligned with `MVP_PLAN.md`_ | — | — | — | [MVP_PLAN.md](../01-product/MVP_PLAN.md) | — |

---

## 3. Individual Ticket Template

Use this structure when creating `docs/06-tickets/tickets/ISH-NNN-<slug>.md`:

```markdown
# ISH-NNN: <Short Ticket Title>

- **Purpose:** <One-sentence summary of the vertical slice or deliverable>
- **Status:** Ready
- **Last updated:** YYYY-MM-DD
- **Phase:** Phase <0–5>
- **Blocked by:** None (or `ISH-XXX`)
- **Related documents:** [Backlog](../BACKLOG.md) | [PRD](../../01-product/PRD.md) | [TRD](../../02-architecture/TRD.md) | <relevant spec>

## Objective

<End-to-end user or system outcome this ticket delivers.>

## Scope

### In scope
- ...

### Out of scope
- ...

## Dependencies

- ...

## Implementation Notes

- ...

## Acceptance Criteria

- [ ] ...
- [ ] Relevant tests added/updated (see `../../05-development/TESTING_STRATEGY.md`)
- [ ] Affected documentation updated

## Implementation Summary (Fill on Completion)

- **Changes made:** ...
- **Docs updated:** ...
```

---

## 4. References

- [MVP Implementation Plan](../01-product/MVP_PLAN.md)
- [Documentation Maintenance Policy & Skill Rules](../05-development/DOCUMENTATION_MAINTENANCE.md)
- [Testing Strategy](../05-development/TESTING_STRATEGY.md)
