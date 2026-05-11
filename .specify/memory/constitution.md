<!--
Sync Impact Report
Version change: template → 1.0.0
Modified principles:
- Template Principle 1 → I. Specification-First Delivery
- Template Principle 2 → II. User-Value Slices
- Template Principle 3 → III. Testable Requirements and Validation
- Template Principle 4 → IV. Simplicity and Explicit Tradeoffs
- Template Principle 5 → V. Traceable Automation
Added sections:
- Quality Standards
- Development Workflow
Removed sections:
- None
Templates requiring updates:
- ✅ .specify/templates/plan-template.md
- ✅ .specify/templates/spec-template.md
- ✅ .specify/templates/tasks-template.md
- ⚠ .specify/templates/commands/*.md (directory not present)
Follow-up TODOs:
- None
-->
# Demo Codex Constitution

## Core Principles

### I. Specification-First Delivery
Every feature MUST start with a written specification before implementation work begins. The
specification MUST state user goals, prioritized scenarios, functional requirements, measurable
success criteria, edge cases, and assumptions. Implementation details MUST NOT replace missing
requirements; any unknown that affects scope, behavior, data, or risk MUST be marked as a
clarification item before planning.

Rationale: A clear specification is the source of truth for planning, task generation, review, and
implementation decisions.

### II. User-Value Slices
Features MUST be decomposed into independently testable user stories ordered by priority. The P1
story MUST be a viable MVP that delivers observable user value on its own. Later stories MAY depend
on shared foundation work but MUST remain independently demonstrable and MUST NOT require unrelated
stories to be complete before their own value can be validated.

Rationale: Incremental delivery reduces risk and lets the team validate useful outcomes early.

### III. Testable Requirements and Validation
Requirements, acceptance scenarios, and success criteria MUST be measurable or directly verifiable.
Plans and tasks MUST define how each story will be validated independently. Automated tests SHOULD
be created for contract, integration, regression, or high-risk behavior whenever the feature changes
runtime behavior; if automated tests are omitted, the plan MUST document the reason and provide a
manual validation path.

Rationale: Testable requirements prevent ambiguous completion claims and make implementation review
repeatable.

### IV. Simplicity and Explicit Tradeoffs
Solutions MUST prefer the simplest design that satisfies the approved specification. New frameworks,
services, data stores, architectural layers, or cross-cutting abstractions MUST be justified in the
plan when a simpler alternative exists. Complexity that violates this constitution MUST be recorded
with the rejected simpler alternative and the reason it is insufficient.

Rationale: Explicit tradeoffs keep the codebase maintainable and prevent speculative architecture.

### V. Traceable Automation
Generated artifacts, tasks, implementation changes, and validation evidence MUST remain traceable to
specification requirements and user stories. Task lists MUST include concrete file paths, dependency
order, and clear completion criteria. Automation scripts and agent workflows MUST be safe to rerun or
MUST document when they are intentionally one-time operations.

Rationale: Traceability enables reliable handoff between specification, planning, implementation,
and review.

## Quality Standards

- Specifications MUST avoid vague adjectives unless paired with measurable criteria or acceptance
  scenarios.
- Plans MUST identify language, dependencies, storage, testing approach, target platform,
  performance goals, constraints, and scale assumptions before implementation starts.
- Tasks MUST be grouped by user story after shared setup and foundational phases.
- Cross-cutting concerns such as security, privacy, observability, performance, accessibility, and
  documentation MUST be included when relevant to the feature domain.
- Any unresolved decision that materially affects implementation MUST be recorded as a clarification
  item, assumption, or explicit risk before coding proceeds.

## Development Workflow

1. Create or update the feature specification with `/speckit-specify`.
2. Run `/speckit-clarify` when the specification contains unresolved ambiguity that affects scope,
   behavior, data, validation, or risk.
3. Generate the implementation plan with `/speckit-plan` and pass the Constitution Check before
   design work continues.
4. Generate tasks with `/speckit-tasks`; tasks MUST be actionable, dependency-ordered, and mapped to
   user stories.
5. Optionally run `/speckit-analyze` before implementation to identify inconsistencies across
   `spec.md`, `plan.md`, and `tasks.md`.
6. Implement via `/speckit-implement` or equivalent manual work, marking completed tasks and running
   the validation commands documented in the plan or quickstart.

## Governance

This constitution supersedes conflicting local practices for specification-driven development in
this repository. Amendments MUST update this file, include a Sync Impact Report, and propagate any
changed rules into affected templates or workflow guidance. Every feature plan MUST pass the
Constitution Check before Phase 0 research and again after Phase 1 design.

Versioning follows semantic versioning:

- MAJOR: Removes or redefines a principle in a way that invalidates previously compliant workflows.
- MINOR: Adds a new principle or materially expands required governance, quality gates, or workflow
  obligations.
- PATCH: Clarifies wording, fixes errors, or makes non-semantic refinements.

Compliance review is required during planning, task generation, and final implementation review.
Unresolved constitutional violations MUST be documented in the plan's Complexity Tracking section
with justification and an accepted mitigation, or the feature MUST be revised before implementation.

**Version**: 1.0.0 | **Ratified**: 2026-05-11 | **Last Amended**: 2026-05-11
