# Introduction

The CentOS Automotive Suite Operator (automotive-dev-operator) is a Kubernetes operator for building automotive OS images on OpenShift. It provides a cloud-native way to create automotive OS images using the [automotive-image-builder (AIB)](https://github.com/centos-automotive-suite/automotive-image-builder) project, with support for both traditional AIB manifests and modern bootc container builds.

## What It Does

The operator automates the process of building, exporting, and managing automotive OS images. Instead of manually running image builds on local machines, teams define builds declaratively as Kubernetes custom resources and let the operator handle execution through Tekton pipelines.

Key capabilities:

- **Declarative Image Builds**: Define build configurations as Kubernetes custom resources (ImageBuild) and let the operator handle execution.
- **Multiple Build Modes**: Support for bootc container builds (production, OTA-updatable) and traditional AIB manifests (development, standalone disk images).
- **CLI Tool (caib)**: Command-line interface for creating, monitoring, and downloading builds without writing YAML.
- **Artifact Management**: Push built images to OCI registries, download disk images locally, or push to the OpenShift internal registry.
- **Hardware Flashing**: Integrate with Jumpstarter to flash built images directly onto target hardware.
- **Observability**: Distributed tracing and structured logging for build pipeline visibility.

## Core Concepts

### Custom Resources

The operator introduces three primary custom resources into your OpenShift cluster, along with four additional resources for container builds, image resealing, catalog publishing, and workspaces.

**ImageBuild** is the primary resource. It represents a single automotive OS image build job. When you create an ImageBuild, the operator provisions a Tekton PipelineRun that executes the build, handles artifact export, and optionally flashes the result to hardware. An ImageBuild progresses through phases: Pending, Uploading, Building, Pushing, Flashing, and finally Completed or Failed.

**Image** represents a built image with location metadata. After a successful build, an Image resource is created that records where the built artifact is stored (container registry URL, digest), its architecture, format, and provenance information linking back to the source ImageBuild.

**OperatorConfig** is a cluster-wide singleton that configures the operator's behavior. It controls which optional components are deployed (OS builds, Build API), sets default container images, configures build timeouts, storage classes, Jumpstarter integration, monitoring, and tracing.

The operator also manages **ContainerBuild** (standalone container image builds), **ImageReseal** (TPM-based image resealing), **CatalogImage** (catalog publishing), and **Workspace** (persistent build workspaces) resources. See [Architecture](architecture.md) for details on all resource types.

### Build Types

The operator supports two primary build approaches:

**Bootc Builds** (`mode: bootc`) produce OCI container images that can be deployed and updated using `bootc switch` and `bootc upgrade`. This is the recommended approach for production systems because it provides over-the-air (OTA) update capability. Bootc builds can optionally also produce a disk image for initial provisioning.

**Development Builds** (`mode: image` or `mode: package`) produce standalone disk images (qcow2, raw, simg) using traditional ostree-based or package-based build modes. These are intended for development and testing workflows where OTA updates are not required.

## Architecture Overview

```text
                                    +------------------+
                                    |   caib CLI       |
                                    |   (user tool)    |
                                    +--------+---------+
                                             |
                                        REST API
                                             |
                                    +--------v---------+
                                    |   Build API      |
                                    |   (in-cluster)   |
                                    +--------+---------+
                                             |
                                    creates ImageBuild CR
                                             |
                 +---------------------------v---------------------------+
                 |                  Controller Manager                   |
                 |  +---------------+  +-----------+  +---------------+ |
                 |  | ImageBuild    |  | Image     |  | OperatorConfig| |
                 |  | Controller    |  | Controller|  | Controller    | |
                 |  +-------+-------+  +-----------+  +---------------+ |
                 +----------|----------------------------------------+
                            |
                   creates PipelineRun
                            |
                 +----------v-----------+
                 |   Tekton Pipelines   |
                 |   (build execution)  |
                 +-----------+----------+
                             |
                  +----------+----------+
                  |                     |
         +-------v-------+    +--------v--------+
         | Container      |    | Disk Image      |
         | Registry (OCI) |    | (qcow2/raw/...) |
         +----------------+    +-----------------+
```

The caib CLI sends build requests to the Build API server running in the cluster. The Build API creates ImageBuild custom resources. The Controller Manager watches for ImageBuild CRs and creates Tekton PipelineRuns to execute builds. Build artifacts are exported to container registries or made available for download.

## Components

- **Controller Manager** (`cmd/main.go`): The main operator process. Runs the ImageBuild, Image, OperatorConfig, ContainerBuild, ImageReseal, CatalogImage, and Workspace controllers.
- **Build API** (`cmd/build-api/`, `internal/buildapi/`): A REST API server deployed as part of the operator. Handles build creation, log streaming, artifact downloads, and authentication. Protected by an OAuth proxy on OpenShift.
- **caib CLI** (`cmd/caib/`): A command-line tool that talks to the Build API. Provides commands for building, monitoring, downloading, and managing images.
- **Init Secrets** (`cmd/init-secrets/`): An init container that sets up OAuth secrets for the Build API deployment on OpenShift.

## Next Steps

- [Getting Started](getting-started.md) -- Install the operator and run your first build
- [User Guide](user-guide.md) -- Learn how to use the caib CLI for common workflows
- [Architecture](architecture.md) -- Deep dive into components and CRD fields
