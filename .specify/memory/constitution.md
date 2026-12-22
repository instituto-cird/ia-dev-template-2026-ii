<!--
Sync Impact Report
Version change: unratified template → 1.0.0 (initial ratification; no prior
governance version or values were recorded).
Modified principles:
- Principle 1 name placeholder → I. Incremental Strangler Migration
- Principle 2 name placeholder → II. Human Ownership of AI-Assisted Work
- Principle 3 name placeholder → III. Tested Behavior and Green Quality Gates
- Principle 4 name placeholder → IV. Safe, Fictional Payment Context
- Principle 5 name placeholder → V. Simple, Reproducible Modularity
Added sections: Additional Constraints; Development Workflow.
Removed sections: None.
Templates and guidance:
- ✅ .specify/templates/plan-template.md — explicit pre/post-design gates.
- ✅ .specify/templates/spec-template.md — compatibility and safety requirements.
- ✅ .specify/templates/tasks-template.md — required tests for behavior changes.
- ✅ .github/agents/speckit.tasks.agent.md — test-task generation aligned.
- ✅ .github/agents/speckit.implement.agent.md — test-first rule clarified.
- ✅ .github/agents/speckit.constitution.agent.md — workflow reviewed; no changes needed.
- ✅ README.md, AI_USAGE.md, docs/AI_CODE_SMELLS.md — reviewed; existing guidance
  already aligns, so no edits were needed.
