# Feature Specification: Project Documentation

**Feature Branch**: `004-project-documentation`
**Created**: 2026-04-30
**Status**: Draft
**Input**: Create comprehensive documentation for the automotive-dev-operator, structured similarly to jumpstarter.dev.

## User Scenarios & Testing

### User Story 1 - Introduction and Core Concepts (Priority: P1)

A new user visits the repository and needs to understand what the operator does, its core concepts, and its architecture before attempting installation.

**Why this priority**: Without an introduction page, users cannot understand the project purpose and decide whether it fits their needs. This is the entry point for all documentation.

**Independent Test**: Can be tested by verifying docs/introduction.md exists and contains sections on purpose, core concepts, and architecture overview.

**Acceptance Scenarios**:

1. **Given** a reader opens docs/introduction.md, **When** they read it, **Then** they understand the operator's purpose (automotive OS image building on OpenShift), the three custom resources (ImageBuild, Image, OperatorConfig), and the main components (Controller Manager, Build API, caib CLI).
2. **Given** a reader wants to understand data flow, **When** they read the architecture section, **Then** they see how a build request flows from CLI through API to Tekton TaskRuns.

---

### User Story 2 - Getting Started Guide (Priority: P1)

A user who has decided to use the operator needs step-by-step installation instructions and a first build walkthrough.

**Why this priority**: Users cannot use the operator without installation guidance. This is the critical path after the introduction.

**Independent Test**: Can be tested by verifying docs/getting-started.md exists with installation, configuration, and first build sections.

**Acceptance Scenarios**:

1. **Given** a user with an OpenShift cluster, **When** they follow the getting started guide, **Then** they find prerequisites, installation via OperatorHub, OLM bundle, and manual deployment instructions.
2. **Given** a user has installed the operator, **When** they follow the first build section, **Then** they find a complete ImageBuild YAML example and commands to apply and monitor it.

---

### User Story 3 - CLI User Guide (Priority: P1)

A user wants to use the caib CLI to create and manage builds interactively.

**Why this priority**: The CLI is the primary user-facing tool. Users need a guide covering build types, authentication, and common workflows.

**Independent Test**: Can be tested by verifying docs/user-guide.md exists with sections on CLI usage, build types, and monitoring.

**Acceptance Scenarios**:

1. **Given** a user with caib installed, **When** they read the user guide, **Then** they find instructions for bootc builds, dev builds, disk image creation, sealed operations, and downloading artifacts.
2. **Given** a user needs to authenticate, **When** they read the authentication section, **Then** they find the token discovery order and registry auth methods.

---

### User Story 4 - Architecture Reference (Priority: P2)

A contributor or advanced user wants to understand internal component interactions, CRD fields, and data flow in detail.

**Why this priority**: Detailed architecture knowledge is needed for contributors and advanced troubleshooting but is not required for basic usage.

**Independent Test**: Can be tested by verifying docs/architecture.md exists with component descriptions, CRD reference tables, and data flow description.

**Acceptance Scenarios**:

1. **Given** a contributor reads the architecture doc, **When** they look at the CRD reference, **Then** they find field descriptions for ImageBuild, Image, and OperatorConfig.
2. **Given** a reader needs to understand integrations, **When** they read the integrations section, **Then** they find details on Tekton, OpenShift Routes, and Jumpstarter.

---

### User Story 5 - Contributing Guide (Priority: P2)

A developer wants to contribute to the project and needs development setup, testing, and coding guidelines.

**Why this priority**: Essential for growing the contributor base but not needed for end users.

**Independent Test**: Can be tested by verifying docs/contributing.md exists with development setup, testing, and guidelines sections.

**Acceptance Scenarios**:

1. **Given** a developer clones the repository, **When** they read the contributing guide, **Then** they find build commands, test commands, lint commands, and code generation instructions.
2. **Given** a developer wants to edit Tekton resources, **When** they read the managed resources section, **Then** they find the unmanaged annotation workflow.

---

### User Story 6 - Reference and Glossary (Priority: P3)

A user needs to look up a specific CLI command, API endpoint, or term.

**Why this priority**: Reference material is useful for lookup but not needed for the initial learning path.

**Independent Test**: Can be tested by verifying docs/reference.md and docs/glossary.md exist with CLI commands, API endpoints, and term definitions.

**Acceptance Scenarios**:

1. **Given** a user needs CLI command details, **When** they read the reference, **Then** they find all caib subcommands with flags and examples.
2. **Given** a user encounters an unfamiliar term, **When** they check the glossary, **Then** they find definitions for AIB, bootc, ImageBuild, Tekton, and other domain terms.

---

### User Story 7 - Documentation Index (Priority: P2)

A user landing in the docs/ directory needs a table of contents that links to all documentation pages including existing docs.

**Why this priority**: Navigation is essential for discoverability of all documentation, including existing docs that should not be duplicated.

