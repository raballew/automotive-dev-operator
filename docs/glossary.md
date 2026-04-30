# Glossary

This page defines terms used throughout the automotive-dev-operator documentation.

## A

**AIB (Automotive Image Builder)**
: The [automotive-image-builder](https://github.com/centos-automotive-suite/automotive-image-builder) tool that creates automotive OS images. It is invoked inside Tekton task containers during builds. The operator uses AIB as the underlying build engine.

**Architecture**
: The CPU instruction set architecture for the target image. Supported values are `amd64` (x86_64) and `arm64` (aarch64).

## B

**bootc**
: A system for deploying and updating Linux systems using OCI container images. Bootc containers are standard OCI images that contain a complete operating system and can be deployed with `bootc switch` and updated with `bootc upgrade`. See [bootc documentation](https://containers.github.io/bootc/).

**Build API**
: The REST API server (`cmd/build-api/`) deployed within the operator namespace. It serves as the backend for the caib CLI, handling build creation, log streaming, artifact downloads, and authentication.

**Build Mode**
: The method used to create an image. Supported modes are:
  - `bootc`: Produces an OCI container image with OTA update capability (recommended for production).
  - `image`: Produces an ostree-based disk image (development use).
  - `package`: Produces a package-based disk image (development use).
  - `disk`: Creates a disk image from an existing bootc container.

## C

**caib**
: The command-line tool (Cloud Automotive Image Builder) for interacting with the Build API. Provides commands for creating, monitoring, and downloading builds without writing YAML.

**CatalogImage**
: A custom resource that represents an image in the software catalog, enabling image publishing with audit logging and circuit breaker protection.

**ContainerBuild**
: A custom resource for container build operations within the operator.

**Controller Manager**
: The main operator process (`cmd/main.go`) that runs all controllers using the controller-runtime framework.

**controller-runtime**
: The Go library used to build Kubernetes controllers. Part of the Kubernetes SIG project. Provides the reconciliation loop pattern used by all controllers in the operator.

**CR (Custom Resource)**
: An extension of the Kubernetes API that represents a particular kind of object. The operator introduces ImageBuild, Image, and OperatorConfig as custom resources.

**CRD (Custom Resource Definition)**
: The Kubernetes API object that defines a custom resource type. CRDs for this operator are generated from Go types in `api/v1alpha1/` using controller-gen.

## D

**Distro (Distribution)**
: The Linux distribution to build for. The primary supported distribution is `autosd` (CentOS Automotive SIG Distribution).

## I

**Image**
: A custom resource (`automotive.sdv.cloud.redhat.com/v1alpha1/Image`) that represents a built image with location metadata, including registry URL, digest, architecture, and format.

**ImageBuild**
: The primary custom resource (`automotive.sdv.cloud.redhat.com/v1alpha1/ImageBuild`) that defines and triggers an automotive OS image build. When created, the operator provisions Tekton pipelines to execute the build.

**ImageReseal**
: A custom resource for managing TPM-based image resealing operations for secure boot workflows.

**Init Secrets**
: An init container (`cmd/init-secrets/`) that runs before the Build API server starts, setting up OAuth secrets for OpenShift deployments.

## J

**Jumpstarter**
: An open-source tool for remote hardware management and testing. The operator integrates with Jumpstarter to flash built images directly onto target hardware boards. See [jumpstarter.dev](https://jumpstarter.dev/).

## K

**Kubebuilder**
: The framework used to scaffold and build this Kubernetes operator. Provides code generation tools for CRDs, controllers, and webhooks.

## O

**OCI (Open Container Initiative)**
: The industry standard for container image formats and registries. Built images are stored as OCI artifacts in container registries.

**OLM (Operator Lifecycle Manager)**
: The Kubernetes component that manages the lifecycle of operators. The automotive-dev-operator is distributed via OLM bundles and can be installed through OperatorHub.

**OperatorConfig**
: A cluster-wide singleton custom resource (`automotive.sdv.cloud.redhat.com/v1alpha1/OperatorConfig`) that configures operator behavior, including which components are deployed, default images, timeouts, and integrations.

**OperatorHub**
: The marketplace in the OpenShift Console for discovering and installing operators. The automotive-dev-operator can be installed from OperatorHub.

**osbuild**
: The low-level build system used by AIB to compose OS images. It handles RPM installation, filesystem layout, and image format conversion.

**OTLP (OpenTelemetry Protocol)**
: The protocol used to export distributed tracing data from the operator to an OpenTelemetry collector. Tracing is configured via the OperatorConfig `tracing` section.

## P

**PipelineRun**
: A Tekton resource that represents a single execution of a Pipeline. Each ImageBuild creates a PipelineRun containing build, push, and optionally flash tasks.

**PVC (PersistentVolumeClaim)**
: A Kubernetes storage resource. The operator creates PVCs as build workspaces where AIB writes intermediate and final build artifacts.

## R

**RBAC (Role-Based Access Control)**
: Kubernetes authorization mechanism. The operator configures RBAC roles for build service accounts, API server access, and registry operations.

## T

**Target**
: The target hardware platform for the build. Examples include `qemu` (for virtual machines), platform-specific targets like `j784s4evm`, and cloud targets like `aws`.

**TaskRun**
: A Tekton resource that represents a single execution of a Task. PipelineRuns contain one or more TaskRuns.

**Tekton**
: A cloud-native CI/CD framework for Kubernetes. The operator uses Tekton (installed via the OpenShift Pipelines Operator) to execute build workflows as PipelineRuns and TaskRuns.

**TPM (Trusted Platform Module)**
: A hardware security module used for secure boot. The operator supports TPM-based image sealing through the `reseal`, `prepare-reseal`, `extract-for-signing`, and `inject-signed` commands.

**TTL (Time to Live)**
: The duration after which a completed build expires and its resources (PipelineRuns, PVCs, registry images) are cleaned up. Configurable per-build or via the OperatorConfig default.

## W

**Workspace**
: A custom resource that represents a developer workspace with persistent storage, build cache, and a toolchain container for interactive development.
