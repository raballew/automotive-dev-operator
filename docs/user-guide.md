# User Guide

This guide covers using the `caib` CLI to create, monitor, and manage automotive OS image builds. For installation and initial setup, see [Getting Started](getting-started.md).

## Installing the CLI

Build from source (requires Go 1.22+):

```sh
make build-caib
# or
go build -o bin/caib ./cmd/caib
```

Pre-built binaries are available from [GitHub Releases](https://github.com/centos-automotive-suite/automotive-dev-operator/releases) for Linux (amd64, arm64) and macOS (arm64).

## Configuration

Set the Build API endpoint:

```sh
export CAIB_SERVER=https://your-build-api.example
```

Or pass `--server` on every command. Check the current version:

```sh
bin/caib --version
```

## Build Types

The operator supports two primary build approaches. The choice depends on whether you need OTA updates.

| Aspect | Bootc Build (`image build`) | Dev Build (`image build-dev`) |
|--------|---------------------------|-------------------------------|
| Output | Container image (+ optional disk) | Disk image only |
| Update mechanism | `bootc switch` / `bootc upgrade` | Requires re-imaging |
| Use case | Production, OTA-updatable systems | Development, standalone disk images |
| Build mode | Always `bootc` | `image` (ostree) or `package` |

## Bootc Builds

Bootc builds produce OCI container images that can be deployed with `bootc`. This is the recommended approach for production.

### Build a Bootc Container Image

```sh
bin/caib image build manifest.aib.yml \
  --arch arm64 \
  --push quay.io/myorg/automotive-os:latest
```

The built container can then be used on target systems:

```sh
bootc switch quay.io/myorg/automotive-os:latest
```

### Build a Bootc Container with Disk Image

Build a container and also create a disk image from it:

```sh
bin/caib image build manifest.aib.yml \
  --arch arm64 \
  --push quay.io/myorg/automotive-os:latest \
  --disk \
  --format qcow2 \
  --push-disk quay.io/myorg/automotive-disk:latest \
  -o ./output/disk.qcow2
```

### Push to OpenShift Internal Registry

No external registry credentials are needed when using the internal registry:

```sh
bin/caib image build manifest.aib.yml \
  --arch arm64 \
  --internal-registry
```

With a custom image name and tag:

```sh
bin/caib image build manifest.aib.yml \
  --arch arm64 \
  --internal-registry \
  --image-name my-automotive-os \
  --image-tag v1.0
```

## Development Builds

Development builds produce standalone disk images without bootc container integration.

```sh
bin/caib image build-dev manifest.aib.yml \
  --arch arm64 \
  --mode image \
  --format qcow2 \
  -o ./disk.qcow2
```

Required flags for dev builds: `--mode` (`image` or `package`) and `--format` (`qcow2`, `raw`, `simg`).

Push the disk image as an OCI artifact:

```sh
bin/caib image build-dev manifest.aib.yml \
  --arch arm64 \
  --mode image \
  --format qcow2 \
  --push quay.io/myorg/disk-image:v1.0
```

## Creating Disk Images from Existing Containers

Create a disk image from a container that already exists in a registry:

```sh
bin/caib image disk quay.io/myorg/my-os:v1 \
  -o ./disk.qcow2 \
  --format qcow2
```

Or push the disk image as an OCI artifact:

```sh
bin/caib image disk quay.io/myorg/my-os:v1 \
  --push quay.io/myorg/my-disk:v1
```

## Sealed Operations (TPM)

Sealed operations manage TPM-based image sealing for secure boot workflows.

### Reseal an Image

Reseal a bootc container image with a new TPM key:

```sh
bin/caib image reseal quay.io/myorg/my-os:v1 quay.io/myorg/my-os:resealed
```

With an explicit key:

```sh
bin/caib image reseal quay.io/myorg/my-os:v1 quay.io/myorg/my-os:resealed \
  --key ./seal-key.pem
```

### Two-Step Seal Workflow

For workflows that require external signing:

```sh
# Step 1: Prepare for resealing
bin/caib image prepare-reseal quay.io/myorg/my-os:v1 quay.io/myorg/my-os:prepared

# Step 2: Extract components for external signing
bin/caib image extract-for-signing quay.io/myorg/my-os:prepared quay.io/myorg/signing-artifact

# Step 3: (External signing happens here)

# Step 4: Inject signed components
bin/caib image inject-signed quay.io/myorg/my-os:prepared quay.io/myorg/signed-artifact quay.io/myorg/my-os:signed
```

## Monitoring and Managing Builds

### List Builds

```sh
bin/caib image list
```

### Show Build Details

```sh
bin/caib image show my-build

# Machine-readable output
bin/caib image show my-build -o json
bin/caib image show my-build -o yaml
```

### Download Artifacts

```sh
bin/caib image download my-build -o ./output/disk.qcow2
```

### Follow Build Logs

Build commands follow logs by default (`--follow=true`). To wait for completion without following logs:

```sh
bin/caib image build manifest.aib.yml \
  --push quay.io/myorg/result:latest \
  --wait \
  --follow=false
```

## Authentication

The CLI discovers authentication credentials in this order:

1. `--token` flag
2. `CAIB_TOKEN` environment variable
3. Bearer token from kubeconfig (OpenShift `oc login`, exec plugins)
4. `oc whoami -t` command (if `oc` is available)

### Registry Authentication

For registry push operations (`--push`, `--push-disk`, sealed operations):

1. `--registry-auth-file` flag (explicit path to Docker/Podman auth file)
2. `REGISTRY_USERNAME` / `REGISTRY_PASSWORD` environment variables
3. Auto-discovery from standard auth file locations:
   - `$REGISTRY_AUTH_FILE`
   - `$XDG_RUNTIME_DIR/containers/auth.json`
   - `/run/containers/<uid>/auth.json`
   - `~/.config/containers/auth.json`

### OpenShift Internal Registry

When using `--internal-registry`, no credentials are needed. The system automatically creates a short-lived service account token for the `pipeline` SA.

## Manifest File References

The CLI automatically uploads local file references found in manifests. Relative paths in `source_path` fields are uploaded to the build workspace:

```yaml
content:
  add_files:
    - path: /etc/myapp/config.yaml
      source_path: files/config.yaml  # Local file, uploaded automatically
```

Supported locations for automatic upload:

- `content.add_files[].source_path`
- `qm.content.add_files[].source_path`

## Timeouts and Retries

| Operation | Default Timeout | Notes |
|-----------|----------------|-------|
| Upload readiness | 10 minutes | Waits for the upload pod to become ready |
| Build execution | 60 minutes | Configurable with `--timeout` |
| Log following | Automatic retry | Retries on HTTP 503/504 while build pod starts |
| Artifact download | 30 minutes | Waits for artifact availability |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `CAIB_SERVER` | Build API base URL (equivalent to `--server`) |
| `CAIB_TOKEN` | Bearer token (equivalent to `--token`) |
| `REGISTRY_USERNAME` | Registry username for push operations |
| `REGISTRY_PASSWORD` | Registry password for push operations |
| `REGISTRY_AUTH_FILE` | Path to Docker/Podman auth file |

## Troubleshooting

| Symptom | Cause | Solution |
|---------|-------|----------|
| "upload pod not ready" | Upload pod starting | CLI retries automatically |
| HTTP 503/504 during log follow | Build pod starting | CLI retries automatically |
| Build fails after upload | PVC transition timing | Increase `--timeout`, check operator logs |
| "no bearer token found" | Not logged in | Run `oc login` or set `CAIB_TOKEN` |
| Registry auth failure | Missing credentials | Run `podman login`, set env vars, or use `--registry-auth-file` |

## Next Steps

- [Reference](reference.md) -- Complete CLI command reference with all flags
- [Architecture](architecture.md) -- How builds flow through the system
- [Glossary](glossary.md) -- Domain terminology definitions
