# System Overview

**Status:** Proposed logical architecture; not an implementation specification.

## 1. Architectural premise

The Institute is a user-facing experience and orchestration environment over modular intelligence providers, tools, personal context, and collaborative workflows. The immersive building is one possible interface. It is not the system's source of truth and must never be the only way to reach a capability.

## 2. Logical layers

### Experience layer
Provides Immersive, Workspace, and Companion modes. Responsible for presentation, navigation, input/output adaptation, and accessible interaction. It should not own canonical project data or make authorization decisions independently.

### Concierge and intent layer
Interprets user goals, identifies ambiguity, proposes destinations and workflows, and coordinates transitions. It must expose recommendations and request clarification or approval where needed.

### Orchestration layer
Plans and coordinates tasks, specialists, models, tools, and workflows. Enforces policy and permission boundaries before execution. Tracks task state and reports outcomes.

### Specialist layer
Hosts persistent personal specialists and dynamically assembled specialists. Defines identity, role, capabilities, authorized context, collaboration protocol, and lifecycle.

### Capability and integration layer
Connects models, local inference, search, document tools, creative applications, development environments, and external services through replaceable adapters.

### Personal knowledge layer
Manages user preferences, memory, project context, files, decisions, and history. Supports explicit scope, provenance, retention, export, correction, and deletion.

### Governance and trust layer
Provides identity, authentication, authorization, consent, audit events, privacy controls, safety policy, and administrative controls. These concerns apply across all layers.

## 3. Core architectural boundaries

- Presentation is not orchestration. Changing modes must not change task or permission semantics.
- Memory is not a transcript dump. Persistent knowledge needs scope, provenance, retention rules, and user controls.
- Specialist identity is not unrestricted access. Every specialist operates within explicit project and data permissions.
- Model providers are replaceable dependencies. Core user state must not be bound to one provider's proprietary format.
- Departments are compositions of capabilities, not one-to-one mappings to models or services.
- Simulation is not evidence. Modeled outputs disclose assumptions and uncertainty.
- Suggestions are not actions. Distinguish recommendation, authorization, attempt, and confirmed completion.

## 4. Conceptual request lifecycle

1. A user expresses an intention through any supported input modality.
2. The experience layer makes the input available in an accessible form.
3. The concierge interprets the intention using only authorized context.
4. The system identifies uncertainty and asks focused questions when necessary.
5. The concierge proposes a department, workflow, or specialist team.
6. The user chooses or approves the direction where appropriate.
7. The orchestrator creates a scoped task and checks permissions.
8. Specialists and tools perform authorized work.
9. Results are synthesized with provenance, limitations, and unresolved questions.
10. The user reviews, redirects, accepts, or rejects the result.
11. Approved artifacts and decisions are stored with appropriate scope.
12. The same work remains available in other experience modes.

## 5. Context and data scopes

Distinguish personal scope (private preferences and user-controlled memory); project scope (context shared only with authorized participants); session scope (temporary interaction information); and institutional/public scope (intentionally published resources). Do not silently promote session or project information into personal or public memory.

## 6. Specialist lifecycle

A specialist should have a stable identifier, declared role, capability description and limitations, user-selected presentation preferences, authorized context scopes, defined memory policy, tool permissions, provenance and action history, and lifecycle state.

Persistent specialists may be reused across projects only within explicit permissions. Dynamically assembled specialists receive task-bounded context and access, then relinquish access when participation ends unless the user authorizes continued involvement.

## 7. Accessibility as a cross-cutting service

Accessibility cannot be delegated to the experience layer alone. Every capability must expose semantics and interaction patterns that can be rendered through multiple modalities. Orchestration and specialist behavior must respect user accessibility preferences.

## 8. Reliability and degraded operation

Define behavior when a model, provider, tool, or network connection is unavailable. Preserve user work locally where appropriate, expose service limitations, and provide alternative interaction paths. Never imply a task completed if the external system did not confirm completion.

## 9. Open architecture questions

- Which components require a trusted server boundary?
- Which personal data can remain local or end-to-end encrypted?
- How should identity and authorization be represented across providers?
- What common interface contract should models and tools implement?
- How are agent plans validated before execution?
- How should conflicting specialist outputs be represented?
- What are the minimum audit events and retention periods?
- Which operations can safely work offline?
- How can accessibility metadata and preferences travel across integrations?
- What deployment topology supports individuals and collaborative institutions?

Answer through research and threat modeling before selecting a production stack.