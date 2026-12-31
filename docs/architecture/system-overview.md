# System Overview

**Status:** Proposed logical architecture; not an implementation specification.

## 1. Architectural premise

The Institute is a user-facing experience and orchestration environment over modular intelligence providers, tools, personal context, and collaborative workflows.

The immersive building is one possible interface. It is not the system's source of truth and must never be the only way to reach a capability.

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

- **Presentation is not orchestration.** Changing from immersive to workspace mode must not change the underlying task or permission semantics.
- **Memory is not a transcript dump.** Persistent knowledge needs scope, provenance, retention rules, and user controls.
- **Specialist identity is not unrestricted access.** Every specialist operates within explicit project and data permissions.
- **Model providers are replaceable dependencies.** The product should avoid binding core user state to a single provider's proprietary format.
- **Departments are compositions of capabilities.** A department may use multiple tools and specialists; it need not map one-to-one to a model or microservice.
- **Simulation is not evidence.** Modeled outputs must disclose assumptions and uncertainty.
- **Suggestions are not actions.** The system must distinguish recommendation, authorization, attempt, and confirmed completion.

## 4. Conceptual request lifecycle

1. A user expresses an intention through any supported input modality.
2. The experience layer provides the input in an accessible form.
3. The concierge interprets the intention using only authorized context.
4. The system identifies uncertainty and asks focused questions when necessary.
5. The concierge proposes a department, workflow, or specialist team.
6. The user chooses or approves the direction where appropriate.
7. The orchestrator creates a scoped task and checks permissions.
8. Specialists and tools perform authorized work.
9. Results are synthesized with provenance, limitations, and unresolved questions.
10. The user reviews, redirects, accepts, or rejects the result.
11. Approved project artifacts and decisions are stored with appropriate scope.
12. The same work remains available in other experience modes.

## 5. Context and data scopes

At minimum, distinguish:

- **Personal scope:** private preferences and user-controlled memory.
- **Project scope:** context shared only with authorized project participants.
- **Session scope:** temporary information needed for a current interaction.
- **Institutional/public scope:** intentionally published resources and community knowledge.

Do not silently promote session or project information into personal or public memory. Define explicit rules for retention, sharing, deletion, and derived artifacts.

## 6. Specialist lifecycle

A specialist should have:

- Stable identifier and declared role.
- Capability description and limitations.
- User-selected presentation preferences.
- Authorized context scopes.
- Defined memory policy.
- Tool permissions.
- Provenance and action history.
- A lifecycle state (available, active, paused, archived, or removed).

Persistent specialists may be reused across projects only within explicit permissions. Dynamically assembled specialists receive task-bounded context and access, then relinquish access when their participation ends unless the user authorizes continued involvement.

## 7. Accessibility as a cross-cutting service

Accessibility cannot be delegated to the experience layer alone. Every capability must expose semantics and interaction patterns that can be rendered through multiple modalities. Orchestration and specialist behavior must respect user accessibility preferences, such as concise language, additional processing time, captions, or alternative communication.

## 8. Reliability and degraded operation

The architecture should define behavior when a model, provider, tool, or network connection is unavailable. Preserve user work locally where appropriate, expose service limitations, and provide alternative interaction paths. Never imply a task completed if the external system did not confirm completion.

## 9. Open architecture questions

- Which components require a trusted server boundary?
- Which personal data can remain local or end-to-end encrypted?
- How should identity and authorization be represented across providers?
- What common interface contract should models and tools implement?
- How are agent plans validated before execution?
- How should conflicting specialist outputs be represented?
- What are the minimum audit events and retention periods?
- Which operations can safely work offline?
- How can accessibility metadata and user preferences travel across integrations?
- What deployment topology supports both individuals and collaborative institutions?

These questions must be answered through research and threat modeling before selecting a production stack.
