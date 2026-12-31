# Development Roadmap

**Current stage:** Product definition and architecture research.

This roadmap is deliberately milestone-based rather than date-based. Each phase should produce reviewable artifacts and validation evidence before the next phase expands scope.

## Milestone 000 — Repository and product foundation

**Objective:** Establish a coherent source of truth.

Deliverables:
- Product vision and foundational principles.
- Foundational product specification.
- Logical system overview.
- Universal Experience Design requirements.
- AI-agent repository guidance.
- Open questions and decision tracking.

**Exit criteria:** Core terminology, principles, and system boundaries are internally consistent; unresolved decisions are explicit.

## Milestone 001 — Architecture and experience definition

**Objective:** Convert the concept into testable interaction and system specifications.

Deliverables:
- Concierge interaction lifecycle and conversation patterns.
- User journeys for vague intent, learning, research, creation, and execution.
- Personal intelligence and memory lifecycle.
- Data scopes and permission model.
- Persistent and dynamically assembled specialist lifecycle.
- Specialist collaboration and disagreement protocol.
- Experience-mode parity requirements.
- Department capability contracts.
- Accessibility interaction and validation matrix.
- Initial threat model and trust boundaries.
- Architecture decision records for consequential choices.

**Exit criteria:** A prototype can be scoped without guessing about core behavior, permissions, or accessibility expectations.

## Milestone 002 — Technical feasibility and prototype plan

**Objective:** Select a minimal, replaceable technology approach.

Deliverables:
- Candidate architecture and alternatives.
- Model and tool adapter contracts.
- Identity and authorization approach.
- Storage and retrieval options.
- Local versus hosted processing analysis.
- Privacy and security threat model.
- Prototype scope, evaluation plan, and cost assumptions.

**Exit criteria:** Major technical choices have documented rationale, risks, and a reversible path where possible.

## Milestone 003 — Core interaction prototype

**Objective:** Test whether concierge-led interaction and continuity are useful.

Candidate capabilities:
- Workspace-first interface.
- Conversational concierge.
- Personal home base.
- Persistent project context.
- One persistent specialist.
- One dynamically assembled specialist workflow.
- Accessible text-first interaction and alternative input/output support.

**Exit criteria:** Users can express an intention, reach a useful workflow, and resume the work with context intact.

## Milestone 004 — Department and tool orchestration prototype

**Objective:** Demonstrate that departments are functional compositions, not decorative rooms.

Candidate capabilities:
- Academy or Research Institute.
- Creative Studio or Engineering Workshop.
- Collaboration Chamber.
- Tool-connected execution with permission checks.
- Evidence and uncertainty presentation.
- Project artifact management.

**Exit criteria:** At least two materially different workflows operate through shared underlying services.

## Milestone 005 — Accessibility and experience parity

**Objective:** Validate accessible use across modes and interaction styles.

Deliverables:
- Manual assistive technology testing.
- Disabled-user research and compensated usability studies.
- Accessibility regression suite.
- Workspace and Companion parity review.
- Immersive mode non-immersive alternatives.
- Remediation of critical barriers.

**Exit criteria:** Evidence demonstrates that the prototype supports its declared access paths; known limitations are documented.

## Milestone 006 — Immersive environment

**Objective:** Add spatial presentation without creating a dependency on it.

Deliverables:
- Spatial navigation prototype.
- Department representations.
- Specialist presentation options.
- Shared project state across modes.
- Equivalent non-spatial access.

**Exit criteria:** Immersive presentation adds value while preserving functional parity and accessibility.

## Milestone 007 — Community and extensibility

**Objective:** Establish safe participation and ecosystem expansion.

Deliverables:
- Shared project permissions.
- Commons collaboration model.
- Institutional Exchange capability contracts.
- Third-party integration review.
- Moderation and governance model.
- Portability and export validation.

**Exit criteria:** External contributors can add capabilities without bypassing security, privacy, or accessibility requirements.

## Cross-cutting release gates

Every milestone must consider:

- Accessibility.
- Privacy and security.
- Human agency and informed consent.
- Data ownership and portability.
- Evidence, provenance, and uncertainty.
- Reliability and degraded operation.
- Cost and resource use.
- Documentation and testability.

## Current priority

Begin Milestone 001. Do not begin broad application implementation or commit to a production stack until its key interaction, permission, context, and accessibility contracts are sufficiently defined.
