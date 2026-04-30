# Reference

This page provides a complete reference for the `caib` CLI commands and the Build API endpoints.

## CLI Command Reference

### Global Flags

| Flag | Description |
|------|-------------|
| `--version` | Print the caib version |

### image build

Builds a bootc container image with optional disk image creation.

```sh
caib image build <manifest.aib.yml> [flags]
```

**Required flags** (one of):

| Flag | Description |
|------|-------------|
| `--push <url>` | Push destination (external registry URL) |
| `--internal-registry` | Push to OpenShift internal registry |

**Optional flags:**

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |
| `-n`, `--name` | (auto-generated) | Unique build name |
| `-d`, `--distro` | `autosd` | Distribution to build |
| `-t`, `--target` | `qemu` | Target platform |
| `-a`, `--arch` | (current system) | Architecture (`amd64`, `arm64`) |
| `--disk` | `false` | Also build a disk image from the container |
| `--format` | (inferred from `-o`) | Disk image format (`qcow2`, `raw`, `simg`) |
| `--compress` | `gzip` | Compression: `gzip`, `lz4`, `xz` |
| `--push-disk` | | Push disk image as OCI artifact |
| `-o`, `--output` | | Download disk image to local file (implies `--disk`) |
| `--builder-image` | | Custom aib-build container |
| `--aib-image` | `quay.io/.../automotive-image-builder:1.3.0` | AIB container image |
| `--storage-class` | | Storage class for build workspace PVC |
| `-D`, `--define` | | Custom definition `KEY=VALUE` (repeatable) |
| `--timeout` | `60` | Timeout in minutes |
| `-w`, `--wait` | `false` | Wait for build to complete |
| `-f`, `--follow` | `true` | Follow build logs |
| `--internal-registry` | `false` | Push to OpenShift internal registry |
| `--image-name` | (build name) | Override image name in internal registry |
| `--image-tag` | (build name) | Override tag in internal registry |

### image build-dev

Builds a disk image (ostree or package-based) for development workflows.

```sh
caib image build-dev <manifest.aib.yml> [flags]
```

**Required flags:**

| Flag | Description |
|------|-------------|
| `--mode` | Build mode: `image` (ostree) or `package` |
| `--format` | Export format: `qcow2`, `raw`, `simg` |

**Optional flags:**

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |
| `-n`, `--name` | | Unique build name |
| `-d`, `--distro` | `autosd` | Distribution |
| `-t`, `--target` | `qemu` | Target platform |
| `-a`, `--arch` | (current system) | Architecture |
| `--compress` | `gzip` | Compression algorithm |
| `--push` | | Push disk image as OCI artifact |
| `-o`, `--output` | | Download artifact to local file |
| `--aib-image` | (default) | AIB container image |
| `--storage-class` | | Storage class for build workspace PVC |
| `-D`, `--define` | | Custom definition `KEY=VALUE` (repeatable) |
| `--timeout` | `60` | Timeout in minutes |
| `-w`, `--wait` | `false` | Wait for build to complete |
| `-f`, `--follow` | `true` | Follow build logs |

### image disk

Creates a disk image from an existing bootc container in a registry.

```sh
caib image disk <container-ref> [flags]
```

**Optional flags:**

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |
| `-n`, `--name` | (auto-generated) | Build job name |
| `-o`, `--output` | | Download disk image to local file |
| `--format` | (inferred from `-o`) | Disk image format |
| `--compress` | `gzip` | Compression algorithm |
| `--push` | | Push disk image as OCI artifact |
| `-d`, `--distro` | `autosd` | Distribution |
| `-t`, `--target` | `qemu` | Target platform |
| `-a`, `--arch` | (current system) | Architecture |
| `--aib-image` | (default) | AIB container image |
| `--storage-class` | | Kubernetes storage class |
| `--timeout` | `60` | Timeout in minutes |
| `-w`, `--wait` | `false` | Wait for completion |
| `-f`, `--follow` | `true` | Follow build logs |

### image reseal

Reseal a bootc container image with a new TPM key.

```sh
caib image reseal <source-container> <output-container> [flags]
```

### image prepare-reseal

Prepare a bootc container image for resealing (first step in two-step seal workflow).

```sh
caib image prepare-reseal <source-container> <output-container> [flags]
```

### image extract-for-signing

Extract components from a container image for external signing.

```sh
caib image extract-for-signing <source-container> <output-artifact> [flags]
```

### image inject-signed

Inject externally signed components back into a container image.

```sh
caib image inject-signed <source-container> <signed-artifact> <output-container> [flags]
```

