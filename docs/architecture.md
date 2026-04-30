# Architecture

This document describes the internal architecture of the CentOS Automotive Suite Operator, its components, custom resource definitions, and integrations.

## Component Overview

```text
+--------------------------------------------------------------+
|                    OpenShift Cluster                          |
|                                                              |
|  +------------------+    +------------------+                |
|  | Controller       |    | Build API        |                |
|  | Manager          |    | Server           |                |
|  |                  |    |                  |                |
|  | - ImageBuild     |    | - REST endpoints |                |
|  | - Image          |    | - Log streaming  |                |
|  | - OperatorConfig |    | - Auth (OAuth)   |                |
|  | - ContainerBuild |    | - File upload    |                |
|  | - ImageReseal    |    +--------+---------+                |
|  | - CatalogImage   |             |                          |
|  | - Workspace      |    +--------v---------+                |
|  +--------+---------+    | Init Secrets     |                |
|           |              | (init container) |                |
|           |              +------------------+                |
|  +--------v---------+                                        |
|  | Tekton Pipelines |    +------------------+                |
|  | - PipelineRuns   |    | caib CLI         |                |
|  | - TaskRuns       |    | (external tool)  |                |
|  +------------------+    +------------------+                |
+--------------------------------------------------------------+
```

## Controller Manager

The Controller Manager (`cmd/main.go`) is the main operator process. It runs multiple controllers using controller-runtime:

### ImageBuild Controller (`internal/controller/imagebuild/`)

Reconciles ImageBuild custom resources. On creation:

1. Validates the ImageBuild spec.
2. Creates a PersistentVolumeClaim for the build workspace.
3. Creates a Tekton PipelineRun with the appropriate tasks (build, push, flash).
4. Monitors the PipelineRun and updates the ImageBuild status through phases.
5. Handles build expiry (TTL) and resource cleanup.

Exposes Prometheus metrics for build counts, durations, and phase transitions.

### Image Controller (`internal/controller/image/`)

Manages Image custom resources. Tracks built images with their location metadata, including registry URL, digest, architecture, and format.

### OperatorConfig Controller (`internal/controller/operatorconfig/`)

Reconciles the cluster-wide OperatorConfig singleton. Deploys or undeploys optional components based on configuration:

- When `osBuilds.enabled` is true, deploys Tekton Task and Pipeline definitions.
- When `monitoring.enabled` is true, deploys a ServiceMonitor for Prometheus.
- When `tracing.enabled` is true, configures OpenTelemetry trace export.
- Detects Jumpstarter CRDs and marks `jumpstarterAvailable` in status.

Managed Tekton resources are updated on each reconciliation. To prevent overwrites during development, annotate resources with `automotive.sdv.cloud.redhat.com/unmanaged=true`.

### ContainerBuild Controller (`internal/controller/containerbuild/`)

Handles container build operations for the container build workflow.

### ImageReseal Controller (`internal/controller/imagereseal/`)

Manages TPM-based image resealing operations for secure boot workflows.

### CatalogImage Controller (`internal/controller/catalogimage/`)

Manages catalog image publishing with circuit breaker protection and audit logging.

### Workspace Controller (`internal/controller/workspace/`)

Manages developer workspace lifecycle, including pod creation, PVC provisioning, auto-pause on idle, and resource limits enforcement.

## Build API Server

The Build API (`cmd/build-api/`, `internal/buildapi/`) is a REST API server deployed within the operator namespace. It serves as the backend for the caib CLI.

**Responsibilities:**

- Create ImageBuild CRs from CLI requests
- Stream build logs in real time
- Handle file uploads for builds with local file references
- Manage artifact downloads from completed builds
- Handle registry authentication and token management
- Coordinate sealed (TPM) operations

**Authentication:**

On OpenShift, the Build API is protected by an OAuth proxy sidecar. The proxy handles OpenShift OAuth authentication and forwards authorized requests to the API server. The Build API also supports JWT authentication for OIDC providers and internal token-based authentication.

**Deployment:**

The Build API is deployed as part of the operator when `osBuilds.enabled` is true in the OperatorConfig. It runs as a Deployment with an OAuth proxy sidecar and is exposed via an OpenShift Route.

## caib CLI

The `caib` CLI (`cmd/caib/`) is a command-line tool that communicates with the Build API. It provides a streamlined interface for build operations without requiring users to write ImageBuild YAML.

See the [User Guide](user-guide.md) for usage instructions and the [Reference](reference.md) for complete command documentation.

## Init Secrets

The Init Secrets component (`cmd/init-secrets/`) is an init container that runs before the Build API server starts. It handles OAuth secret setup for OpenShift deployments, creating the necessary secrets for the OAuth proxy sidecar.

