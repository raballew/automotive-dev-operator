# Implementation Plan: Refine API Surface

## Approach

This is a document refinement task. The deliverable is an updated `specs/softwarebuild-redesign.md` with no code changes. The work is organized as incremental edits to the existing document, each committed separately.

## Edit Strategy

1. **Audit pass**: Walk every Go struct field and CLI command/flag. Add missing rationale, flag unjustified items.
2. **Perspective sections**: Add dedicated sections for Konflux integration, Secure Software Factory mapping, and agentic design. Strengthen existing ad-hoc vs gated and artifact-first vs device-first coverage.
3. **K8s abstraction pass**: Review CLI design section. Ensure bob commands abstract K8s. Add a subsection explaining which fields are admin-only vs user-facing.
4. **bob/jmp alignment**: Add a section on shared CLI infrastructure (credential store, login flow, workspace context, flag conventions).
5. **Consistency check**: Verify internal consistency -- every field referenced in examples matches the Go types, every CLI flag maps to a CRD field or controller behavior.

## Risk Mitigation

- Read the full document before each edit to avoid contradictions
- Use exact string replacements to avoid accidental content loss
- Commit after each logical unit of change
