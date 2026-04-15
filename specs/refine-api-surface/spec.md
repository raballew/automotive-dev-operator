# Specification: Refine API Surface for softwarebuild-redesign.md

## User Stories

1. As a platform architect reviewing the design, I need every Go struct field and CLI command/flag to have an explicit justification, so that no unjustified API surface ships.
2. As a developer unfamiliar with Kubernetes, I need the CLI design to abstract away K8s concepts (CRDs, PVCs, PipelineRuns), so that I can build, push, and deploy artifacts without K8s knowledge.
3. As a CI/CD engineer, I need the design to address both ad-hoc builds (developer iteration) and gated builds (progressive ceremony with signing and policy gates), so that the same API serves both workflows.
4. As a Konflux integrator, I need the design to describe how Tekton Chains, Conforma, the Konflux Release Service, and Quay fit into the architecture, so that compliance is built in.
5. As a security architect, I need the design to map to the three-layer Secure Software Factory architecture (Core, Management, Distribution), so that the system meets SLSA Level 3.
6. As an AI agent or automation consumer, I need the design to specify machine-readable interfaces (JSON output, exit codes, deterministic commands), so that agents can drive the same workflows as humans.
7. As a developer using both bob and jmp, I need shared login/logout flows, a shared credential store, and consistent flag patterns, so that the two CLIs feel like one toolkit.

## Functional Requirements

### FR-1: Perspective Coverage
The document must explicitly address all six perspectives:
- FR-1.1: Ad-hoc vs gated builds (developer iteration without push/sign vs CI pipeline with progressive ceremony)
- FR-1.2: Artifact-first vs device-first workflows (bob vs jmp entry points)
- FR-1.3: Konflux integration (Chains, Conforma, Release Service, Quay)
- FR-1.4: Secure Software Factory three-layer architecture (Core, Management, Distribution)
- FR-1.5: Agentic design (AI agents as first-class consumers of both CLIs)
- FR-1.6: Each perspective must be traceable to specific API design decisions

### FR-2: API Surface Audit
- FR-2.1: Every Go struct field on BuildSpec, BuildStatus, ExportSpec, LeaseSpec, SoftwareBuildSpec, SoftwareBuildBuildSpec, SoftwareBuildSourceSpec, ImageBuildSpec, ImageBuildStatus, SoftwareBuildStatus must have a documented use case
- FR-2.2: Any field whose justification duplicates another field or can be inferred from OperatorConfig must be flagged for removal or demotion
- FR-2.3: Every CLI command (bob build, push, deploy, list, show, logs, download, delete, workspace) and every flag must have a stated use case
- FR-2.4: Enum values must be avoided where a string with validation works

### FR-3: Kubernetes Abstraction
- FR-3.1: CLI commands must not require users to understand CRDs, PVCs, PipelineRuns, StorageClasses, or RuntimeClassNames
- FR-3.2: Fields that are pure K8s plumbing must be justified as genuinely needed by end users vs admin-only OperatorConfig concerns
- FR-3.3: CLI output and error messages must not expose K8s terminology unnecessarily
- FR-3.4: bob must work without requiring kubectl or K8s knowledge

### FR-4: bob/jmp CLI Alignment
- FR-4.1: Shared login/logout flow (same OIDC provider, same token cache location)
- FR-4.2: Shared credential store (XDG config paths, token format)
- FR-4.3: Consistent flag patterns (same verbs, same output format flags)
- FR-4.4: Shared workspace context (both CLIs operate on the same Workspace CR)
- FR-4.5: Artifact reference as universal handle (oci://registry/repo@sha256:...)
- FR-4.6: No conflicting verbs or nouns between bob and jmp

## Verification Criteria

- Grep the final document for each perspective name to confirm coverage
- Count rationale paragraphs vs Go struct fields to confirm 1:1 coverage
- Confirm no raw K8s terms (PVC, CRD, PipelineRun, StorageClass, RuntimeClassName) appear in CLI user-facing descriptions without abstraction or admin-context qualification
- Confirm bob/jmp alignment section exists with shared infrastructure details
