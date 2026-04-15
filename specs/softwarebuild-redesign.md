# Build CRD Redesign

## Problem

The SoftwareBuild CRD on `feat/software-build` adds no domain-specific value over
raw Tekton Pipelines. Five hardcoded stages map 1:1 to five Tekton tasks, source
types map to workspace bindings, and unlike ImageBuild, the controller performs no
transformation. The CRD creates a lossy abstraction that limits expressiveness while
complicating Tekton Chains integration.

Three existing systems in the operator already solve the problems SoftwareBuild
claims as future value -- but SoftwareBuild ignores all three:

1. **Tekton Chains (compliance):** Chains observes PipelineRuns directly. Neither
   ImageBuild nor SoftwareBuild tracks the OCI digest of pushed artifacts, breaking
   the provenance chain (source -> build environment -> artifact). Without
   `ArtifactDigest` in status, consumers cannot correlate a Build CR to its SLSA
   attestation without querying Tekton directly.
2. **Workspace build cache PVCs:** Workspace already has `BuildCachePVCName` and
   ImageBuild uses `BuildCachePVC` to persist osbuild/dnf caches across builds.
   SoftwareBuild creates an ephemeral 1Gi PVC per build with no cache persistence.
3. **Jumpstarter lease management:** ImageBuild integrates with Jumpstarter for
   flashing disk images to hardware via OperatorConfig target mappings. SoftwareBuild
   has no device integration despite firmware deployment being a core use case for its
   target audience (embedded/firmware teams).

Beyond the missing integrations, the two CRDs share no types, no status model, and no
lifecycle pattern. The RHAS vision (see reference documents below) is a _pluggable
builder_ architecture where "the build step is a parameterized container" and
"everything above it (Git fetch, dependency resolution) and below it (SBOM, signing,
provenance, registry, testing) is identical." The current implementation contradicts
this: every concern that should be shared is duplicated or missing.

## Reference documents

- **Implementing a Trusted Software Factory with OPP and RHADS (PDF):** Describes the
  Secure Software Factory architecture -- Core (Tekton pipelines, Tekton Chains as
  Pipeline Observer, CoreOS build environments), Management (Conforma policy,
  SPIFFE/SPIRE workload attestation, CoreOS node attestation), Distribution (Quay
  artifact storage, Konflux artifact promotion). Input is a source code management URL;
  output is an SLSA Level 3 container image. Platform engineering principles: self-
  service, automated, secure and consistent, developer experience, continuous
  improvement.
- **RHAS press release (PDF):** "Pluggable builder architecture that handles every
  software target through the same pipeline. Linux images via bootc, MCU firmware via
  containerized cross-compilers, Android, QNX -- the build step is a parameterized
  container." Seven gates: static code analysis (MISRA, CERT-C), architectural
  verification (Enterprise Contract), SCA (dependency scanning), Build (pluggable
  builder), Virtual and physical V&V (Jumpstarter), compliance evidence (SBOM, SLSA
  attestation), release (gated promotion). Multi-ECU validation via Jumpstarter
  (QEMU ARM64 for SoC, Renode for MCU, dutlink/probe-rs for physical devices).
- **PR FAQ: Developer Platform:** "Build-Test-Iterate Platform for Software on RHEL-
  Based Devices." Any device: vehicle computer, factory controller, drone. Same
  interfaces for humans, CI pipelines, and AI agents.

## Design principles

1. **Minimal API surface.** Fields that can be inferred from other fields or resolved
   from OperatorConfig do not appear on the CRD. Format, compression, artifact type,
   and media types are not user concerns -- they are derived from the target and the
   actual build output.
2. **Open standards over custom conventions.** URIs for references (`oci://` for
   registry destinations, standard Kubernetes names for Secrets and PVCs). OCI Image
   Manifest v1.1 for artifact metadata (custom media types, `artifactType` field,
   manifest annotations). OCI Distribution Spec v1.1 referrers API for Tekton Chains
   attestations. SLSA v1.0 provenance model.
3. **Stability over expressiveness.** Every field must justify its existence by a use
   case that cannot be served by an existing field or by OperatorConfig. Enum values
   are avoided where a string with validation works -- enums cannot be extended without
   a CRD version bump. New use cases (Android, QNX, Bazel, RPM builds, deb builds,
   Weston compositor builds, MCU firmware) must be expressible through existing fields
   without API changes.
4. **Shared envelope, pluggable builder.** Both CRDs embed identical common types for
   infrastructure concerns (workspace, caching, export, device lease, provenance).
   Domain-specific builder configuration is the only difference. This mirrors the RHAS
   "everything above and below the build step is identical" architecture.

## Proposal

Redesign SoftwareBuild to share a common base with ImageBuild and integrate with all
three systems. Introduce breaking changes to ImageBuild to align both CRDs under a
coherent model.

### Common base types

Both CRDs embed shared spec and status types via Go struct embedding
(`json:",inline"`). This eliminates duplication and ensures that infrastructure-level
concerns (workspace caching, artifact export, Jumpstarter leases, provenance) work
identically across build types.

```go
type BuildSpec struct {
    Architecture       string      `json:"architecture,omitempty"`
    StorageClass       string      `json:"storageClass,omitempty"`
    RuntimeClassName   string      `json:"runtimeClassName,omitempty"`
    ServiceAccountName string      `json:"serviceAccountName,omitempty"`
    BuildCachePVC      string      `json:"buildCachePVC,omitempty"`
    Workspace          string      `json:"workspace,omitempty"`
    Target             string      `json:"target,omitempty"`
    Export             *ExportSpec `json:"export,omitempty"`
    Lease              *LeaseSpec  `json:"lease,omitempty"`
}

type BuildStatus struct {
    ObservedGeneration int64              `json:"observedGeneration,omitempty"`
    StartTime          *metav1.Time       `json:"startTime,omitempty"`
    CompletionTime     *metav1.Time       `json:"completionTime,omitempty"`
    Message            string             `json:"message,omitempty"`
    PipelineRunName    string             `json:"pipelineRunName,omitempty"`
    PushTaskRunName    string             `json:"pushTaskRunName,omitempty"`
    LeaseTaskRunName   string             `json:"leaseTaskRunName,omitempty"`
    ArtifactDigest     string             `json:"artifactDigest,omitempty"`
    LeaseID            string             `json:"leaseId,omitempty"`
    Conditions         []metav1.Condition `json:"conditions,omitempty"`
}

type ExportSpec struct {
    Destination string `json:"destination"`
}

type LeaseSpec struct {
    ClientConfigSecretRef string `json:"clientConfigSecretRef,omitempty"`
    ExporterSelector      string `json:"exporterSelector,omitempty"`
    Duration              string `json:"duration,omitempty"`
    Name                  string `json:"name,omitempty"`
    Cmd                   string `json:"cmd,omitempty"`
}
```

#### Field-by-field rationale

**BuildSpec fields:**

- `Architecture`: Target CPU architecture (`amd64`, `arm64`). Determines cross-
  compilation toolchain, QEMU user emulation, and multi-arch OCI manifest index
  creation. Both CRDs need it. Not moved to OperatorConfig because a single cluster
  builds for multiple architectures.

- `StorageClass`: Kubernetes StorageClass for the build PVC. Builds produce large
  artifacts (disk images can exceed 8GiB); the right storage class affects build
  performance significantly. Not defaulted per-target because storage class is a
  cluster infrastructure concern, not a target concern.

  **Audience: cluster administrator.** End users should not need to set this field.
  The CLI does not expose it as a flag. When omitted, the cluster default StorageClass
  is used. OperatorConfig can define a default for all builds via
  `spec.defaultStorageClass` as a future non-breaking addition. The CLI abstracts this
  entirely: users never see "StorageClass" in bob output or error messages.

- `RuntimeClassName`: Pod runtime class. Required for ImageBuild when osbuild needs
  elevated privileges (e.g., `kata` for nested containers in bootc builds). Relevant
  for SoftwareBuild when build tools need specific kernel features or sandboxing.

  **Audience: cluster administrator.** Like StorageClass, this is infrastructure
  plumbing. End users do not set it. The CLI does not expose it as a flag. When omitted,
  the cluster default runtime is used. The field exists on the CRD for administrators
  who create Build CRs via YAML or GitOps templates, not for interactive CLI users.

- `ServiceAccountName`: Kubernetes ServiceAccount for the PipelineRun. Defaults to
  `ado-build`. Tekton's credential initialization scans SA-attached secrets with
  `tekton.dev/git-*` and `tekton.dev/docker-*` annotations and injects them into task
  steps as `~/.gitconfig` and `~/.docker/config.json` respectively. This is the
  standard Tekton credential mechanism (active and not deprecated in Tekton v1.11,
  independent of the deprecated PipelineResources feature). Users override this field
  to point to a different SA with different credentials attached.

  **Audience: cluster administrator or CI template author.** The CLI does not expose
  this as a flag. The default `ado-build` SA is configured during operator installation.
  Interactive users authenticate via `bob login` (OIDC), and the Build API server
  creates CRs with the appropriate SA. Only GitOps or CI pipelines creating CRs directly
  need to set this field.

  **Caveat:** If the cluster sets `disable-creds-init: true` in Tekton's feature-flags
  ConfigMap, SA credential injection is silently disabled. In that case, users must
  provide credentials through Tekton workspace-mounted secrets. If this proves common
  enough to warrant CRD support, explicit optional secret ref fields can be added later
  as a non-breaking change.

- `BuildCachePVC`: Name of a PVC to mount for build cache persistence across builds.
  ImageBuild uses it for osbuild checkpoint reuse and dnf cache. SoftwareBuild uses it
  for ccache, west modules, sstate-cache, pip cache, or any toolchain-specific cache
  directory. Cache lifecycle (creation, garbage collection, sharing across builds) is
  managed by the Workspace controller via `BuildCachePVCName` in WorkspaceStatus, not
  by individual builds.

  **K8s abstraction:** The CLI exposes this as `--cache <name>`, but in practice
  users set `--workspace <name>` and the cache PVC is resolved automatically. The CLI
  flag exists for users operating without workspaces (e.g., one-off builds in CI). The
  PVC name is an opaque string from the user's perspective; they do not need to
  understand Kubernetes PersistentVolumeClaims.

