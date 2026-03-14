<!--
Sync Impact Report
- Version change: template placeholder CONSTITUTION_VERSION -> 1.0.0
- Modified principles:
	- template placeholder PRINCIPLE_1_NAME -> I. Spec-As-Source
	- template placeholder PRINCIPLE_2_NAME -> II. Constitution-Governed Execution
	- template placeholder PRINCIPLE_3_NAME -> III. Test-First and Evidence-Backed Changes
	- template placeholder PRINCIPLE_4_NAME -> IV. Incremental, Independently Verifiable Delivery
	- template placeholder PRINCIPLE_5_NAME -> V. Agent-Agnostic and Cross-Platform Consistency
- Added sections:
	- Operational Constraints
	- Workflow and Quality Gates
- Removed sections:
	- None
- Templates requiring updates:
	- ✅ .specify/templates/plan-template.md
	- ✅ .specify/templates/spec-template.md
	- ✅ .specify/templates/tasks-template.md
	- ⚠ pending: .specify/templates/commands/*.md (directory not present in this workspace)
- Runtime guidance updates:
	- ✅ README.md (agent-specific wording + constitution path fix)
- Follow-up TODOs:
	- None
-->

# Spec Kit Constitution

## Core Principles

### I. Spec-As-Source
All material feature work MUST originate from executable specification artifacts:
`spec.md`, `plan.md`, and `tasks.md`. Implementation work MUST trace to a user story,
requirement, or task in those artifacts. Direct implementation without current design
artifacts is prohibited, except for emergency fixes that include same-day artifact
backfill.

Rationale: Spec-Driven Development succeeds only when intent, design, and execution
stay synchronized.

### II. Constitution-Governed Execution
Every implementation plan MUST include an explicit Constitution Check and MUST either
pass all gates or document justified exceptions in Complexity Tracking. Teams MUST
treat constitution violations as blockers until approved by maintainers.

Rationale: Governance only works when principles are operationalized as enforceable
gates rather than advisory text.

### III. Test-First and Evidence-Backed Changes
Behavior-changing and defect-fixing code MUST include tests that fail before
implementation and pass after implementation. Documentation-only, comment-only, and
non-behavioral configuration changes MAY omit tests when the omission is explicitly
recorded in the task list.

Rationale: The red-green feedback loop creates verifiable confidence while allowing
pragmatic exceptions for non-executable changes.

### IV. Incremental, Independently Verifiable Delivery
Tasks MUST be organized by user story priority, and each story MUST define an
independent test proving end-to-end value. MVP scope MUST be deliverable by completing
User Story 1 plus required foundational work.

Rationale: Independent slices reduce risk, improve reviewability, and enable iterative
release without cross-story lock-in.

### V. Agent-Agnostic and Cross-Platform Consistency
Project guidance MUST remain agent-agnostic and MUST avoid coupling process rules to
a single AI assistant. Automation support MUST preserve parity across Bash and
PowerShell workflows for equivalent operations.

Rationale: Spec Kit is a multi-agent, cross-platform toolkit; governance must preserve
portability and avoid vendor lock-in.

## Operational Constraints

- Templates and generated artifacts MUST use concrete, testable language and avoid
	unresolved ambiguity markers at handoff time unless explicitly flagged as
	`NEEDS CLARIFICATION` with an owner.
- New workflow or template changes MUST preserve backward compatibility for existing
	command flows or include an explicit migration note.
- Process documentation MUST reference workspace-relative paths that reflect actual
	project layout.

## Workflow and Quality Gates

1. Constitution-first: establish or amend governing principles before major feature
	design changes.
2. Specification flow: produce `spec.md`, then `plan.md`, then `tasks.md`, and then
	implementation.
3. Validation checkpoints:
	- `plan.md` MUST include Constitution Check gates and any justified exceptions.
	- `tasks.md` MUST show user-story grouping, dependency order, and test strategy.
	- Implementation review MUST confirm traceability to tasks and requirements.
4. Pull requests SHOULD document which constitutional principles were applied and note
	any approved exceptions.

## Governance

This constitution supersedes conflicting process guidance within this repository.

Amendment Policy:
- Amendments MUST include a rationale, impact assessment, and synchronization updates
	for dependent templates and guidance files.
- Amendments require maintainer approval in a reviewed pull request.

Versioning Policy:
- MAJOR: Backward-incompatible governance changes or principle removals/redefinitions.
- MINOR: New principle/section or materially expanded mandatory guidance.
- PATCH: Clarifications, wording improvements, and non-semantic refinements.

Compliance Review Expectations:
- All plan and task artifacts MUST be checked against this constitution during review.
- Non-compliance MUST be resolved before merge or documented as an approved exception
	with a follow-up issue.

**Version**: 1.0.0 | **Ratified**: 2026-03-14 | **Last Amended**: 2026-03-14
