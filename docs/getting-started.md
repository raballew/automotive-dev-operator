# Getting Started

This guide walks you through installing the CentOS Automotive Suite Operator on an OpenShift cluster, configuring it, and running your first automotive OS image build.

## Prerequisites

**For OpenShift Installation (Recommended):**

- OpenShift 4.17+ cluster
- OpenShift Pipelines Operator (Tekton) installed from OperatorHub
- Cluster admin permissions (for initial installation)

**For Development:**

- Go 1.22.0+
- Podman or Docker
- OpenShift CLI (`oc`) or kubectl
- Operator SDK v1.42.0+ (for development)

## Installation

### Option 1: OpenShift OperatorHub (Recommended)

The simplest way to install on OpenShift:

1. Open the OpenShift Console.
2. Navigate to **Operators** > **OperatorHub**.
3. Search for "CentOS Automotive Suite".
4. Click **Install** and follow the prompts.

After installation, create an OperatorConfig to enable components:

```sh
oc apply -f config/samples/automotive_v1_operatorconfig.yaml
```

### Option 2: OLM Bundle (Local Testing)

For local development and testing with the OLM catalog:

```sh
./hack/deploy-catalog.sh -y
```

This script builds container images, creates the OLM catalog, and installs the operator. Then configure the operator:

```sh
oc apply -f config/samples/automotive_v1_operatorconfig.yaml
```

### Option 3: Manual Deployment

Build and push the operator image:

```sh
make docker-build docker-push IMG=<registry>/automotive-dev-operator:tag
```

Install CRDs and deploy the operator:

```sh
make install
make deploy IMG=<registry>/automotive-dev-operator:tag
```

Configure the operator:

```sh
oc apply -f config/samples/automotive_v1_operatorconfig.yaml
```

## Configuring the Operator

The OperatorConfig custom resource controls operator behavior. A minimal configuration that enables OS builds:

```yaml
apiVersion: automotive.sdv.cloud.redhat.com/v1alpha1
kind: OperatorConfig
metadata:
  name: config
  namespace: automotive-dev-operator-system
spec:
  osBuilds:
    enabled: true
```

Key configuration sections:

| Section | Purpose |
|---------|---------|
| `osBuilds` | Enable/disable OS builds, set storage classes, timeouts, node selectors |
| `buildAPI` | Configure upload size limits, token expiry, authentication |
| `images` | Override default container images (AIB, yq helper, OAuth proxy) |
| `jumpstarter` | Configure Jumpstarter integration for hardware flashing |
| `workspaces` | Configure developer workspaces (toolchain image, PVC sizes) |
| `monitoring` | Enable Prometheus ServiceMonitor for metrics scraping |
| `tracing` | Enable OpenTelemetry distributed tracing |

See [Architecture](architecture.md) for a complete field reference.

## Your First Build

### Creating an ImageBuild

Create a file named `my-first-build.yaml`:

```yaml
apiVersion: automotive.sdv.cloud.redhat.com/v1alpha1
kind: ImageBuild
metadata:
  name: my-first-build
spec:
  architecture: amd64
  aib:
    distro: autosd
    target: qemu
    mode: image
    manifest: |
      name: my-first-image

      content:
        rpms:
          - openssh-server
        systemd:
          enabled_services:
            - sshd.service

      image:
        image_size: 8 GiB

      auth:
        root_password: $6$xoLqEUz0cGGJRx01$H3H/bFm0myJPULNMtbSsOFd/2BnHqHkMD92Sfxd.EKM9hXTWSmELG8cf205l6dktomuTcgKGGtGDgtvHVXSWU.
        sshd_config:
          PermitRootLogin: true
          PasswordAuthentication: true
    manifestFileName: "my-first-image.aib.yml"
  export:
    format: qcow2
    compression: gzip
```

Apply the resource:

```sh
oc apply -f my-first-build.yaml
```

### Monitoring the Build

Watch the build progress:

```sh
oc get imagebuild my-first-build -w
```

The build progresses through these phases:

1. **Pending** -- Build is queued
2. **Uploading** -- (if input files are needed) Waiting for file uploads
3. **Building** -- AIB is building the image
4. **Pushing** -- (if registry export is configured) Pushing to registry
5. **Completed** -- Build finished successfully

View build logs:

```sh
oc logs -f -l automotive.sdv.cloud.redhat.com/imagebuild-name=my-first-build
```

### Using the caib CLI

Alternatively, use the caib CLI for a streamlined experience:

```sh
# Build from source
make build-caib

# Set the API endpoint
export CAIB_SERVER=https://your-build-api-route.example

# Build and follow logs
bin/caib image build-dev my-manifest.aib.yml \
  --arch amd64 \
  --mode image \
  --format qcow2 \
  -o ./output/disk.qcow2 \
  --follow
```

See the [User Guide](user-guide.md) for detailed CLI usage.

## Uninstalling

### OperatorHub Installation

1. In the OpenShift Console, go to **Operators** > **Installed Operators**.
2. Find "CentOS Automotive Suite" and click the options menu.
3. Select **Uninstall Operator**.

### OLM Bundle Installation

```sh
./hack/deploy-catalog.sh uninstall -y
```

### Manual Deployment

```sh
oc delete -k config/samples/
make undeploy
make uninstall
```

## Next Steps

- [User Guide](user-guide.md) -- Detailed CLI usage and build workflows
- [Architecture](architecture.md) -- Component internals and CRD field reference
- [Contributing](contributing.md) -- Set up a development environment
