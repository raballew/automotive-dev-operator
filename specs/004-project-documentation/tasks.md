# Tasks: Project Documentation

**Branch**: `004-project-documentation` | **Spec**: [spec.md](spec.md) | **Plan**: [plan.md](plan.md)

## Phase 1: Core Documentation (P1 stories)

### T001 - Create docs/introduction.md [P]
**File**: `docs/introduction.md`
**Source**: README.md, CLAUDE.md, api/v1alpha1/ types
**Content**: Project purpose, core concepts (ImageBuild, Image, OperatorConfig), architecture overview diagram, component list, key integrations.
**Covers**: FR-002

### T002 - Create docs/getting-started.md [P]
**File**: `docs/getting-started.md`
**Source**: README.md (Installation, Usage sections)
**Content**: Prerequisites (OpenShift 4.17+, Tekton), installation methods (OperatorHub, OLM bundle, manual), OperatorConfig setup, first build walkthrough with YAML example.
**Covers**: FR-003

### T003 - Create docs/user-guide.md [P]
**File**: `docs/user-guide.md`
**Source**: cmd/caib/README.md
**Content**: CLI installation, build types (bootc vs dev), build workflows (build, build-dev, disk, sealed ops), monitoring, downloading, authentication, manifest file references, environment variables, troubleshooting.
**Covers**: FR-004

## Phase 2: Reference Documentation (P2 stories)

### T004 - Create docs/architecture.md [P]
**File**: `docs/architecture.md`
**Source**: CLAUDE.md, api/v1alpha1/ types, internal/ structure
**Content**: Component descriptions (Controller Manager, Build API, caib CLI, Init Secrets), controller details, CRD field reference tables for ImageBuild, Image, OperatorConfig, Tekton integration, OpenShift integration, Jumpstarter integration, data flow.
**Covers**: FR-005

### T005 - Create docs/contributing.md [P]
**File**: `docs/contributing.md`
**Source**: CLAUDE.md, DEVELOPMENT.md, Makefile targets
**Content**: Development prerequisites, repository setup, build commands, test commands, lint commands, code generation, managed Tekton resource annotation, coding guidelines, PR process.
**Covers**: FR-006

### T006 - Create docs/reference.md [P]
**File**: `docs/reference.md`
**Source**: cmd/caib/README.md, docs/openapi.yaml
**Content**: CLI command reference (all caib subcommands with flags), Build API endpoint summary, environment variables, exit codes.
**Covers**: FR-007

### T007 - Create docs/glossary.md [P]
**File**: `docs/glossary.md`
**Source**: README.md, CLAUDE.md, domain knowledge
**Content**: Definitions for AIB, bootc, ImageBuild, Image, OperatorConfig, Tekton, TaskRun, PipelineRun, OLM, CRD, Jumpstarter, OTLP, and other domain terms.
**Covers**: FR-008

## Phase 3: Index and Cross-References

### T008 - Create docs/index.md
**File**: `docs/index.md`
**Depends on**: T001-T007
**Content**: Table of contents with links to all new docs and existing docs (observability-setup.md, adr/, releasing.md, openapi.yaml). Organized by category: Introduction, Getting Started, User Guide, Architecture, Contributing, Reference, Glossary, Operations.
**Covers**: FR-001, FR-009, FR-010

## Phase 4: Commit

### T009 - Commit all documentation files
**Depends on**: T008
**Action**: Stage all new docs/ files and specs/ files, commit with conventional commit message.