- `Workspace`: Name of the Workspace CR this build belongs to. When set, the
  controller resolves `BuildCachePVC` from `Workspace.Status.BuildCachePVCName` if
  `BuildCachePVC` is not explicitly set. On completion, the controller writes the
  acquired lease ID back to the workspace so subsequent builds can reuse it.

  **K8s abstraction:** The CLI exposes this as `--workspace <name>`. Users think of
  workspaces as named development environments (like IDE workspaces), not as Kubernetes
  Custom Resources. The CLI creates, lists, and manages workspaces through commands
  like `bob workspace create` without exposing the underlying CR.

- `Target`, `Export`, `Lease`: These three fields form the artifact lifecycle. See the
  "Artifact as central concept" section below for the unified rationale. In brief:
  `Target` determines the artifact's physical form (format, compression via
  OperatorConfig lookup). `Export` publishes the artifact to a registry and produces a
  digest. `Lease` validates the artifact on hardware, using the published reference.
  The dependency chain is: target shapes build -> build produces artifact -> export
  publishes it -> lease consumes the published reference (`${IMAGE}`).

**ExportSpec:**

`Destination` is a URI string using scheme-based dispatch:
- `oci://registry.example.com/org/repo:tag` -- push to an OCI registry as an OCI
  artifact (OCI Image Manifest v1.1 with custom `artifactType` and media types)
- `file://path/on/shared/pvc` -- keep the artifact on the workspace PVC (no push)

Format, compression, and artifact type are not fields on ExportSpec. They are encoded
in the OCI artifact itself:

- **Per-layer media types** describe the format and compression of each layer (e.g.,
  `application/vnd.automotive.disk.raw+lz4`,
  `application/vnd.automotive.disk.qcow2+gzip`). The push script already derives these
  from the file extension of the actual build output.
- **Manifest-level `artifactType`** describes the semantic type of the artifact (e.g.,
  `application/vnd.automotive.disk.raw` for a raw disk image). Derived from the first
  layer's base type.
- **Manifest annotations** carry build metadata: distro, target, architecture, builder
  image, AIB version, AIB command. These travel with the artifact and are queryable via
  `oras manifest fetch` or the OCI Distribution API.

This design follows OCI Image Manifest v1.1 conventions and avoids duplicating metadata
between the CRD and the artifact. The push script already implements this media type
inference (see `get_media_type()` and `get_artifact_type()` in
`internal/common/tasks/scripts/push_artifact.sh`).

**Why not separate OCI and file export fields?** A URI scheme makes the destination
extensible without API changes. Future storage types (S3, HTTP, or any other scheme)
add a new scheme handler in the controller, not a new CRD field. The `oci://` prefix
is not an IANA-registered scheme but is widely understood as convention. Tools use
varying URI conventions (`docker://` in skopeo/containers-image, bare refs in oras and
crane), but for a CRD field the scheme prefix adds clarity and parseability. The
controller strips the scheme and passes the bare reference to oras.

**LeaseSpec:**

Named `Lease` rather than `Flash` because the operator's role is to acquire a
Jumpstarter lease, run a command on the leased device (virtual or physical, proxied
through an exporter), and release or persist the lease. The same mechanism covers:
- Flashing disk images to SoC boards (`j storage flash ${IMAGE}`)
- Deploying firmware to MCUs (`j firmware flash ${IMAGE}`)
- Installing RPMs or containers on running targets
- Running validation test suites on leased hardware
- Multi-ECU interaction scenarios via multiple leases

`ClientConfigSecretRef` is the name of a Kubernetes Secret containing the Jumpstarter
client configuration (gRPC endpoint and authentication credentials). The controller
mounts this secret into the lease TaskRun. This field exists on the CRD rather than
OperatorConfig because different workspaces or teams may use different Jumpstarter
instances (e.g., a team-local lab vs a shared CI lab). When omitted, the controller
falls back to `OperatorConfig.Jumpstarter.DefaultClientConfigSecretRef`.

`Cmd` is a template string. The controller replaces `${IMAGE}` with the OCI reference
at the export destination (including the `@sha256:...` digest for reproducibility).

`ExporterSelector` and `Cmd` can be set directly on LeaseSpec or resolved from
`OperatorConfig.Spec.Targets[target]`. Direct values on the CRD override the target
mapping. This allows per-build override without changing the cluster-wide target
configuration. Note that a `Cmd` override on the Build CR grants the CR author the
ability to execute arbitrary commands on the Jumpstarter exporter infrastructure.
Cluster administrators should restrict Build CR creation via RBAC if `Cmd` override
must be limited to trusted users.

`Duration` is the lease duration in `HH:MM:SS` format. Defaults to
`OperatorConfig.Jumpstarter.DefaultLeaseDuration` (default: `03:00:00`).

`Name` is an existing Jumpstarter lease name to reuse instead of acquiring a new one.
Mutually exclusive with `Duration` -- if `Name` is set, the controller skips lease
acquisition and runs the command on the named lease directly.

**BuildStatus fields:**

- `ObservedGeneration`: Standard Kubernetes controller pattern for detecting stale
  status.

- `StartTime`, `CompletionTime`: When the build started and finished. Used for
  duration calculation and SLA tracking.

- `Message`: Human-readable detail about the current state.

- `PipelineRunName`, `PushTaskRunName`, `LeaseTaskRunName`: Names of the Tekton
  resources created by the controller. These are intentionally visible (not hidden)
  so that Tekton Chains can observe them and so that users and tooling can inspect
  Tekton resources directly. This is the compliance surface: Chains generates SLSA
  attestations by observing these PipelineRuns and TaskRuns.

- `ArtifactDigest`: The OCI manifest digest (`sha256:...`) of the pushed artifact,
  captured from `oras push` output and written to a Tekton result. This is the
  correlation key between the Build CR, the OCI artifact in the registry, and the
  Tekton Chains SLSA attestation. Without this field, consumers must query Tekton
  to find the digest, which breaks when Tekton resources are garbage-collected.

  **Standard:** The digest format follows OCI Content Descriptors (algorithm:hex).
  Tekton Chains attaches attestations via the OCI Distribution Spec v1.1 referrers
  API (manifest `subject` field pointing to this digest) when the registry supports
  it, with a tag-based fallback (`sha256-<hex>.att`) for older registries.

- `LeaseID`: The Jumpstarter lease ID acquired during the lease phase. Written back
  to `Workspace.Spec.LeaseID` when `Workspace` is set, enabling lease reuse across
  builds.

- `Conditions`: Standard `metav1.Condition` array for machine-readable status.
  Condition types include `Ready`, `BuildSucceeded`, `PushSucceeded`,
  `LeaseSucceeded`.

**Authentication model:**

No secret reference fields on either CRD. Git credentials, registry pull secrets, and
push credentials are all attached to the ServiceAccount used by the PipelineRun.
Tekton's credential initialization injects SA-annotated secrets (`tekton.dev/git-*` for
git, `tekton.dev/docker-*` for registries) into task steps automatically.

Research confirms this mechanism is active and not deprecated in Tekton Pipelines v1.11
(latest stable as of 2025). It was introduced alongside PipelineResources but is
implemented independently in the credential initialization code and continues to
function after PipelineResources were removed.

The operator uses a dedicated `ado-build` ServiceAccount by default. Users override via
`serviceAccountName` to use their own SA with different credentials. This keeps the CRD
clean (no secret management concerns on the build resource) while remaining compatible
with standard Kubernetes RBAC and Tekton conventions.

**Phase is not in the common base** because ImageBuild has `Uploading` (for its file
upload server) and SoftwareBuild does not. Each CRD defines its own phase enum. This is
the correct trade-off: phases are a domain concern, not an infrastructure concern.

### OperatorConfig: target mappings

`JumpstarterTargetMapping` is renamed to `TargetMapping` and moved from
`OperatorConfig.Spec.Jumpstarter.TargetMappings` to `OperatorConfig.Spec.Targets`.
The mapping is no longer Jumpstarter-specific -- it carries all per-target
configuration including build output format and compression.

```go
type TargetMapping struct {
    Format           string `json:"format,omitempty"`
    Compression      string `json:"compression,omitempty"`
    ExporterSelector string `json:"exporterSelector,omitempty"`
    Cmd              string `json:"cmd,omitempty"`
}
```

```yaml
# OperatorConfig
spec:
  targets:
    j784s4evm:
      format: raw
      compression: lz4
      exporterSelector: board-type=j784s4evm
      cmd: j storage flash ${IMAGE}
    qemu:
      format: qcow2
      compression: gzip
    nucleo-h743zi:
      exporterSelector: device-type=nucleo-h743zi
      cmd: j firmware flash ${IMAGE}
    rpi4:
      format: raw
      compression: xz
      exporterSelector: board-type=rpi4
      cmd: j storage flash ${IMAGE}
```

**Why target determines format and compression:**

Users should not specify format and compression on the CRD. A target (e.g.,
`j784s4evm`) implies a specific partition layout, image format, and compression
algorithm. These are hardware constraints, not user preferences. Moving them to
OperatorConfig means:
- Cluster administrators configure targets once; developers reference them by name.
- Adding a new hardware target does not require a CRD version bump.
- The same Build CR YAML works across clusters with different target configurations.
- Format/compression are never inconsistent with the target's requirements.

Targets without lease fields (like `qemu`) provide build defaults only. Targets with
`exporterSelector` and `cmd` also enable device operations. The controller resolves
format and compression from the target mapping and passes them to AIB as CLI
arguments. For SoftwareBuild, the controller uses format and compression to determine
the OCI media type for the push script.