**Independent Test**: Can be tested by verifying docs/index.md exists and links to all doc files including existing ones.

**Acceptance Scenarios**:

1. **Given** a user opens docs/index.md, **When** they scan the page, **Then** they see links to introduction, getting started, user guide, architecture, contributing, reference, glossary, and existing docs (observability-setup, ADRs, releasing).

---

### Edge Cases

- What happens when existing docs (observability-setup.md, ADRs, releasing.md) are referenced? They must be linked, not duplicated.
- How does cross-referencing work? Relative Markdown links between docs/ files.
- What happens if the docs/ directory already has files? New files must not overwrite existing ones.

## Requirements

### Functional Requirements

- **FR-001**: A docs/index.md file MUST exist and contain links to all documentation pages.
- **FR-002**: A docs/introduction.md file MUST exist covering project purpose, core concepts (ImageBuild, Image, OperatorConfig), architecture overview, and component list.
- **FR-003**: A docs/getting-started.md file MUST exist covering prerequisites, installation methods (OperatorHub, OLM bundle, manual), OperatorConfig setup, and a first build walkthrough.
- **FR-004**: A docs/user-guide.md file MUST exist covering caib CLI usage (build, build-dev, disk, sealed operations, download, list, show), build types (bootc vs dev), authentication, and manifest file references.
- **FR-005**: A docs/architecture.md file MUST exist covering component details (Controller Manager, Build API, caib CLI, Init Secrets), controller descriptions, CRD field reference for ImageBuild, Image, and OperatorConfig, Tekton integration, and data flow.
- **FR-006**: A docs/contributing.md file MUST exist covering development setup, build commands, testing commands, linting, code generation, managed Tekton resource annotation, and coding guidelines.
- **FR-007**: A docs/reference.md file MUST exist with CLI command reference and Build API endpoints.
- **FR-008**: A docs/glossary.md file MUST exist with definitions for domain-specific terms.
- **FR-009**: Existing docs (observability-setup.md, adr/, releasing.md, openapi.yaml) MUST NOT be overwritten or duplicated; they MUST be referenced from index.md.
- **FR-010**: All new documentation files MUST use relative Markdown links for cross-references between docs/ files.
- **FR-011**: All documentation content MUST be factual, derived from existing source code, README.md, CLAUDE.md, DEVELOPMENT.md, and cmd/caib/README.md.

### Key Entities

- **docs/index.md**: Navigation hub linking all documentation pages.
- **docs/introduction.md**: Project overview and core concepts.
- **docs/getting-started.md**: Installation and first build guide.
- **docs/user-guide.md**: CLI usage and build workflows.
- **docs/architecture.md**: Component details and CRD reference.
- **docs/contributing.md**: Development setup and guidelines.
- **docs/reference.md**: CLI and API reference.
- **docs/glossary.md**: Term definitions.

## Success Criteria

### Measurable Outcomes

- **SC-001**: All 8 new documentation files exist in the docs/ directory.
- **SC-002**: docs/index.md contains at least one link to every other documentation file (new and existing).
- **SC-003**: Each documentation file contains at least 3 distinct sections with headers.
- **SC-004**: No existing files in docs/ are modified or overwritten (observability-setup.md, adr/, releasing.md, openapi.yaml).
- **SC-005**: All cross-references between documentation files use relative Markdown links that resolve correctly within the docs/ directory.

## Verification Commands

- **FR-001**: `test -f docs/index.md && grep -c '\[.*\](.*\.md)' docs/index.md`
- **FR-002**: `test -f docs/introduction.md && grep -l 'ImageBuild' docs/introduction.md && grep -l 'OperatorConfig' docs/introduction.md`
- **FR-003**: `test -f docs/getting-started.md && grep -l 'OperatorHub' docs/getting-started.md && grep -l 'OperatorConfig' docs/getting-started.md`
- **FR-004**: `test -f docs/user-guide.md && grep -l 'caib' docs/user-guide.md && grep -l 'bootc' docs/user-guide.md`
- **FR-005**: `test -f docs/architecture.md && grep -l 'Controller Manager' docs/architecture.md && grep -l 'Tekton' docs/architecture.md`
- **FR-006**: `test -f docs/contributing.md && grep -l 'make test' docs/contributing.md && grep -l 'make lint' docs/contributing.md`
- **FR-007**: `test -f docs/reference.md && grep -l 'caib' docs/reference.md`
- **FR-008**: `test -f docs/glossary.md && grep -l 'AIB' docs/glossary.md`
- **FR-009**: `diff <(git show origin/main:docs/observability-setup.md) docs/observability-setup.md`
- **FR-010**: `grep -r '\[.*\](.*\.md)' docs/*.md | grep -v 'http'`
- **FR-011**: `test -f docs/introduction.md && test -f docs/getting-started.md && test -f docs/user-guide.md`