## CRD Reference

### ImageBuild

API Group: `automotive.sdv.cloud.redhat.com/v1alpha1`

#### Spec Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `architecture` | string | | Target architecture (`amd64`, `arm64`) |
| `storageClass` | string | | Storage class for the build workspace PVC |
| `runtimeClassName` | string | | Runtime class for the build pod |
| `secretRef` | string | | Secret containing registry credentials |
| `pushSecretRef` | string | | kubernetes.io/dockerconfigjson secret for push |
| `buildCachePVC` | string | | PVC name for osbuild build cache persistence |
| `workspace` | string | | Workspace CR name this build belongs to |
| `secureBuild` | bool | false | Resolve tasks from signed Tekton Bundle |
| `taskBundleRef` | string | | Digest-pinned OCI reference to Tekton Bundle |
| `ttl` | string | | Time-to-live for the build (Go duration format) |

#### AIB Spec (`spec.aib`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `distro` | string | (required) | Distribution to build (`autosd`) |
| `target` | string | (required) | Target platform (`qemu`, `aws`, etc.) |
| `mode` | string | `image` | Build mode: `package`, `image`, `bootc`, `disk` |
| `manifest` | string | | Inline AIB manifest YAML content |
| `manifestFileName` | string | | Original filename of the manifest |
| `image` | string | | AIB container image override |
| `builderImage` | string | | Custom osbuild builder container image |
| `rebuildBuilder` | bool | false | Force rebuild of cached builder image |
| `inputFilesServer` | bool | false | Enable upload server for local file references |
| `containerRef` | string | | Existing bootc container (required for mode=disk) |
| `customDefs` | []string | | Custom environment variable definitions |
| `aibExtraArgs` | []string | | Extra arguments passed to AIB |

#### Export Spec (`spec.export`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `format` | string | `qcow2` | Disk image output format |
| `compression` | string | `gzip` | Compression algorithm: `lz4`, `gzip`, `xz` |
| `buildDiskImage` | bool | false | Build a disk image from the bootc container |
| `container` | string | | OCI registry URL for container push |
| `useServiceAccountAuth` | bool | false | Use SA token for registry auth |
| `disk.oci` | string | | OCI registry URL for disk image push |

#### Flash Spec (`spec.flash`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `clientConfigSecretRef` | string | | Secret containing Jumpstarter client config |
| `leaseDuration` | string | `03:00:00` | Device lease duration (HH:MM:SS) |
| `leaseName` | string | | Existing lease name (mutually exclusive with duration) |
| `flashCmd` | string | | Override flash command from target mappings |
| `exporterSelector` | string | | Override exporter selector from target mappings |

#### Status Fields

| Field | Type | Description |
|-------|------|-------------|
| `phase` | string | Current build phase (Pending, Uploading, Building, Pushing, Flashing, Completed, Failed, Cancelled, Expired) |
| `startTime` | Time | When the build started |
| `completionTime` | Time | When the build finished |
| `message` | string | Detail about the current phase |
| `pvcName` | string | PVC storing the build artifact |
| `pipelineRunName` | string | Active PipelineRun name |
| `aibImageUsed` | string | AIB container image used for the build |
| `builderImageUsed` | string | Builder container image used |
| `expiresAt` | Time | When the build will expire (nil if disabled) |

### Image

API Group: `automotive.sdv.cloud.redhat.com/v1alpha1`

#### Spec Fields

| Field | Type | Description |
|-------|------|-------------|
| `distro` | string | Distribution |
| `target` | string | Build target |
| `architecture` | string | Target architecture |
| `exportFormat` | string | Output format |
| `mode` | string | Build mode |
| `size.compressedBytes` | int64 | Compressed image size |
| `size.uncompressedBytes` | int64 | Uncompressed image size |
| `location.type` | string | Storage type (`registry`) |
| `location.registry.url` | string | Full registry URL |
| `location.registry.digest` | string | Content-addressable digest |
| `metadata.createdBy` | string | Creator identifier |
| `metadata.sourceImageBuild` | string | Source ImageBuild reference |
| `tags` | []string | Categorization labels |
| `description` | string | Human-readable description |
| `version` | string | Image version |

### OperatorConfig

API Group: `automotive.sdv.cloud.redhat.com/v1alpha1`

The OperatorConfig is a cluster-wide singleton. Key configuration sections:

