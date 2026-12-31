# Development Roadmap

**Current stage:** Product definition and architecture research.

This roadmap is milestone-based rather than date-based. Each phase should produce reviewable artifacts and validation evidence before the next phase expands scope.

## Milestone 000 — Repository and product foundation

**Objective:** Establish a coherent source of truth.

Deliverables: product vision and foundational principles; foundational product specification; logical system overview; Universal Experience Design requirements; AI-agent repository guidance; open questions and decision tracking.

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

Deliverables: candidate architecture and alternatives; model and tool adapter contracts; identity and authorization approach; storage and retrieval options; local versus hosted processing analysis; privacy and security threat model; prototype scope, evaluation plan, and cost assumptions.

**Exit criteria:** Major technical choices have documented rationale, risks, and a reversible path where possible.

## Milestone 003 — Core interaction prototype

**Objective:** Test whether concierge-led interaction and continuity are useful.

Candidate capabilities: workspace-first interface; conversational concierge; personal home base; persistent project context; one persistent specialist; one dynamically assembled specialist workflow; accessible text-first interaction and alternative input/output support.

**Exit criteria:** Users can express an intention, reach a useful workflow, and resume work with context intact.

## Milestone 004 — Department and tool orchestration prototype

**Objective:** Demonstrate that departments are functional compositions, not decorative rooms.

Candidate capabilities: Academy or Research Institute; Creative Studio or Engineering Workshop; Collaboration Chamber; tool-connected execution with permission checks; evidence and uncertainty presentation; project artifact management.

**Exit criteria:** At least two materially different workflows operate through shared underlying services.

## Milestone 005 — Accessibility and experience parity

**Objective:** Validate accessible use across modes and interaction styles.

Deliverables: manual assistive technology testing; disabled-user research and compensated usability studies; accessibility regression suite; Workspace and Companion parity review; immersive mode non-immersive alternatives; remediation of critical barriers.

**Exit criteria:** Evidence demonstrates that the prototype supports its declared access paths; known limitations are documented.

## Milestone 006 — Immersive environment

**Objective:** Add spatial presentation without creating a dependency on it.

Deliverables: spatial navigation prototype; department representations; specialist presentation options; shared project state across modes; equivalent non-spatial access.

**Exit criteria:** Immersive presentation adds value while preserving functional parity and accessibility.

## Milestone 007 — Community and extensibility

**Objective:** Establish safe participation and ecosystem expansion.

Deliverables: shared project permissions; Commons collaboration model; Institutional Exchange capability contracts; third-party integration review; moderation and governance model; portability and export validation.

**Exit criteria:** External contributors can add capabilities without bypassing security, privacy, or accessibility requirements.

## Cross-cutting release gates

Every milestone must consider accessibility; privacy and security; human agency and informed consent; data ownership and portability; evidence, provenance, and uncertainty; reliability and degraded operation; cost and resource use; documentation and testability.

## Current priority

Begin Milestone 001. Do not begin broad application implementation or commit to a production stack until key interaction, permission, context, and accessibility contracts are sufficiently defined.