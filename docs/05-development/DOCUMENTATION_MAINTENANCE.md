# Documentation Standards, Maintenance Policy & Skill Rules

- **Purpose:** Define Ishaara's documentation standards, maintenance policy, and exact output rules for installed Matt Pocock and security skills.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Documentation Index](../README.md) | [Agent Instructions](../../AGENTS.md) | [Testing Strategy](./TESTING_STRATEGY.md) | [Backlog](../06-tickets/BACKLOG.md)

---

## 1. Documentation Standards

Every important document in `docs/` must include:

- **Title** (`# Document Title`)
- **Purpose** (1–2 sentences describing what the document governs)
- **Status** (`Draft`, `Approved`, or `Superseded`)
- **Last updated** (`YYYY-MM-DD`)
- **Related documents** (relative Markdown links to parent/peer docs)
- **Main content**
- **References** (primary sources, specs, or external links where applicable)

### Writing Rules
- Use consistent GitHub-flavored Markdown.
- Use **relative links** between documents inside the repository (for example, `../02-architecture/TRD.md`).
- Avoid unnecessary duplication: keep one canonical home per fact and cross-link from other docs.
- Maintain consistent domain terminology across product, architecture, code, and tests.
- Record significant architectural trade-offs as ADRs in `docs/02-architecture/adr/`.
- Explicitly distinguish **verified facts** from **assumptions** and **proposals**.
- Never include API keys, passwords, tokens, or real secrets in documentation.
- Do not place project documentation in random folders outside `docs/` (except standard entry points like root `README.md`, `AGENTS.md`, or component-scoped READMEs already planned in [FILE_STRUCTURE.md](../03-technical/FILE_STRUCTURE.md)).

---

## 2. Documentation Maintenance Policy

1. **Update in place:** Update existing canonical documents instead of creating duplicate files.
2. **Keep the master index current:** Whenever a document is added, moved, approved, or superseded, update [docs/README.md](../README.md).
3. **Require specification references on tickets:** Every ticket in `docs/06-tickets/tickets/` must link to its relevant PRD, architecture, and technical specifications.
4. **Record implementation changes on completion:** Every completed ticket must record relevant implementation changes and update any affected architecture, API, schema, or testing docs.
5. **Supersede rather than silently delete:** Mark obsolete documents `Status: Superseded` and link to the replacement document instead of silently deleting institutional knowledge.
6. **Maintain end-to-end traceability:** Keep clear links across:
   `Requirements (01-product/)` -> `Architecture & Specs (02-architecture/, 03-technical/, 04-ai-recognition/)` -> `Tickets (06-tickets/)` -> `Implementation` -> `Tests (05-development/TESTING_STRATEGY.md & tests/)`.

---

## 3. Rules for Installed Matt Pocock Skills

The following rules apply specifically to globally installed Matt Pocock skills verified in `/Users/adityapandit/.gemini/config/skills/` and override default skill output paths where needed so all artifacts stay inside Ishaara's documentation structure:

| Installed Skill | Required Output Location | Ishaara Rules |
| --- | --- | --- |
| `grill-with-docs` (invokes `grilling` + `domain-modeling`) | `docs/01-product/` and `docs/02-architecture/` | Store refined requirements in `docs/01-product/`; store canonical glossary entries (`GLOSSARY.md`) and ADRs (`adr/NNNN-slug.md`) in `docs/02-architecture/`. |
| `domain-modeling` | `docs/02-architecture/` | Maintain `docs/02-architecture/GLOSSARY.md`, domain model docs, and `docs/02-architecture/adr/` (overriding the skill's default root `GLOSSARY.md` / `docs/adr/` paths). |
| `research` | `docs/09-research/` | Save primary-source research findings as Markdown in `docs/09-research/`. Always include **Sources**, **Findings**, **Limitations**, and **Recommendations**. |
| `to-spec` | Category matching the subject (`01-product/`, `02-architecture/`, `03-technical/`, `04-ai-recognition/`, `07-security/`, `08-deployment/`) | Store technical specifications in the appropriate category under `docs/` and cross-reference [PRD.md](../01-product/PRD.md) and [TRD.md](../02-architecture/TRD.md). |
| `to-tickets` | `docs/06-tickets/BACKLOG.md` and `docs/06-tickets/tickets/` | Maintain the master backlog in `docs/06-tickets/BACKLOG.md` and individual tickets in `docs/06-tickets/tickets/` (overriding the default `.scratch/` path). Use unique IDs (`ISH-001`, `ISH-002`, `ISH-003`, ...). Include objectives, scope, dependencies/blockers, implementation notes, spec references, and acceptance criteria. |
| `implement` / `implement-spec` | Relevant `docs/` files + code | Follow the referenced ticket and technical specification. Update affected documentation whenever implementation changes architecture, schemas, APIs, or behavior. |
| `tdd` | `docs/05-development/TESTING_STRATEGY.md` | Follow red-green-refactor at pre-agreed seams and update [TESTING_STRATEGY.md](./TESTING_STRATEGY.md) whenever new test seams, fixtures, or testing conventions are established. |

> **Rule:** Use only skills that are actually installed and verified. Do not invent skill names or undocumented capabilities.

---

## 4. Rules for Project-Local Security Skills

Project-local security skills live in `.agents/skills/` (verified):

- `security-guidance` — Apply proactively during planning and coding for input handling, auth, storage, network/API, file I/O, crypto, secrets, and logging.
- `ai-security-verification` — Store AISVS assessments and gap analyses for `recognition/` and AI integrations in `docs/07-security/`.
- `api-security-review` — Store OWASP API Top 10 audit reports for `backend/` and local inference APIs in `docs/07-security/`.
- `web-security-review` — Store OWASP Web Top 10 reviews for `extension/` and `backend/` in `docs/07-security/`.
- `code-review-security` — Use for pre-merge security reviews; record durable findings in `docs/07-security/` or relevant tickets.
- `iac-security-review` — Use when reviewing `infrastructure/aws/` and `docker-compose.yml`; store reports in `docs/07-security/`.
- `sca-audit` — Use when auditing `backend/requirements.txt`, `backend/pyproject.toml`, and `extension/package.json`.
- `secrets-scan` — Use before commits/merges and repository audits; never write raw secrets into reports or docs.

---

## 5. Git & Safety Constraints for Documentation

- Keep `docs/` version-controlled; never add `docs/` to `.gitignore`.
- Never commit secrets, raw video frames, or restricted model weights.
- Flag outdated or conflicting information explicitly rather than silently discarding prior decisions.

---

## 6. References

- [Documentation Index](../README.md)
- [Project Agent Instructions](../../AGENTS.md)
- [File Structure](../03-technical/FILE_STRUCTURE.md)