- ✅ .specify/templates/commands/*.md — no such directory exists; Speckit commands
  are represented by .github/agents and .github/prompts.
Follow-up TODOs:
- TODO(RATIFICATION_DATE): The original adoption date is not recorded in the
  repository or the supplied governance context.
-->

# ia-dev-template Constitution

## Core Principles

### I. Incremental Strangler Migration
New capabilities MUST grow around LegacyPay in small, independently verifiable
increments. A change that touches an existing behavior MUST identify the affected
interface and preserve its established contract while the legacy path remains in
service. Retiring or redirecting a legacy path MUST be supported by regression
evidence and an explicit migration or rollback plan; a big-bang rewrite is out of
scope. This protects service continuity while students practice the strangler-fig
pattern.

### II. Human Ownership of AI-Assisted Work
The student acting as Agent Manager MUST read, understand, and take responsibility
for every accepted code and design change. AI output MUST be verified against
requirements, documentation, tests, and repository conventions; AI-generated tests
do not replace human validation of business behavior. No change may be merged if
its owner cannot explain its purpose and trade-offs. Material AI-assisted decisions,
multi-file edits, command execution, debugging, and rejected or corrected
suggestions MUST be recorded in the repository's `AI_USAGE.md` when its recording
criteria apply. This keeps delegation accountable and makes learning assessable.

### III. Tested Behavior and Green Quality Gates
Every change to runtime behavior, an external contract, or a security control MUST
include deterministic tests for its intended behavior and relevant failure or
boundary cases. Tests MUST be written before implementation when practical, and
contract or migration tests MUST precede retiring the old path. Documentation-only
or non-behavioral configuration changes may omit tests when the reason is recorded
in the plan or review. Before a pull request is considered complete, the applicable
repository CI MUST pass; its current gates include lockfile consistency, Ruff,
Mypy, Bandit, dependency auditing, pytest, and at least 60% coverage for `app/`.
This makes incremental change observable and limits regressions without imposing
unestablished universal TDD.

### IV. Safe, Fictional Payment Context
This educational repository MUST use fictional/sample LegacyPay data and mock
integrations by default. It MUST NOT process real payments, store real cardholder
data, or claim PCI compliance. Secrets MUST come from local environment
configuration or an approved secret manager, never committed source; logs and
errors MUST NOT expose credentials, card numbers, CVVs, or other sensitive values.
External input MUST be validated and failures handled explicitly. Tests and demos
MUST use synthetic data and mocked providers. These rules keep exercises safe and
prevent a teaching scaffold from being mistaken for a production payment system.

### V. Simple, Reproducible Modularity
Changes MUST use the existing project boundaries (`app/`, `agent/`, and
`agent/tools/`) unless the plan justifies a different structure. New abstractions
MUST solve a demonstrated requirement; speculative layers, unexplained complexity,
and duplicate implementations are not permitted. Dependencies MUST be declared
through `pyproject.toml`, resolved with `uv`, and kept reproducible in the committed
`uv.lock`; dependency or lockfile changes MUST pass the repository's lock and
security checks. This keeps a multi-module course template understandable and
repeatable across student environments.

## Additional Constraints

- The supported runtime is Python 3.14 (`>=3.14,<3.15`); `uv` 0.13.4 or newer is
  required. The checked-in `.python-version`, `pyproject.toml`, and CI configuration
  define the authoritative versions.
- The established stack is FastAPI with Pydantic v2 for the API, Streamlit for the
  optional UI, pytest/pytest-asyncio for tests, and Docker Compose for reproducible
  demos. New technology or infrastructure MUST be justified by a concrete feature
  need and reflected in the lockfile and relevant documentation.
- `uv.lock` MUST stay synchronized with `pyproject.toml`. The configured seven-day
  package-age delay MUST remain in force; any package-specific exception MUST be
  explicit and documented alongside the dependency decision.
- The CI policy currently runs Ruff over the repository, Mypy and Bandit over
  `app/`, pip-audit over locked dependencies, and pytest with a 60% coverage
  threshold for `app/`. Plans MUST accurately identify this scope and MUST NOT
  imply that a check covers paths it does not scan.
- `data/merchants_sample.json` and the LegacyPay case are fictional teaching
  materials. Features MUST preserve that boundary and MUST NOT imply production
  readiness or regulatory certification.

## Development Workflow

- Feature work MUST state the user or learning outcome, affected LegacyPay
  behavior/contracts, safety boundaries, and a verifiable acceptance outcome before
  implementation.
- Work MUST be delivered as reviewable increments through a pull request. The
  `main` branch is protected; a change MUST NOT be merged with failing CI.
- Reviews MUST verify compatibility where applicable, deterministic tests,
  validation and failure handling, safe handling of data/secrets, and alignment
  with this Constitution. Reviewers MUST inspect AI-related code smells in
  `docs/AI_CODE_SMELLS.md`; automated checks do not replace human review.
- Documentation and examples MUST be updated when a feature changes supported
  behavior, setup, operation, or student-facing expectations. A migration touching
  an existing path MUST document its transition and rollback/retention strategy.
- AI use MUST follow the repository's “Copiloto, no Piloto Automático” policy:
  the student reviews proposed changes and validates their result rather than
  delegating final judgment to an agent.

## Governance

This Constitution governs feature specifications, plans, tasks, implementation,
and reviews. A conflicting lower-level artifact MUST be corrected or explicitly
escalated as a proposed amendment; it MUST NOT silently weaken a constitutional
requirement.

An amendment MUST be proposed in a pull request that explains its rationale,
compatibility impact, and affected templates or runtime guidance. The repository
maintainers MUST review and approve the amendment. The same change MUST update this
file's Sync Impact Report and all affected dependent artifacts. The report MUST
identify pending work rather than imply an incomplete synchronization is finished.

Semantic versioning applies to this Constitution: MAJOR for incompatible removal
or redefinition of a principle or governance rule, MINOR for a new principle or
material expansion, and PATCH for clarifications or non-semantic corrections.
Every amendment MUST update the version and last-amended date. The original
ratification date remains unchanged; if it cannot be established from project
records, it MUST remain an explicitly explained TODO until verified.

Every feature plan MUST include a Constitution Check before research and repeat it
after design. Pull-request reviewers MUST check compliance with applicable
principles and quality gates. Any exception MUST name the violated rule, justify
why it is necessary, describe a safer alternative considered, and receive
maintainer approval before implementation.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): original adoption date not recorded | **Last Amended**: 2026-12-01