**Shared sealed operation flags:**

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |
| `--input` | | Input container ref (alternative to positional) |
| `--output` | | Output container ref (alternative to positional) |
| `--aib-image` | (default) | AIB container image |
| `--builder-image` | | Builder container image |
| `--arch` | (auto-detected) | Target architecture |
| `--key` | | Path to local PEM key file |
| `--passwd` | | Password for encrypted key file |
| `--key-secret` | | Cluster secret containing sealing key |
| `--key-password-secret` | | Cluster secret containing key password |
| `--registry-auth-file` | | Docker/Podman auth file path |
| `--extra-args` | | Extra arguments for AIB (repeatable) |
| `--timeout` | `120` | Timeout in minutes |
| `-w`, `--wait` | `false` | Wait for completion |
| `-f`, `--follow` | `true` | Stream task logs |
| `--signed` | | Signed artifact ref (inject-signed only) |

### image download

Downloads artifacts from a completed build.

```sh
caib image download <build-name> [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |
| `-o`, `--output` | (required) | Destination file or directory |

### image list

Lists existing builds.

```sh
caib image list [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |

### image show

Shows detailed information for a single build.

```sh
caib image show <build-name> [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |
| `-o`, `--output` | `table` | Output format: `table`, `json`, `yaml` |

### image logs

Follow the log output of an active or completed build.

```sh
caib image logs <build-name> [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |
| `--timeout` | `60` | Timeout in minutes |

### image token

Request a fresh, short-lived registry token for a completed build that used the internal OpenShift registry.

```sh
caib image token <build-name> [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |

### image delete

Delete an ImageBuild and its associated resources (PipelineRuns, TaskRuns, PVCs, Secrets).

```sh
caib image delete <build-name> [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |

### image cancel

Cancel an in-progress build by cancelling its Tekton PipelineRun.

```sh
caib image cancel <build-name> [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |

### image flash

Flash a disk image from an OCI registry to a hardware device via Jumpstarter.

```sh
caib image flash <oci-registry-reference> [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--server` | `$CAIB_SERVER` | Build API server URL |
| `--token` | `$CAIB_TOKEN` | Bearer token |
| `--client` | (auto-detected) | Path to Jumpstarter client config file |
| `-n`, `--name` | (auto-generated) | Name for the flash job |
| `-t`, `--target` | | Target platform for exporter lookup |
| `--exporter` | | Direct exporter selector (alternative to `--target`) |
| `--lease-duration` | `03:00:00` | Device lease duration (HH:MM:SS) |
| `--lease` | | Existing Jumpstarter lease name |
| `--flash-cmd` | | Override flash command |
| `--registry-auth-file` | | Path to Docker/Podman auth file |
| `-f`, `--follow` | `false` | Follow flash logs |
| `-w`, `--wait` | `true` | Wait for flash to complete |

## Build API Endpoints

The Build API is a REST server exposed via an OpenShift Route. All endpoints require authentication (Bearer token).

For the full OpenAPI specification, see [openapi.yaml](openapi.yaml).

**Build routes (`/v1/builds`):**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/builds` | List all builds |
| `POST` | `/v1/builds` | Create a new build |
| `GET` | `/v1/builds/{name}` | Get build details |
| `GET` | `/v1/builds/{name}/logs` | Stream build logs |
| `GET` | `/v1/builds/{name}/progress` | Get build progress |
| `GET` | `/v1/builds/{name}/template` | Get build template |
| `POST` | `/v1/builds/{name}/uploads` | Upload files for a build |
| `POST` | `/v1/builds/{name}/token` | Create a registry token for the build |
| `POST` | `/v1/builds/{name}/cancel` | Cancel an in-progress build |
| `DELETE` | `/v1/builds/{name}` | Delete a build |

**Flash routes (`/v1/flash`):**

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/flash` | Create a flash job |
| `GET` | `/v1/flash` | List flash jobs |
| `GET` | `/v1/flash/{name}` | Get flash job details |
| `GET` | `/v1/flash/{name}/logs` | Stream flash job logs |

**Other route groups:**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/config` | Get operator configuration |
| `POST` | `/v1/container-builds` | Create a container build |
| `GET` | `/v1/container-builds` | List container builds |
| `GET` | `/v1/container-builds/{name}` | Get container build details |
| `POST` | `/v1/container-builds/{name}/upload` | Upload files for a container build |
| `GET` | `/v1/container-builds/{name}/logs` | Stream container build logs |

Additional route groups for sealed operations, workspaces, and catalog publishing are registered dynamically. See [openapi.yaml](openapi.yaml) for the complete specification.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `CAIB_SERVER` | Build API base URL (equivalent to `--server`) |
| `CAIB_TOKEN` | Bearer token (equivalent to `--token`) |
| `REGISTRY_USERNAME` | Registry username for push operations |
| `REGISTRY_PASSWORD` | Registry password for push operations |
| `REGISTRY_AUTH_FILE` | Path to Docker/Podman auth file |

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| Non-zero | Validation errors, upload failures, or build failure |

## Next Steps

- [User Guide](user-guide.md) -- Workflow-oriented CLI usage
- [Architecture](architecture.md) -- CRD field reference
- [Glossary](glossary.md) -- Term definitions