**Backward compatibility for ImageBuild:** The controller checks `AIBSpec.Target`
first, then falls back to `BuildSpec.Target`. During migration, existing ImageBuild
CRs that set `aib.target` continue to work. New CRs should use the top-level `target`
field.

### ImageBuild changes

ImageBuild embeds `BuildSpec` and `BuildStatus`, keeping its domain-specific parts:

```go
type ImageBuildSpec struct {
    BuildSpec `json:",inline"`
    AIB       *AIBSpec `json:"aib,omitempty"`
}

type ImageBuildStatus struct {
    BuildStatus      `json:",inline"`
    Phase            string `json:"phase,omitempty"`
    PVCName          string `json:"pvcName,omitempty"`
    AIBImageUsed     string `json:"aibImageUsed,omitempty"`
    BuilderImageUsed string `json:"builderImageUsed,omitempty"`
}
```

**ImageBuildStatus field rationale:**

- `Phase`: Build lifecycle phase (`Pending`, `Building`, `Uploading`, `Pushing`,
  `Leasing`, `Succeeded`, `Failed`). ImageBuild includes `Uploading` because it runs
  a file server for artifact download. SoftwareBuild does not have this phase.
  Phase is a domain concern, not shared infrastructure (see "Phase is not in the
  common base" below).

- `PVCName`: Name of the PVC holding the build output. Used by the file server to
  serve artifact downloads (the `bob download` command). The controller creates this
  PVC and records its name so the artifact serving route can mount it.

- `AIBImageUsed`: Pinned digest of the AIB builder image used for the build.
  Provenance anchor: records the exact tool version that produced the artifact. The
  equivalent field for SoftwareBuild is `RuntimeImageUsed`.

- `BuilderImageUsed`: Pinned digest of the bootc builder image (when `aib.mode` is
  `bootc`). AIB uses a separate builder container for bootc builds. This field
  records which builder was used for reproducibility. Not applicable to
  SoftwareBuild.

`AIBSpec` retains its current fields (`distro`, `target`, `mode`, `manifest`,
`manifestFileName`, `image`, `builderImage`, `rebuildBuilder`, `inputFilesServer`,
`containerRef`, `customDefs`, `aibExtraArgs`) unchanged. AIB is a complex domain tool
with many configuration surfaces; these fields are genuinely needed and have no
counterpart in SoftwareBuild.

`GetTarget()` is updated to check `BuildSpec.Target` first, then fall back to
`AIB.Target` for backward compatibility.

`format` and `compression` are removed from `ExportSpec` (current `ImageBuildSpec`).
They are resolved from `OperatorConfig.Spec.Targets[target]` by the controller and
passed to AIB as CLI arguments. The push script derives OCI media types and artifact
types from the actual build output (file extension and content), and encodes build
metadata (distro, target, arch, builder image, AIB version) as OCI manifest
annotations. The CRD no longer carries any output format information.

The push script is updated to capture the OCI digest from `oras push` output and write
it to a Tekton result. The controller extracts it and populates
`BuildStatus.ArtifactDigest`.

**Breaking changes from current ImageBuild:**
- `spec.secretRef` removed (use SA secrets via `serviceAccountName`)
- `spec.pushSecretRef` removed (use SA secrets via `serviceAccountName`)
- `spec.flash` becomes `spec.lease`
- `spec.flash.flashCmd` becomes `spec.lease.cmd`
- `spec.flash.leaseDuration` becomes `spec.lease.duration`
- `spec.flash.leaseName` becomes `spec.lease.name`
- `spec.export.format` removed (resolved from OperatorConfig target)
- `spec.export.compression` removed (resolved from OperatorConfig target)
- `spec.export.useServiceAccountAuth` removed (SA auth is the default)
- `spec.export.disk.oci` and `spec.export.container` replaced by
  `spec.export.destination` URI
- `status.flashTaskRunName` becomes `status.leaseTaskRunName`
- OperatorConfig: `spec.jumpstarter.targetMappings` moves to `spec.targets`

### SoftwareBuild changes

SoftwareBuild embeds the same base and adds source and build configuration:

```go
type SoftwareBuildSpec struct {
    BuildSpec `json:",inline"`
    Source    SoftwareBuildSourceSpec `json:"source"`
    Build     SoftwareBuildBuildSpec  `json:"build"`
}

type SoftwareBuildBuildSpec struct {
    Image          string   `json:"image"`
    Command        string   `json:"command"`
    ArtifactPath   string   `json:"artifactPath,omitempty"`
    CachePaths     []string `json:"cachePaths,omitempty"`
    TimeoutSeconds int64    `json:"timeoutSeconds,omitempty"`
}

type SoftwareBuildSourceSpec struct {
    Type SoftwareBuildSourceType  `json:"type"`
    Git  *SoftwareBuildGitSource  `json:"git,omitempty"`
    PVC  *SoftwareBuildPVCSource  `json:"pvc,omitempty"`
}

type SoftwareBuildGitSource struct {
    URL      string `json:"url"`
    Revision string `json:"revision,omitempty"`
}

type SoftwareBuildPVCSource struct {
    ClaimName string `json:"claimName"`
    Path      string `json:"path,omitempty"`
}

type SoftwareBuildStatus struct {
    BuildStatus      `json:",inline"`
    Phase            SoftwareBuildPhase `json:"phase,omitempty"`
    RuntimeImageUsed string             `json:"runtimeImageUsed,omitempty"`
    SourceCommit     string             `json:"sourceCommit,omitempty"`
}
```

**SoftwareBuildBuildSpec rationale:**

- `Image`: The toolchain container image (e.g., `zephyr-sdk:0.16.5`, `gcc-arm:13.2`,
  `rust:1.75`, a Bazel build image, or any OEM-provided builder). This replaces the
  five hardcoded stage images from the current implementation. The build step is
  a single parameterized container, matching the RHAS pluggable builder architecture.

- `Command`: The build invocation (e.g., `west build -b nucleo_h743zi app/`,
  `bazel build //firmware:target`, `make -j$(nproc) all`, `rpmbuild -ba kernel.spec`,
  `dpkg-buildpackage -us -uc`). Executed via `bash -c` inside the toolchain image.
  Replaces the five sequential stage commands.

- `ArtifactPath`: Path inside the build container where the build output is located
  (e.g., `build/zephyr/zephyr.bin`, `bazel-bin/firmware/target.elf`,
  `~/rpmbuild/RPMS/`). The controller copies the artifact from this path to the shared
  workspace for the push step. ImageBuild does not need this because AIB's output
  location is controlled by the AIB tool itself.

- `CachePaths`: Directories mounted as PVC subPaths from `BuildCachePVC`. This is the
  same mechanism ImageBuild uses for osbuild cache persistence, applied to arbitrary
  build caches. Examples:
  - `/workspace/.ccache` -- C/C++ compilation cache
  - `/workspace/.west/modules` -- Zephyr west module cache
  - `/workspace/sstate-cache` -- Yocto/OpenEmbedded shared state cache
  - `/workspace/.cache/pip` -- Python package cache
  - `/workspace/.cache/bazel` -- Bazel action cache
  - `/workspace/.cargo/registry` -- Rust crate cache
  Cache lifecycle is managed by the Workspace controller, not by individual builds.

- `TimeoutSeconds`: Build step timeout. Defaults to
  `OperatorConfig.SoftwareBuilds.BuildTimeoutMinutes` converted to seconds.

**SoftwareBuildSourceSpec:** Kept from the current implementation because it works.
The discriminated union (`type` + optional `git`/`pvc`) is clean and extensible. Future
source types (e.g., OCI artifact containing source, S3 archive) can add a new branch
without breaking existing CRs.

- `Type`: Discriminator field (`git` or `pvc`). Determines which source sub-struct is
  used. A string with validation rather than an enum, for extensibility.
- `Git.URL`: Repository URL. The fetch-source Tekton task clones this.
- `Git.Revision`: Branch, tag, or commit SHA. Defaults to `HEAD` when omitted.
- `PVC.ClaimName`: Name of an existing PVC containing source code (e.g., a workspace
  PVC populated by `bob workspace sync`).
- `PVC.Path`: Subdirectory within the PVC. Defaults to root when omitted.

`CredentialsSecretRef` is removed from `SoftwareBuildGitSource`. Git credentials are
attached to the ServiceAccount as `tekton.dev/git-*` annotated secrets.

**SoftwareBuildStatus provenance fields:**

- `RuntimeImageUsed`: Pinned digest of the toolchain container image used for the
  build (e.g., `quay.io/org/zephyr-sdk@sha256:abc123...`). The controller resolves the
  tag to a digest at build time and records it. This is a provenance anchor: given the
  source commit and the toolchain digest, the build is reproducible.

- `SourceCommit`: Resolved git SHA from the source fetch step. Written to a Tekton
  result by the fetch-source task. Provides the other provenance anchor for the
  source -> build environment -> artifact chain.

### Why two CRDs instead of one

The RHAS vision of "no difference" applies to the pipeline envelope (everything above
and below the build step), not to the build step itself. The build step configuration
is genuinely different between build types:

- ImageBuild needs `distro`, `mode`, `manifest`, `builderImage`, `containerRef`,
  `inputFilesServer`, `customDefs`, `aibExtraArgs` -- these are AIB-specific knobs
  with no counterpart in generic software builds.
- SoftwareBuild needs `source` (git/pvc discriminated union), `command`,
  `artifactPath`, `cachePaths` -- these are generic build knobs that AIB handles
  internally.

A single Build CRD with a discriminated union (`builder: {type: aib, aib: {...}}` vs
`builder: {type: software, software: {...}}`) would achieve "one CRD" at the cost of:
- Kubebuilder validation becomes harder (CEL rules for each branch)
- The YAML is deeper nested
- `kubectl get builds` shows a mixed list of unrelated build types
- RBAC cannot distinguish between image and software build permissions

The shared base approach gives the same pipeline envelope while keeping domain
configuration clean and independently evolvable. The controller code shares the
common lifecycle (create PipelineRun, monitor, push, lease) through a shared
reconciliation library, with domain-specific PipelineRun construction in each
controller.

### How the three systems integrate

**I. Compliance (Tekton Chains):**

Tekton Chains observes PipelineRuns and TaskRuns. Both CRDs expose
`PipelineRunName`, `PushTaskRunName`, and `LeaseTaskRunName` in status -- Tekton
resources are visible, not hidden. The push script writes the OCI digest to a Tekton
result (`artifact-digest`), which Chains includes in its SLSA provenance attestation.
Chains attaches the attestation to the OCI artifact via the OCI Distribution Spec v1.1
referrers API (`subject` field on the attestation manifest pointing to the artifact
digest).

`ArtifactDigest` on status lets consumers correlate the CRD to the attestation
without querying Tekton directly. This is important because Tekton resources may be
garbage-collected before the Build CR is deleted.

SoftwareBuild adds `RuntimeImageUsed` (pinned toolchain digest) and `SourceCommit`
(resolved git SHA) as provenance anchors. Together with `ArtifactDigest`, these three
fields establish the complete provenance chain: source commit + build environment
-> artifact digest. OCI artifact media types and annotations carry format,
compression, and build metadata with the artifact itself rather than duplicating it
in the CRD.

**II. Workspace build caches:**

Both CRDs use `BuildCachePVC` and `Workspace` identically. The Workspace controller's
`resolveWorkspaceForBuild` creates the cache PVC lazily on first build. ImageBuild
mounts it for osbuild/dnf caches. SoftwareBuild mounts it with `CachePaths` for
ccache, west modules, or any toolchain-specific cache. Cache lifecycle (creation, GC,
sharing across builds) is managed by the Workspace controller, not by individual
builds.

**III. Jumpstarter lease management:**

Both CRDs use `Target` to look up `OperatorConfig.Spec.Targets` for exporter selector
and command. `LeaseSpec.Cmd` is a template (`${IMAGE}` is replaced with the artifact
OCI reference at the destination, including the digest for reproducibility).

Use cases by target type:
- **SoC boards** (j784s4evm, rpi4): `j storage flash ${IMAGE}` -- flash a disk image
- **MCU devices** (nucleo-h743zi, stm32f4): `j firmware flash ${IMAGE}` -- deploy
  firmware binary
- **Virtual targets** (qemu): no lease needed for build-only targets, but lease can
  be used for V&V with `j run test-suite ${IMAGE}`
- **Multi-ECU**: multiple Build CRs targeting different devices in the same workspace,
  with lease IDs written back for coordinated testing

The Workspace lease writeback (storing acquired lease ID for reuse across builds) works
identically for both CRDs. ImageBuild also resolves `format` and `compression` from
the same target mapping, so a single target entry configures both the build output and
the device operation.

### The artifact as central concept

`Target`, `Export`, and `Lease` appear as three independent optional fields on
`BuildSpec`. They are not. They are three phases of the same artifact lifecycle:

```
source + toolchain
       |
       v
  [ 1. DEFINE ]  target: what physical form the artifact takes
       |           (format, compression, hardware constraints)
       v
  [ 2. BUILD ]   build: transform source into artifact on PVC
       |
       v
  [ 3. PUBLISH ] export: push artifact to registry, get digest
       |           (destination URI, signing)
       v
  [ 4. VALIDATE ] lease: deploy artifact to device, run commands
                   (acquire hardware, flash, test, release)
```

The dependency chain is concrete, not conceptual. `lease.cmd` templates `${IMAGE}`
with the export destination + artifact digest. Without `export`, there is no `${IMAGE}`
to substitute. Without `target`, the controller does not know what format/compression
to produce. Without the build, there is no artifact to export. Each phase consumes the
output of the previous one.

**Why this matters for the CRD design:**

The current field layout groups target/export/lease as peers of infrastructure fields
like `storageClass` and `runtimeClassName`. But infrastructure fields configure _how
the build runs_ (what storage, what pod runtime, what SA). Artifact lifecycle fields
configure _what happens to the build output_ (what shape, where it goes, how it is
validated). These are different concerns.

The fields remain flat on `BuildSpec` rather than nested under an `artifact` struct
because:
1. Nesting adds YAML depth for marginal clarity. `spec.export.destination` is already
   clear; `spec.artifact.export.destination` adds a level without new information.
2. Each lifecycle phase is independently optional. Flat optional fields compose
   naturally: omit what you do not need. A nested struct would either be fully optional
   (identical behavior) or require partial-presence validation.
3. The dependency chain is enforced by the controller, not by the type system.
   `lease` without `export` is a validation error, regardless of nesting.

The conceptual unity is expressed in the controller's PipelineRun construction logic,
which builds the pipeline incrementally based on which lifecycle phases are present:
two tasks for build-only (fetch + build), three for publish (+ push), four for validate
(+ lease). The CRD's flatness makes each increment a single field addition.

**Why "artifact" is the central type, not "build":**

A Build CR's purpose is to produce an artifact. The build step is the mechanism; the
artifact is the product. Status fields reflect this: `artifactDigest` (the artifact's
identity), `sourceCommit` (what went into it), `runtimeImageUsed` (what built it).
These are artifact provenance fields, not build process fields. Tekton Chains generates
SLSA attestations about the _artifact_, not about the _build_. Enterprise Contract
evaluates policies on the _artifact_, not on the _build_. The registry stores the
_artifact_. The device runs the _artifact_.

The Build CR is a factory for artifacts. The artifact is the thing that persists,
travels through gates, gets signed, gets deployed, gets attested. The build is an
event; the artifact is the durable output.

### CLI design: bob

The CLI is renamed from `caib` (Cloud Automotive Image Builder) to `bob` (Build
Operate Build -- or just "bob the builder"). The rename reflects the expanded scope:
bob builds software artifacts, not just images. The central noun is the **artifact**,
not the image.

**Design principles for the CLI:**

1. **Artifact-centric commands.** Each command operates on the artifact lifecycle:
   build it, push it, deploy it, inspect it. The artifact is the thread connecting
   all operations.
2. **Progressive ceremony.** The simplest command produces an artifact. Each flag adds
   a lifecycle phase. `bob build` -> `bob build --push` -> `bob build --push --deploy`.
3. **No build-type prefix.** The user does not type `bob image build` or `bob software
   build`. The build type is determined by the input: an AIB manifest implies
   ImageBuild, a source directory or build spec implies SoftwareBuild. The CLI resolves
   this, not the user.
4. **Complementary to jmp.** bob is artifact-first ("I have code, I want firmware on
   my board"). jmp (Jumpstarter) is device-first ("I have a board, what can I run on
   it?"). They meet at the artifact reference.

**Command structure with per-flag justification:**

```
bob login [server-url]             # authenticate and save server endpoint
bob logout                         # clear cached credentials and server

bob build <source>                 # produce artifact from source
    --revision <rev>               # git revision (branch, tag, commit)
    --image <builder>              # builder container image
    --command <cmd>                # build command
    --arch <arch>                  # target architecture
    --target <target>              # hardware target (OperatorConfig lookup)
    --push <destination>           # also publish to registry
    --sign [keyless|<secret>]      # also sign the artifact
    --deploy [<target>]            # also deploy to device
    --workspace <name>             # workspace context
    --cache <name>                 # build cache (named volume for reuse across builds)
    -f, --follow                   # follow build logs (default: true)
    -w, --wait                     # wait for completion
    -o table|json|yaml             # output format (for agents/CI)

bob push <build-name> <dest>       # publish existing artifact to registry
    --sign [keyless|<secret>]      # sign during push

bob deploy <build-name>            # deploy published artifact to device
    --target <target>              # device type (from OperatorConfig)
    --duration <HH:MM:SS>          # lease duration
    --cmd <template>               # override device command
    --lease <name>                 # reuse existing lease

bob list                           # list builds/artifacts
    --phase <phase>                # filter by phase
    --target <target>              # filter by target
    -o table|json|yaml             # output format

bob show <build-name>              # inspect artifact provenance
    -o table|json|yaml             # output format

bob logs <build-name>              # follow build logs

bob download <build-name> -o <path>  # download artifact locally

bob delete <build-name>            # clean up build and resources

bob workspace ...                  # developer workspace management
    create, list, show, delete,
    start, stop, sync, exec, shell
```

**Flag-by-flag justification:**

| Command | Flag | Use Case | Maps to |
|---------|------|----------|---------|
| `bob login` | `[server-url]` | Authenticate to the Build API server. If omitted, derived from Jumpstarter config. | Saves to `~/.config/bob/cli.json`, performs OIDC flow, caches token. |
| `bob logout` | (none) | Clear cached OIDC tokens and saved server URL. | Deletes `~/.config/bob/cli.json` and token cache. |
| `bob build` | `<source>` | Source code location (directory, git URL, or AIB manifest path). Determines build type via auto-detection. | `source.git.url` or `source.pvc` or `aib.manifest` |
| `bob build` | `--revision` | Git revision (branch, tag, or commit SHA) to build. When omitted, the repository's default branch (HEAD) is used. Only applicable when source is a git URL. | `source.git.revision` |
| `bob build` | `--image` | Toolchain container for the build step. Required for SoftwareBuild, ignored for ImageBuild (AIB provides its own). | `build.image` |
| `bob build` | `--command` | Build command to run inside the toolchain container. Required for SoftwareBuild. | `build.command` |
| `bob build` | `--arch` | Target CPU architecture. Determines cross-compilation and multi-arch manifest. | `architecture` |
| `bob build` | `--target` | Hardware target name. Resolves format, compression, and device config from OperatorConfig. | `target` |
| `bob build` | `--push` | Publish artifact to an OCI registry after build. Adds the publish lifecycle phase. | `export.destination` (with `oci://` prefix) |
| `bob build` | `--sign` | Sign the artifact after push. `keyless` uses Sigstore/Fulcio; a secret name uses a local key. | Controller creates a signing TaskRun after push. |
| `bob build` | `--deploy` | Deploy artifact to hardware after push. Adds the validate lifecycle phase. | `lease` (resolved from OperatorConfig target). |
| `bob build` | `--workspace` | Associate the build with a named workspace for cache and lease reuse. | `workspace` |
| `bob build` | `--cache` | Named build cache for reuse across builds. Usually inferred from workspace. | `buildCachePVC` |
| `bob build` | `--follow` | Stream build logs to the terminal. Default: true for interactive, false for `-o json`. | CLI streams Tekton TaskRun logs via Build API. |
| `bob build` | `--wait` | Block until the build completes. Implied by `--follow`. Useful with `-o json` for CI. | CLI polls Build CR status. |
| `bob push` | `<build-name>` | Name of a completed build whose artifact should be published. | Reads artifact from build storage, triggers push pipeline step. |
| `bob push` | `<dest>` | Registry destination URI. | `export.destination` |
| `bob push` | `--sign` | Sign during push (same as `bob build --sign`). | Signing TaskRun. |
| `bob deploy` | `<build-name>` | Name of a published build, or a bare OCI artifact reference. | Reads `status.artifactDigest`, acquires lease. |
| `bob deploy` | `--target` | Device type for lease acquisition. | `lease.exporterSelector` via OperatorConfig. |
| `bob deploy` | `--duration` | Lease duration. | `lease.duration` |
| `bob deploy` | `--cmd` | Override the device command template from OperatorConfig. | `lease.cmd` |
| `bob deploy` | `--lease` | Reuse an existing Jumpstarter lease by name. | `lease.name` |
| `bob list` | `--phase` | Filter builds by phase (building, pushing, deploying, succeeded, failed). | Status filter on Build CRs. |
| `bob list` | `--target` | Filter builds by hardware target. | Label selector on Build CRs. |
| `bob list` | `-o` | Output format: `table` (default, human), `json` (machine), `yaml` (debug). | CLI formatting only. |
| `bob show` | `<build-name>` | Display provenance: source commit, toolchain image, artifact digest, attestation link. | Reads Build CR status fields. |
| `bob show` | `-o` | Output format (same as `bob list -o`). | CLI formatting only. |
| `bob logs` | `<build-name>` | Stream or replay build logs. | Reads Tekton TaskRun logs via Build API. |
| `bob download` | `<build-name>` | Download artifact from the build storage to a local path. | CLI downloads via Build API file server. |
| `bob download` | `-o <path>` | Local destination path. | CLI writes to local filesystem. |
| `bob delete` | `<build-name>` | Delete the build and its associated resources. | Deletes Build CR; controller garbage-collects owned resources. |
| `bob workspace` | `create` | Create a new development workspace with build cache and optional dev environment. | Creates Workspace CR. |
| `bob workspace` | `list` | List workspaces. | Lists Workspace CRs. |
| `bob workspace` | `show` | Show workspace details (cache, active leases, recent builds). | Reads Workspace CR status. |
| `bob workspace` | `delete` | Delete workspace and its resources. | Deletes Workspace CR. |
| `bob workspace` | `start` | Start a stopped workspace, provisioning its dev environment pod and restoring PVC mounts. | Sets Workspace CR `.spec.running = true`; controller creates the dev pod. |
| `bob workspace` | `stop` | Stop a running workspace, releasing its dev environment pod while preserving PVCs. Saves compute resources during idle periods. | Sets Workspace CR `.spec.running = false`; controller deletes the dev pod. |
| `bob workspace` | `sync` | Upload local source to workspace storage. | CLI uploads via Build API. |
| `bob workspace` | `exec` | Run a command in the workspace dev environment. | Creates a pod via Build API. |
| `bob workspace` | `shell` | Open an interactive shell in the workspace dev environment. | `exec` with `/bin/bash`. |

**No flag without a use case. No use case without a flag.** Every flag in the table
above maps to either a CRD field (for server-side operations) or a CLI-only behavior
(for local operations like output formatting and log streaming). Flags not in this
table do not exist.

**How `bob build` maps to CRDs:**

The CLI auto-detects the build type from the input:

| Input | Detection | CRD |
|-------|-----------|-----|
| `*.aib.yml`, `*.mpp.yml` | File extension | ImageBuild |
| `--manifest <file>` with AIB YAML | Content inspection | ImageBuild |
| `--image <builder> --command <cmd>` | Explicit builder | SoftwareBuild |
| Directory with Makefile/CMakeLists/west.yml | Convention detection | SoftwareBuild |
| Git URL | Source type | SoftwareBuild |

For AIB manifests, `bob build` constructs the same request as the current
`caib image build`, populating `aib.distro`, `aib.mode`, `aib.manifest`, etc.

For software builds, `bob build` constructs a SoftwareBuild CR from the flags:
- `--image` -> `build.image`
- `--command` -> `build.command`
- Source argument -> `source.git.url` or `source.pvc.claimName`
- `--push` -> `export.destination`
- `--deploy` -> `lease` (with target resolution from OperatorConfig)

**Progressive ceremony in the CLI:**

The spectrum from ad-hoc to production mirrors the CRD's optional field progression,
but expressed as flags:

```bash
# Pure ad-hoc: build from workspace PVC, inspect output manually
bob build --image gcc:13 --command "make all"

# Dev iteration: git source, traceability
bob build https://github.com/my-org/firmware --image zephyr-sdk:0.16.5 \
  --command "west build -b nucleo_h743zi app/"

# Developer CI: push to dev registry
bob build https://github.com/my-org/firmware --image zephyr-sdk:0.16.5 \
  --command "west build -b nucleo_h743zi app/" \
  --push quay.io/dev/firmware:latest

# Team CI: push + sign
bob build https://github.com/my-org/firmware --image zephyr-sdk:0.16.5 \
  --command "west build -b nucleo_h743zi app/" \
  --push quay.io/staging/firmware:ci \
  --sign keyless

# Release: push + sign + deploy to hardware
bob build https://github.com/my-org/firmware --image zephyr-sdk:0.16.5 \
  --command "west build -b nucleo_h743zi app/" \
  --push quay.io/release/firmware:v1.0 \
  --sign cosign-release-key \
  --deploy nucleo-h743zi

# Post-hoc operations on existing builds
bob push my-build quay.io/release/firmware:v1.0 --sign cosign-release-key
bob deploy my-build --target nucleo-h743zi --duration 01:00:00
```

Each line adds one lifecycle phase. The user does not need to understand CRD field
names or Kubernetes resource types. `--push` means "put the artifact in a registry."
`--deploy` means "run it on hardware." The CLI maps these to `export.destination`
and `lease` fields on the CR. `--sign` triggers a signing TaskRun managed by the
controller rather than mapping to a CRD field.

**Post-hoc commands: `bob push` and `bob deploy`**

`bob build --push` combines build and publish in one command. But sometimes the user
wants to build first, inspect the result, and then decide whether to publish. `bob push`
operates on a completed build: it reads the artifact from the build PVC and pushes it
to a registry. This creates or updates the Build CR's export fields and triggers the
push pipeline step.

Similarly, `bob deploy` operates on a published artifact. It reads `status.artifactDigest`
from the Build CR, acquires a Jumpstarter lease, and runs the deployment command. This
is equivalent to `caib image flash` but framed as an artifact operation, not an image
operation.

These post-hoc commands also work with bare artifact references:
```bash
bob deploy oci://quay.io/release/firmware:v1.0@sha256:abc123 --target nucleo-h743zi
```
This bypasses the Build CR entirely and goes straight to Jumpstarter lease + deploy.
It bridges bob and jmp: the artifact reference is the universal handle.

### bob and jmp: complementary CLIs

bob and jmp (Jumpstarter CLI) are two views of the same system, organized around
different central nouns:

| Aspect | bob (artifact-first) | jmp (device-first) |
|--------|---------------------|--------------------|
| Central noun | Artifact | Device/exporter |
| Primary question | "I have code -- where can I run it?" | "I have a board -- what can I run on it?" |
| Entry point | Source code or build spec | Device lease or exporter |
| Build | `bob build ...` | (not in scope) |
| Publish | `bob push ...` | (not in scope) |
| Deploy | `bob deploy <artifact> --target <device>` | `jmp flash <lease> <artifact-ref>` |
| Inspect device | (not in scope) | `jmp shell`, `jmp console` |
| Lease management | Implicit (via `--deploy` flag) | Explicit (`jmp lease create/list/release`) |

**Where they meet:** The artifact reference (`oci://registry/repo@sha256:...`) is the
universal handle. bob produces it (`status.artifactDigest`). jmp consumes it
(`jmp flash <lease> <ref>`). A CI pipeline can use bob to build and push, then jmp
to flash and validate, chained through the artifact reference.

**Why not merge them:** bob knows about builds, workspaces, and artifact lifecycle.
jmp knows about device inventories, exporters, serial consoles, and hardware-specific
protocols (JTAG, probe-rs, dutlink). Merging them would create a monolithic CLI that
does everything poorly. The OCI artifact reference is a clean interface between them:
bob's output is jmp's input.

**Workspace as the shared context:** Both CLIs operate within the context of a
Workspace CR. bob uses the workspace for build caches and source code. jmp uses the
workspace for lease persistence (the workspace stores acquired lease IDs so subsequent
builds can reuse them). `bob workspace sync` uploads source code; `bob workspace exec`
runs commands in the dev environment; `bob deploy` uses the workspace's Jumpstarter
configuration. The workspace is the developer's environment; bob and jmp are tools
within it.

### bob and jmp: shared CLI infrastructure

bob and jmp are separate binaries with separate responsibilities, but they share
infrastructure so that using both feels like one toolkit rather than two unrelated
tools.

**Shared credential store:**

Both CLIs store configuration and credentials under XDG base directories:

| Concern | bob | jmp | Shared? |
|---------|-----|-----|---------|
| Config directory | `~/.config/bob/` | `~/.config/jumpstarter/` | No (different apps) |
| Server URL | `~/.config/bob/cli.json` | `~/.config/jumpstarter/config.yaml` | Derived (bob reads jmp config for server discovery) |
| OIDC token cache | `~/.config/bob/oidc-token.json` | `~/.config/jumpstarter/clients/<alias>.yaml` (gRPC token) | Same OIDC provider, different token lifetimes |
| Registry credentials | Managed server-side via SA secrets | Not applicable | N/A |

The key insight is that bob and jmp authenticate against the **same OIDC provider**
(the cluster's identity provider, typically Keycloak or Dex). bob's `login` command
discovers the OIDC configuration from the Build API server's `/v1/auth/config`
endpoint. jmp's client config stores the gRPC endpoint and authentication token for
the Jumpstarter service. Both services are backed by the same identity provider,
so a user who has authenticated with one is recognized by the other.

**Shared login/logout flow:** "Shared" here means shared identity provider,
not single sign-on. bob and jmp authenticate against the same OIDC provider but
maintain separate token caches because they access different services (REST API vs
gRPC). A user who needs both tools authenticates twice but uses the same credentials.
True SSO (automatic token exchange between services) is a future enhancement that
would require a token broker component.

```
bob login [server-url]     # Discovers OIDC config, performs browser-based auth,
                           # caches token at ~/.config/bob/oidc-token.json
                           # If no server-url, derives from jmp config

bob logout                 # Clears cached OIDC token and saved server URL

jmp login <alias>          # Authenticates to Jumpstarter gRPC service,
                           # saves client config at ~/.config/jumpstarter/clients/<alias>.yaml
```

bob's `login` command already derives the Build API server URL from the Jumpstarter
client config (see `DeriveServerFromJumpstarter()` in the current codebase). This
means a user who has run `jmp login` can simply run `bob login` with no arguments
and be authenticated to the Build API. The reverse is not needed because jmp does
not call the Build API.

**Consistent flag patterns:**

| Pattern | bob | jmp |
|---------|-----|-----|
| Output format | `-o table\|json\|yaml` | `-o table\|json\|yaml` |
| Verbose/debug | `--verbose` | `--verbose` |
| Insecure TLS | `--insecure` | `--insecure` |
| Timeout | `--timeout <duration>` | `--timeout <duration>` |
| Workspace context | `--workspace <name>` | (implicit from lease context) |

Both CLIs use the same `-o` flag for output format with identical value sets. Both
use `--insecure` for skipping TLS verification (testing only). Both use Go duration
strings for timeout values. This consistency is enforced by convention; a shared
library is not required because the flag surface is small.

**Shared workspace context:**

The Workspace CR is the shared context between bob and jmp. A workspace has:
- A build cache PVC (used by bob for build caching)
- A source PVC (used by bob for source upload via `bob workspace sync`)
- A lease ID (acquired by bob's `--deploy` flag or by jmp's `jmp lease create`,
  stored on the Workspace CR for reuse across commands)

When a user runs `bob build --workspace dev --deploy rpi4`, the acquired lease ID is
written back to the `dev` Workspace CR. A subsequent `jmp shell --workspace dev` (or
`bob deploy --workspace dev`) can reuse that lease without re-acquiring hardware.

**Artifact reference as the universal handle:**

The OCI artifact reference (`oci://registry/repo@sha256:...`) is the clean interface
between bob and jmp. bob produces it (via `bob build --push`), and jmp consumes it
(via `jmp flash <lease> <ref>`). This reference is:
- Immutable (digest-pinned)
- Self-describing (OCI manifest carries format, compression, and build metadata)
- Verifiable (Tekton Chains attestation is attached via OCI referrers API)
- Portable (works across registries, clusters, and air-gapped environments)

A CI pipeline can chain the two CLIs through this reference:
```bash
DIGEST=$(bob build --push quay.io/org/fw:ci --wait -o json | jq -r .artifactDigest)
jmp flash my-lease "oci://quay.io/org/fw@${DIGEST}"
```

### Konflux integration

The operator is designed to work within the Konflux ecosystem. This section maps
Konflux components to the operator's architecture.

**Tekton Chains as Pipeline Observer:**

Tekton Chains runs as a separate controller in the cluster, observing completed
TaskRuns and PipelineRuns. It is not invoked by the operator; it observes
autonomously. The operator's responsibility is to produce observable artifacts:

- Both CRDs expose `PipelineRunName`, `PushTaskRunName`, and `LeaseTaskRunName` in
  status so that Chains knows which Tekton resources to observe.
- The push script writes the OCI digest to a Tekton result named `artifact-digest`.
  Chains includes this in its SLSA provenance attestation as the subject.
- Chains attaches the attestation to the OCI artifact via the OCI Distribution Spec
  v1.1 referrers API. The attestation manifest's `subject` field points to the
  artifact digest stored in `BuildStatus.ArtifactDigest`.

The operator does not configure Chains, does not trigger Chains, and does not read
Chains output. This separation is intentional: Chains is a compliance observer, not
a build participant. The operator produces artifacts with proper Tekton results;
Chains does the rest.

**Conforma as policy engine:**

Conforma (formerly Enterprise Contract) evaluates policies against artifacts. It
operates on published OCI artifacts using their digests and attestations. The
operator's design supports Conforma by:

- Producing OCI artifacts with manifest annotations carrying build metadata (distro,
  target, architecture, builder image, source commit).
- Ensuring Chains generates SLSA attestations that Conforma can verify.
- Providing `ArtifactDigest` in status so that downstream Conforma evaluations can
  reference the exact artifact.

Conforma is not invoked by the operator. It is invoked by the Konflux Release Service
or by CI pipelines as a policy gate before artifact promotion. The seven-gate pipeline
from RHAS maps to Conforma policies: static analysis results, SCA findings, and
compliance evidence are evaluated by Conforma as policy rules against the artifact's
attestation metadata.

**Konflux Release Service for artifact promotion:**

The Konflux Release Service promotes artifacts between registries (e.g., from a
development registry to a staging or production registry). It consumes:

- The `ArtifactDigest` from `BuildStatus` to identify what to promote.
- The Conforma policy evaluation result to determine whether promotion is allowed.
- The target registry configuration from a Release Plan CR.

The operator does not interact with the Release Service directly. The connection
is the artifact digest: the operator produces it, stores it in status, and the
Release Service reads it (or receives it through a CI pipeline trigger).

**Quay as artifact storage:**

Quay is the recommended OCI registry for the Konflux ecosystem. The operator's
`ExportSpec.Destination` URI supports Quay via the `oci://` scheme. Quay supports:

- OCI Image Manifest v1.1 with custom `artifactType` for non-container artifacts.
- OCI Distribution Spec v1.1 referrers API for attestation discovery.
- Tag-based attestation fallback for older registry configurations.
- Organization-level robot accounts for automated push access (attached to the
  build ServiceAccount as `tekton.dev/docker-*` annotated secrets).

**API design decisions driven by Konflux:**

| Konflux component | API design decision |
|-------------------|-------------------|
| Tekton Chains | `ArtifactDigest` in `BuildStatus`, Tekton result `artifact-digest` from push script. |
| Chains (referrers) | `ExportSpec.Destination` uses OCI registry URIs so Chains can attach attestations to the artifact. |
| Conforma | OCI manifest annotations carry build metadata; no custom attestation format needed. |
| Release Service | `ArtifactDigest` is the correlation key for promotion requests. |
| Quay | `oci://` URI scheme in `ExportSpec.Destination`; SA-attached push secrets. |

### Secure Software Factory architecture

The RHAS Secure Software Factory (SSF) describes a three-layer architecture. This
section maps each layer to operator components and validates that the API design
supports all three layers.

**Layer 1 -- Core (Build Execution):**

The Core layer runs Tekton pipelines in hardened build environments. The operator
maps to this layer as follows:

| SSF Core concern | Operator implementation |
|-----------------|----------------------|
| Tekton pipelines | Both CRDs create PipelineRuns with shared envelope (fetch, build, push, lease stages). |
| Standardized stages | Common base types (BuildSpec, BuildStatus) ensure fetch/push/lease stages are identical across build types. Only the build step differs. |
| CoreOS build environments | `RuntimeClassName` field allows specifying hardened pod runtimes (kata, gVisor). Admin-configured, not user-facing. |
| Pluggable builder | `SoftwareBuildBuildSpec.Image` is the parameterized container. Any toolchain in any container image. |
| Build isolation | Each build runs in its own PipelineRun with its own PVC. No shared mutable state between builds except read-only cache PVCs. |

**Layer 2 -- Management (Policy and Attestation):**

The Management layer provides policy enforcement, workload attestation, and node
attestation. The operator does not implement this layer directly but produces the
artifacts and metadata that this layer consumes:

| SSF Management concern | Operator's role |
|-----------------------|----------------|
| Conforma policy | Operator produces OCI artifacts with metadata annotations. Conforma evaluates policies against these. |
| SPIFFE/SPIRE workload attestation | Tekton Chains uses SPIRE for signing attestations when configured. Transparent to the operator. |
| CoreOS node attestation | Cluster infrastructure concern. Transparent to the operator and the CRD API. |
| SLSA provenance | Chains generates SLSA v1.0 attestations from Tekton results. Operator writes `artifact-digest`, `source-commit`, `builder-image-digest` as Tekton results. |

**Layer 3 -- Distribution (Artifact Storage and Promotion):**

The Distribution layer handles artifact storage, promotion, and delivery. The
operator interacts with this layer through the export phase:

| SSF Distribution concern | Operator implementation |
|-------------------------|----------------------|
| Quay artifact storage | `ExportSpec.Destination` pushes to Quay via oras. |
| Artifact promotion | `ArtifactDigest` in status is consumed by Konflux Release Service for promotion decisions. |
| Gated promotion | Not in the operator's scope. Conforma + Release Service handle promotion gates. |
| Air-gapped distribution | `file://` scheme in `ExportSpec.Destination` supports offline artifact export. |

**The seven-gate pipeline from RHAS:**

The RHAS press release describes seven gates. The API does not model these as fields;
they are expressed through the pipeline configuration and external tools:

| Gate | How expressed |
|------|--------------|
| 1. Static code analysis (MISRA, CERT-C) | Pre-build Tekton task in the PipelineRun. Configured by the admin in the pipeline template, not by the CRD. |
| 2. Architectural verification (Enterprise Contract) | Conforma evaluation on the source or intermediate artifacts. External to the operator. |
| 3. SCA (dependency scanning) | Pre-build or post-build Tekton task. Configured by the admin. |
| 4. Build (pluggable builder) | The build step. `SoftwareBuildBuildSpec.Image` + `Command`, or `AIBSpec`. |
| 5. Virtual and physical V&V (Jumpstarter) | `LeaseSpec` on the CRD. The operator acquires a lease and runs the validation command. |
| 6. Compliance evidence (SBOM, SLSA attestation) | Tekton Chains generates SLSA attestation. SBOM generation is a post-build task. Both are external to the CRD. |
| 7. Release (gated promotion) | Konflux Release Service + Conforma. External to the operator. |

Gates 1, 2, 3, 6, and 7 are external to the CRD API. They are pipeline-level
concerns configured by administrators. The CRD API handles gate 4 (build) and gate 5
(V&V). This is the correct boundary: the CRD models what the developer controls
(what to build, where to push, what to validate), not what the platform enforces
(policy gates, signing requirements, promotion rules).

**Mechanism for injecting external gates:** Administrators add pre-build and post-build
Tekton tasks to the pipeline template by annotating the Pipeline with
`automotive.sdv.cloud.redhat.com/unmanaged=true` (which prevents the operator from
overwriting their changes) and editing the Pipeline spec directly to insert additional
tasks. The operator-generated Pipeline provides the build and V&V stages; the
administrator extends it with tasks for static analysis, dependency scanning, SBOM
generation, and other gates. This preserves the operator's lifecycle management while
giving administrators full control over the pipeline shape.

### Agentic design

AI agents (LLM-based coding assistants, autonomous CI agents, PR bots) are first-class
consumers of both CLIs. The design ensures that every operation available to a human
developer is also available to an agent through the same interface.

**Principles:**

1. **Deterministic commands.** Every bob and jmp command has a predictable output
   format when invoked with `-o json`. No interactive prompts, no pagers, no
   terminal-dependent formatting. An agent can parse the JSON output without
   screen-scraping.

2. **Meaningful exit codes.** Exit 0 for success, exit 1 for user error (bad
   arguments, invalid input), exit 2 for transient failure (network timeout, build
   failure), exit 3 for permanent failure (missing permissions, invalid credentials).
   Agents use exit codes for retry logic.

3. **Idempotent operations.** `bob build` with the same source, image, command, and
   target produces the same Build CR name (deterministic from inputs). Re-running
   the same command does not create a duplicate build; it returns the existing build's
   status. This prevents agents from accidentally creating duplicate builds.

4. **Composable pipelines.** bob commands are designed for shell pipelines:
   ```bash
   DIGEST=$(bob build --push quay.io/org/fw:ci -o json --wait | jq -r .artifactDigest)
   bob deploy "oci://quay.io/org/fw@${DIGEST}" --target nucleo-h743zi -o json --wait
   ```
   Each command outputs a self-contained JSON object. No command requires the output
   of a previous command to be in a specific format beyond JSON field access.

5. **No implicit state.** Commands do not rely on working directory, shell history, or
   terminal state. All required context is provided via flags (`--workspace`,
   `--target`, `--server`) or environment variables (`BOB_SERVER`, `BOB_WORKSPACE`).
   Agents do not have shell state; explicit flags ensure reproducibility.

**Agent workflow: PR-driven builds:**

An AI agent creating a pull request uses bob as follows:

```bash
# Agent pushes code to a branch, then triggers a build
bob build https://github.com/org/repo --revision feature-branch \
  --image zephyr-sdk:0.16.5 --command "west build -b nucleo_h743zi" \
  --push quay.io/org/fw:pr-42 --sign keyless \
  -o json --wait > build_result.json

# Agent checks build result
STATUS=$(jq -r .phase build_result.json)
DIGEST=$(jq -r .artifactDigest build_result.json)

# Agent deploys to hardware for validation
if [ "$STATUS" = "Succeeded" ]; then
  bob deploy "oci://quay.io/org/fw@${DIGEST}" --target nucleo-h743zi \
    -o json --wait > deploy_result.json
fi
```

This is the same workflow a human developer would use, but driven programmatically.
The agent does not need to understand Kubernetes, Tekton, or OCI internals. It
uses bob as a build-and-deploy API with JSON input/output.

**Same interfaces for humans, CI, and agents:**

| Consumer | How they interact | What they see |
|----------|------------------|---------------|
| Human developer | `bob build ... --follow` | Streaming logs, colored output, progress indicators. |
| CI pipeline | `bob build ... -o json --wait` | JSON object with status, digest, duration. Exit code for pass/fail. |
| AI agent | `bob build ... -o json --wait` | Same JSON object as CI. Parsed programmatically. |
| GitOps controller | Creates Build CR YAML directly | Kubernetes CRD with full field access. No CLI involved. |

The CLI is the universal interface for interactive and programmatic consumers. The
CRD is the interface for Kubernetes-native consumers (GitOps, other operators).
Both produce the same artifacts with the same provenance metadata.

### Ad-hoc vs gated builds

The design supports a spectrum from throwaway developer builds to production-grade
release pipelines. The spectrum is not a binary choice; it is a progression of
ceremony, where each step adds auditability and assurance.

**The ceremony spectrum:**

| Level | What the developer does | What the platform adds | CLI example |
|-------|------------------------|----------------------|-------------|
| 0. Local only | Build in workspace, inspect output | Nothing (no push, no sign, no record) | `bob build --image gcc:13 --command "make"` |
| 1. Traceable | Build from git with tracked source commit | Source commit in status, build recorded as CR | `bob build https://github.com/org/repo --image gcc:13 --command "make"` |
| 2. Published | Push artifact to dev registry | OCI artifact with annotations, artifact digest in status | `bob build ... --push quay.io/dev/fw:latest` |
| 3. Signed | Sign artifact after push | SLSA attestation via Chains, Sigstore signature | `bob build ... --push ... --sign keyless` |
| 4. Validated | Deploy to hardware, run tests | Jumpstarter lease, V&V results | `bob build ... --push ... --sign ... --deploy nucleo` |
| 5. Released | Promote to production registry | Conforma policy check, Release Service promotion | (external: Konflux Release pipeline) |

**Ad-hoc builds (levels 0-1):**

A developer iterating on firmware does not need to push, sign, or deploy. They run
`bob build` with a source and a toolchain image, inspect the output, and iterate.
The build is ephemeral: the artifact lives on the build PVC until the Build CR is
deleted. No OCI artifact is created, no attestation is generated, no device is
leased. The API supports this by making `export` and `lease` optional.

**Gated builds (levels 2-5):**

A CI pipeline adds ceremony incrementally. Each flag (`--push`, `--sign`, `--deploy`)
adds a lifecycle phase to the build pipeline. The CRD fields mirror this: `export`
adds the push stage, `lease` adds the deploy stage. The platform's seven gates (from
RHAS) are not expressed as CRD fields; they are pipeline-level concerns that the
administrator configures once. The developer's only decision is how far along the
ceremony spectrum to go for a given build.

**The same API serves both:** The key design insight is that ad-hoc and gated builds
use the same CRD with different optional fields populated. There is no separate
"dev build" vs "release build" API. The progressive ceremony is expressed through
field presence, not through different resource types or different CLI commands.

### Kubernetes abstraction strategy

The CRD API necessarily uses Kubernetes concepts (it is a Kubernetes operator). The
CLI must not. This section defines the boundary.

**CRD fields by audience:**

| Field | Audience | CLI exposure | Rationale |
|-------|----------|-------------|-----------|
| `architecture` | Developer | `--arch` flag | Developer chooses target architecture. |
| `target` | Developer | `--target` flag | Developer chooses hardware target by name. |
| `workspace` | Developer | `--workspace` flag | Developer chooses their workspace by name. |
| `export.destination` | Developer | `--push` flag | Developer chooses where to publish. |
| `lease.*` | Developer | `--deploy` flag (+ sub-flags) | Developer chooses to deploy to hardware. |
| `source.*` | Developer | Positional arg + auto-detection | Developer provides source (URL or path). |
| `build.*` | Developer | `--image`, `--command` flags | Developer provides build config. |
| `storageClass` | Administrator | Not exposed in CLI | Admin sets cluster default or OperatorConfig default. |
| `runtimeClassName` | Administrator | Not exposed in CLI | Admin sets in OperatorConfig or build template. |
| `serviceAccountName` | Administrator / CI | Not exposed in CLI | Admin configures during installation. CLI uses default. |
| `buildCachePVC` | Advanced user / CI | `--cache` (optional) | Usually resolved from workspace. Exposed for override. |

**CLI error messages:**

CLI error messages must use user-facing language, not Kubernetes terminology:

| Kubernetes concept | CLI terminology |
|-------------------|----------------|
| Build CR not found | "Build 'foo' not found" |
| PipelineRun failed | "Build failed" (with logs) |
| PVC creation failed | "Could not allocate storage for build" |
| ServiceAccount missing | "Build credentials not configured. Run 'bob login' or contact your administrator." |
| Namespace not found | "Workspace 'foo' not found" |
| RBAC forbidden | "Permission denied. Contact your administrator." |
| CRD not installed | "Build service not available. Contact your administrator." |

**bob does not require kubectl:**

bob communicates with the Build API server (an HTTP REST API), not with the
Kubernetes API server directly. The Build API server is a purpose-built facade
that:
- Accepts OIDC tokens from `bob login`
- Creates and manages Build CRs on behalf of the user
- Streams TaskRun logs via a WebSocket endpoint
- Serves artifact downloads via an HTTP file server
- Returns JSON responses with user-facing field names

Users never need `kubectl`, `oc`, or kubeconfig files. bob only needs the Build API
server URL (saved via `bob login`) and an OIDC token (cached after authentication).

### Extensibility analysis

The API must accommodate future use cases without field additions:

| Use case | How it maps to the API |
|----------|----------------------|
| **Zephyr RTOS firmware** | SoftwareBuild: `image: zephyr-sdk:0.16.5`, `command: west build ...`, `target: nucleo-h743zi` |
| **Bazel monorepo build** | SoftwareBuild: `image: bazel:7.0`, `command: bazel build //target`, no target (build-only) |
| **RPM package build** | SoftwareBuild: `image: rpm-builder:el9`, `command: rpmbuild -ba ...`, `export: oci://...` |
| **Debian package build** | SoftwareBuild: `image: debian:bookworm`, `command: dpkg-buildpackage ...`, `export: oci://...` |
| **Yocto/OE image** | SoftwareBuild: `image: yocto-builder:kirkstone`, `command: bitbake core-image-minimal`, `cachePaths: [/workspace/sstate-cache]` |
| **Android system image** | SoftwareBuild: `image: aosp-builder:14`, `command: m -j$(nproc)`, `target: rpi4` |
| **QNX image** | SoftwareBuild: `image: qnx-builder:8.0` (OEM-provided), `command: make all`, `target: j784s4evm` |
| **Weston compositor build** | SoftwareBuild: `image: meson-builder:latest`, `command: meson setup build && ninja -C build`, no target |
| **bootc container** | ImageBuild: `aib.mode: bootc`, `aib.containerRef: ...`, `target: qemu` |
| **autoSD disk image** | ImageBuild: `aib.distro: autosd`, `aib.mode: disk`, `target: j784s4evm` |
| **Multi-arch build** | Same Build CR submitted once per architecture, distinguished by `architecture` field |
| **Build without push** | Omit `export`; artifact stays on the build PVC |
| **Build + push, no device** | Set `export.destination: oci://...`, omit `lease` |
| **Push to file, no registry** | Set `export.destination: file:///workspace/output/` |
| **New hardware target** | Add entry to `OperatorConfig.Spec.Targets`, reference by name in Build CR |

None of these require new CRD fields.

### Examples

**OperatorConfig** (cluster-wide target definitions):

```yaml
apiVersion: automotive.sdv.cloud.redhat.com/v1alpha1
kind: OperatorConfig
metadata:
  name: default
spec:
  targets:
    j784s4evm:
      format: raw
      compression: lz4
      exporterSelector: board-type=j784s4evm
      cmd: j storage flash ${IMAGE}
    qemu:
      format: qcow2
      compression: gzip
    nucleo-h743zi:
      exporterSelector: device-type=nucleo-h743zi
      cmd: j firmware flash ${IMAGE}
    rpi4:
      format: raw
      compression: xz
      exporterSelector: board-type=rpi4
      cmd: j storage flash ${IMAGE}
```

**ImageBuild** (autoSD disk image for j784s4evm -- format and compression resolved
from target, lease configuration resolved from target):

```yaml
apiVersion: automotive.sdv.cloud.redhat.com/v1alpha1
kind: ImageBuild
metadata:
  name: autosd-j784s4evm
spec:
  architecture: amd64
  storageClass: gp3-csi
  buildCachePVC: dev-workspace-build-cache
  workspace: dev-workspace
  target: j784s4evm
  aib:
    distro: autosd
    mode: disk
    manifest: |
      include: autosd-sample-images/auto-osbuild.mpp.yml
  export:
    destination: oci://quay.io/my-org/autosd-j784s4evm:latest
  lease:
    clientConfigSecretRef: jumpstarter-config
    duration: "03:00:00"
```

**SoftwareBuild** (Zephyr firmware for nucleo-h743zi -- lease configuration resolved
from target):

```yaml
apiVersion: automotive.sdv.cloud.redhat.com/v1alpha1
kind: SoftwareBuild
metadata:
  name: body-ecu-firmware
spec:
  architecture: arm64
  storageClass: gp3-csi
  buildCachePVC: dev-workspace-build-cache
  workspace: dev-workspace
  target: nucleo-h743zi
  source:
    type: git
    git:
      url: https://github.com/my-org/body-ecu
      revision: main
  build:
    image: zephyr-sdk:0.16.5
    command: west build -b nucleo_h743zi app/
    artifactPath: build/zephyr/zephyr.bin
    cachePaths:
      - /workspace/.ccache
      - /workspace/.west/modules
    timeoutSeconds: 1800
  export:
    destination: oci://quay.io/my-org/body-ecu-firmware:latest
  lease:
    clientConfigSecretRef: jumpstarter-config
    duration: "01:00:00"
```

**SoftwareBuild** (kernel RPM build from workspace PVC, no device deployment):

```yaml
apiVersion: automotive.sdv.cloud.redhat.com/v1alpha1
kind: SoftwareBuild
metadata:
  name: kernel-rpm
spec:
  architecture: amd64
  buildCachePVC: dev-workspace-build-cache
  workspace: dev-workspace
  source:
    type: pvc
    pvc:
      claimName: dev-workspace-pvc
      path: /kernel-src
  build:
    image: rpm-builder:el9
    command: rpmbuild -ba SPECS/kernel.spec
    artifactPath: ~/rpmbuild/RPMS/
    cachePaths:
      - /workspace/.ccache
    timeoutSeconds: 3600
  export:
    destination: oci://quay.io/my-org/kernel-rpms:latest
```

### Assumption log

| Assumption | Verification | Status |
|-----------|-------------|--------|
| Tekton SA-annotated secrets (`tekton.dev/git-*`, `tekton.dev/docker-*`) are active and not deprecated | Researched Tekton docs and source for v1.11 (latest stable, 2025). Mechanism is active, independent of deprecated PipelineResources. `disable-creds-init: true` can disable it. | Verified |
| `oci://` URI scheme is usable for CRD fields | Not IANA-registered. Tools use varying conventions (`docker://` in skopeo, bare refs in oras/crane). But as a CRD-internal convention it provides clear parseability and extensibility. | Accepted as convention |
| OCI Image Manifest v1.1 `artifactType` field is standardized | Part of the OCI Image Spec v1.1, ratified. Used by oras for non-container artifacts. | Verified |
| OCI Distribution Spec v1.1 referrers API is how Chains attaches attestations | Chains uses referrers API when registry supports it, tag-based fallback (`sha256-<hex>.att`) otherwise. | Verified |
| Jumpstarter exporter selector uses label-based matching | Confirmed from existing OperatorConfig (`board-type=j784s4evm`). Jumpstarter selects exporters by matching labels. | Verified |
| `oras push` outputs the manifest digest on success | Standard oras behavior. Digest is printed to stdout. Can be captured and written to Tekton result. | Verified |
| Go struct embedding with `json:",inline"` works for Kubebuilder CRD generation | Standard Kubebuilder pattern used by many operators. Generates flat CRD schema. | Verified |
| Format and compression can be moved to OperatorConfig without losing per-build flexibility | Users can still pass format/compression via `aib.aibExtraArgs` for exceptional cases. The target mapping covers the common case. | Verified |
| Target/export/lease are phases of a single artifact lifecycle, not independent options | `lease.cmd` templates `${IMAGE}` from export destination + digest. Without export, there is no `${IMAGE}`. The dependency chain is enforced by the controller: target shapes build, export publishes, lease consumes the published reference. | Design decision |
| Flat field layout (no `artifact` struct nesting) is preferable to grouping | Nesting adds YAML depth without new information. Each phase is independently optional and composes naturally as flat fields. Controller validation enforces the dependency chain regardless of struct layout. | Design decision |
| CLI auto-detection of build type from input is feasible | AIB manifests have recognizable file extensions (`.aib.yml`, `.mpp.yml`) and YAML structure. SoftwareBuild inputs are git URLs, directories, or explicit `--image`/`--command` flags. False positives are unlikely. | Accepted |
| bob and jmp are complementary, not competing CLIs | bob is artifact-first (code -> build -> push -> deploy). jmp is device-first (lease -> flash -> test -> release). The OCI artifact reference is the clean interface between them. Merging would create a monolithic tool that does everything poorly. | Design decision |

### Migration path

1. **v1alpha1 breaking changes are acceptable.** The API is pre-v1; breaking changes
   are expected.
2. ImageBuild CRs using `spec.secretRef` or `spec.pushSecretRef` must migrate their
   secrets to SA-annotated secrets on the `ado-build` ServiceAccount (or a custom SA
   specified via `serviceAccountName`).
3. ImageBuild CRs using `spec.export.format` and `spec.export.compression` must move
   these to `OperatorConfig.Spec.Targets` entries.
4. ImageBuild CRs using `spec.export.disk.oci` or `spec.export.container` must switch
   to `spec.export.destination` with `oci://` prefix.
5. ImageBuild CRs using `spec.flash.*` must rename to `spec.lease.*`.
6. OperatorConfig CRs using `spec.jumpstarter.targetMappings` must move entries to
   `spec.targets` and rename `selector` to `exporterSelector`, `flashCmd` to `cmd`.
7. Existing SoftwareBuild CRs (5-stage model) are not backward compatible. Full
   rewrite required -- this is expected given the pre-v1alpha1 state.
8. CLI rename from `caib` to `bob`. The `caib` binary continues to work as a symlink
   during migration. Command mapping: `caib image build` -> `bob build` (AIB manifest
   auto-detected), `caib image flash` -> `bob deploy`, `caib image list` -> `bob list`,
   `caib image show` -> `bob show`. The `image` subcommand prefix is dropped because
   bob is artifact-centric, not image-centric.