#### OS Builds (`spec.osBuilds`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | true | Deploy Tekton tasks for OS builds |
| `useMemoryVolumes` | bool | false | Use tmpfs-backed emptyDir volumes |
| `memoryVolumeSize` | string | | Size limit for memory volumes |
| `pvcSize` | string | `8Gi` | PVC size for build workspaces |
| `storageClass` | string | | Storage class for build PVCs |
| `runtimeClassName` | string | | Runtime class for build pods |
| `buildTimeoutMinutes` | int32 | 90 | Timeout for build tasks |
| `flashTimeoutMinutes` | int32 | 240 | Timeout for flash tasks |
| `defaultBuildTTL` | string | `24h` | Default build time-to-live |
| `maxBuildTTL` | string | | Maximum TTL users can request |
| `nodeSelector` | map | | Node labels for build pod scheduling |
| `tolerations` | []Toleration | | Tolerations for build pods |
| `taskBundleRef` | string | | Signed Tekton Bundle OCI reference |

#### Build API (`spec.buildAPI`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `maxUploadFileSize` | int64 | 1073741824 | Max upload file size (1 GB) |
| `maxTotalUploadSize` | int64 | 2147483648 | Max total upload size (2 GB) |
| `maxLogStreamDurationMinutes` | int32 | 120 | Max log streaming duration |
| `clientTokenExpiryDays` | int32 | 30 | Client token expiry |
| `authentication` | object | | Auth config (internal, JWT/OIDC) |

#### Images (`spec.images`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `automotiveImageBuilder` | string | `quay.io/centos-sig-automotive/automotive-image-builder:1.3.0` | AIB container image |
| `yqHelper` | string | `quay.io/konflux-ci/yq:latest` | yq helper image |
| `oauthProxy` | string | `registry.redhat.io/openshift4/ose-oauth-proxy:latest` | OAuth proxy image |
| `operator` | string | `quay.io/rh-sdv-cloud/automotive-dev-operator:latest` | Operator image |

#### Jumpstarter (`spec.jumpstarter`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `image` | string | `quay.io/jumpstarter-dev/jumpstarter:latest` | Jumpstarter CLI image |
| `namespace` | string | | Jumpstarter installation namespace |
| `defaultLeaseDuration` | string | `03:00:00` | Default device lease duration |
| `targetMappings` | map | | Build target to exporter mappings |

## Tekton Integration

The operator uses OpenShift Pipelines (Tekton) to execute builds. Task definitions are stored in `internal/common/tasks/` and deployed to the cluster by the OperatorConfig controller.

### Build Pipeline Flow

```text
                    PipelineRun
                        |
          +-------------+-------------+
          |             |             |
    build-image    push-image    flash-image
    (TaskRun)      (TaskRun)     (TaskRun)
          |             |             |
     AIB builds    oras push    jmp flash
     the image     to registry   to hardware
```

Each ImageBuild creates a PipelineRun with up to three tasks:

1. **build-image**: Runs automotive-image-builder to create the image.
2. **push-image**: (Optional) Pushes the built artifact to a container registry.
3. **flash-image**: (Optional) Flashes the image to target hardware via Jumpstarter.

### Managed Resources

The operator manages Tekton Task and Pipeline definitions. These are updated on each OperatorConfig reconciliation. To prevent the operator from overwriting manual changes during development:

```sh
kubectl annotate task build-automotive-image \
  automotive.sdv.cloud.redhat.com/unmanaged=true \
  -n automotive-dev-operator-system
```

See [DEVELOPMENT.md](../DEVELOPMENT.md) for details.

## OpenShift Integration

- **Routes**: The Build API is exposed via an OpenShift Route for external access.
- **OAuth Proxy**: The Build API deployment includes an OAuth proxy sidecar for authentication.
- **Internal Registry**: Builds can push to the OpenShift internal image registry using service account tokens.
- **SecurityContextConstraints**: Build pods require elevated privileges for container-in-container operations.

## Jumpstarter Integration

When configured, the operator can flash built images directly to target hardware using [Jumpstarter](https://jumpstarter.dev/). The OperatorConfig defines target mappings that associate build targets (e.g., `j784s4evm`) with Jumpstarter exporter selectors and flash commands.

## Data Flow

1. **User** runs `caib image build` or creates an ImageBuild CR.
2. **Build API** (if used) validates the request and creates an ImageBuild CR.
3. **ImageBuild Controller** detects the new CR, creates a PVC and PipelineRun.
4. **Tekton** executes the build-image task using the AIB container.
5. On success, the push-image task exports artifacts to the configured registry.
6. If flash is configured, the flash-image task flashes the image to hardware.
7. **Image Controller** creates an Image CR recording the artifact location.
8. **Build expiry** (TTL): after the configured duration, build resources are cleaned up while the ImageBuild CR is preserved.

## Next Steps

- [Reference](reference.md) -- CLI and API reference
- [Contributing](contributing.md) -- Development setup
- [Observability Setup](observability-setup.md) -- Monitoring and tracing configuration
