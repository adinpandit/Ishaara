# Ishaara — Agent & Documentation Instructions

- **Purpose:** Project-wide instructions for AI agents working in the Ishaara repository, covering documentation structure, Matt Pocock skill output locations, security skills, and safety constraints.
- **Status:** Draft
- **Last updated:** 2026-12-19
- **Related documents:** [Repository README](./README.md) | [Master Documentation Index](./docs/README.md) | [Documentation Maintenance Policy](./docs/05-development/DOCUMENTATION_MAINTENANCE.md) | [Testing Strategy](./docs/05-development/TESTING_STRATEGY.md)

---

## 1. Documentation System

All project documentation lives under `docs/` and is indexed in [docs/README.md](./docs/README.md):

- `docs/01-product/` — Product requirements (`PRD.md`), MVP roadmap (`MVP_PLAN.md`), product scope/requirements
- `docs/02-architecture/` — System architecture (`TRD.md`), domain models, `GLOSSARY.md`, and ADRs (`docs/02-architecture/adr/`)
- `docs/03-technical/` — Technical contracts (`API_SPECIFICATION.md`, `DATABASE_SCHEMA.md`, `FILE_STRUCTURE.md`)
- `docs/04-ai-recognition/` — Model evaluation (`MODEL_EVALUATION.md`), preprocessing, adapters, calibration
- `docs/05-development/` — Standards & policies (`DOCUMENTATION_MAINTENANCE.md`), `TESTING_STRATEGY.md`, dev setup
- `docs/06-tickets/` — Master backlog (`BACKLOG.md`) and individual tickets (`tickets/ISH-NNN-*.md`)
- `docs/07-security/` — Threat models, privacy controls, OWASP ASVS/AISVS reviews
- `docs/08-deployment/` — AWS/CloudFormation deployment guides, env references, packaging runbooks
- `docs/09-research/` — Primary-source research findings

Follow the full formatting and maintenance rules in [docs/05-development/DOCUMENTATION_MAINTENANCE.md](./docs/05-development/DOCUMENTATION_MAINTENANCE.md):

- Update existing canonical documents instead of creating duplicates.
- Keep [docs/README.md](./docs/README.md) updated when adding, moving, or superseding docs.
- Mark obsolete documents `Status: Superseded` rather than silently deleting them.
- Use relative links between docs and never include secrets or credentials.

---

## 2. Installed Matt Pocock Skill Rules

When using globally installed Matt Pocock skills in this repo, use these Ishaara-specific locations instead of generic defaults:

- **`grill-with-docs`** (`grilling` + `domain-modeling`): Store requirements in `docs/01-product/`; store glossary entries and architectural decisions in `docs/02-architecture/` (`GLOSSARY.md`, `adr/`).
- **`domain-modeling`**: Store domain models, `GLOSSARY.md`, and ADRs in `docs/02-architecture/`.
- **`research`**: Store primary-source findings in `docs/09-research/` with sources, findings, limitations, and recommendations.
- **`to-spec`**: Store technical specs in the appropriate `docs/` category and cross-reference `docs/01-product/PRD.md` and `docs/02-architecture/TRD.md`.
- **`to-tickets`**: Maintain the master backlog in `docs/06-tickets/BACKLOG.md` and individual tickets in `docs/06-tickets/tickets/` using IDs `ISH-001`, `ISH-002`, etc. Include objectives, scope, dependencies, implementation notes, spec links, and acceptance criteria.
- **`implement` / `implement-spec`**: Follow the referenced ticket and technical specification. Update affected documentation whenever implementation alters architecture, APIs, schemas, or behavior.
- **`tdd`**: Test at pre-agreed seams and update `docs/05-development/TESTING_STRATEGY.md` as testing conventions or seams evolve.

Only invoke skills that are actually installed and available.

---

## 3. Project-Local Security Skills (`.agents/skills/`)

The repository includes 8 local security skills in `.agents/skills/`:

- `security-guidance` (use proactively when planning or writing security-sensitive code)
- `ai-security-verification` (OWASP AISVS for `recognition/` and AI pipelines)
- `api-security-review` (OWASP API Top 10 for `backend/` and local inference APIs)
- `web-security-review` (OWASP Web Top 10 for `extension/` and `backend/`)
- `code-review-security` (OWASP Top 10 / ASVS code reviews)
- `iac-security-review` (`infrastructure/aws/` and container config reviews)
- `sca-audit` (dependency CVE scanning)
- `secrets-scan` (hardcoded credential detection)

Store durable security review reports and checklists in `docs/07-security/` (with all sensitive values redacted).

---

## 4. Repository Safety & Privacy Baseline

- Keep `docs/` version-controlled (never ignore `docs/` in `.gitignore`).
- Do not upload or persist raw meeting video/frames by default.
- Keep ASL and ISL adapters, preprocessing, and label maps strictly separate.
- Keep API keys (such as `SARVAM_API_KEY`) server-side; never expose secrets in the Chrome extension or documentation.
- Do not commit restricted model weights or datasets unless their license explicitly permits redistribution.

---

## 5. Model Availability and Validation

- Never assume pretrained models are downloaded or available.
- Never implement model integration before checkpoint validation.
- ASL and ISL must have separate model adapters.
- Verify preprocessing, label ordering and tensor dimensions.
- Record model provenance and licensing.
- Never fabricate model accuracy or performance results.
- Keep model weights outside Git unless explicitly approved.
