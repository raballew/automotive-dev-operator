# Tasks: Refine API Surface

## Task 1: Audit BuildSpec and BuildStatus field rationales
- Review each field in BuildSpec and BuildStatus Go structs
- Ensure every field has a rationale paragraph (currently exists for most, verify completeness)
- Flag StorageClass, RuntimeClassName, ServiceAccountName as admin-facing and add K8s abstraction notes
- Status: completed

## Task 2: Audit ExportSpec and LeaseSpec field rationales
- Verify ExportSpec.Destination has complete rationale (currently exists)
- Verify all LeaseSpec fields have rationale (currently exists)
- Confirm no unjustified fields remain
- Status: completed

## Task 3: Audit SoftwareBuild-specific type rationales
- Verify SoftwareBuildBuildSpec fields (Image, Command, ArtifactPath, CachePaths, TimeoutSeconds)
- Verify SoftwareBuildSourceSpec and sub-types
- Verify SoftwareBuildStatus provenance fields
- Status: completed

## Task 4: Audit CLI commands and flags
- Walk every bob CLI command and flag listed in the document
- Ensure each has a stated use case
- Remove any unjustified flags
- Add machine-readable output notes (JSON, exit codes) for agentic consumers
- Status: completed

## Task 5: Add Konflux integration section
- Describe Tekton Chains as Pipeline Observer
- Describe Conforma as policy engine
- Describe Konflux Release Service for artifact promotion
- Describe Quay as artifact storage
- Connect each to specific API design decisions
- Status: completed

## Task 6: Add Secure Software Factory architecture mapping
- Map the three layers (Core, Management, Distribution) to operator components
- Map the seven gates from RHAS to pipeline stages expressible through the API
- Confirm the design supports SLSA Level 3
- Status: completed

## Task 7: Add agentic design section
- Describe AI agents as first-class consumers
- Specify machine-readable interfaces (JSON output, deterministic exit codes)
- Explain that the same commands serve humans, CI pipelines, and agents
- Address how PR-driven workflows work with the build API
- Status: completed

## Task 8: Strengthen ad-hoc vs gated builds coverage
- Ensure existing progressive ceremony content explicitly addresses the ad-hoc vs gated spectrum
- Add a dedicated subsection if the current coverage is implicit
- Status: completed

## Task 9: Add bob/jmp CLI alignment section
- Shared login/logout flow (same OIDC, same token cache, same XDG paths)
- Shared credential store design
- Consistent flag patterns and output format conventions
- Shared workspace context
- Artifact reference as universal handle
- Status: completed

## Task 10: K8s abstraction pass on CLI design
- Review all CLI command descriptions for K8s terminology leakage
- Add subsection distinguishing admin-facing fields from user-facing fields
- Ensure bob works without kubectl or K8s knowledge
- Status: completed

## Task 11: Final consistency verification
- Every Go struct field has a rationale paragraph
- Every CLI command/flag has a stated use case
- All six perspectives are addressed
- No K8s terms leak into CLI user-facing descriptions without abstraction
- Internal references are consistent (field names in examples match Go types)
- Status: completed
