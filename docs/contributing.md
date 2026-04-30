# Contributing

This guide covers setting up a development environment for the automotive-dev-operator, building, testing, and submitting changes.

## Prerequisites

- Go 1.22.0+
- Podman (preferred) or Docker
- OpenShift CLI (`oc`) or kubectl
- Operator SDK v1.42.0+ (for bundle and OLM development)
- Access to an OpenShift 4.17+ cluster with the Pipelines Operator installed

## Repository Setup

Clone the repository:

```sh
git clone https://github.com/centos-automotive-suite/automotive-dev-operator.git
cd automotive-dev-operator
```

Install CRDs on your cluster:

```sh
make install
```

## Building

```sh
# Build all binaries (manager and init-secrets)
make build

# Build the caib CLI
make build-caib

# Build the API server
make build-api-server

# Build container images
make docker-build

# Build and push container images
make docker-build docker-push IMG=<registry>/automotive-dev-operator:tag
```

The container tool defaults to `podman`. Override with `CONTAINER_TOOL=docker` if needed.

## Running Locally

Run the controller manager locally against an existing cluster:

```sh
go run ./cmd/main.go
```

Run the Build API server locally:

```sh
go run ./cmd/build-api/ --kubeconfig-path ~/.kube/config
```

Make API requests:

```sh
export BEARER=$(oc whoami -t)
curl -H "Authorization: Bearer $BEARER" http://localhost:8080/v1/builds
```

## Testing

```sh
# Run unit tests with coverage
make test

# Run end-to-end tests
go test ./test/e2e/ -v -ginkgo.v

# Run linter
make lint

# Run linter with auto-fix
make lint-fix
```

## Code Generation

After modifying types in `api/v1alpha1/`:

```sh
# Generate DeepCopy methods
make generate

# Generate CRDs, RBAC manifests, and webhooks
make manifests
```

Always run both commands after API type changes and commit the generated files.

## Deploying for Testing

### OLM Catalog (Preferred)

The deploy-catalog script builds images, creates the OLM catalog, and installs the operator:

```sh
./hack/deploy-catalog.sh -y
```

To uninstall:

```sh
./hack/deploy-catalog.sh uninstall -y
```

To build images only (no cluster changes):

```sh
./hack/deploy-catalog.sh build
```

### Manual Deployment

```sh
make install
make deploy IMG=<registry>/automotive-dev-operator:tag
```

To undeploy:

```sh
make undeploy
```

## Managed Tekton Resources

The operator manages Tekton Task and Pipeline definitions deployed via OperatorConfig. By default, manual edits to these resources are overwritten on the next reconciliation.

To temporarily disable operator management of a specific resource (for testing changes):

```sh
# Mark a task as unmanaged
kubectl annotate task build-automotive-image \
  automotive.sdv.cloud.redhat.com/unmanaged=true \
  -n automotive-dev-operator-system

# Edit the task freely
kubectl edit task build-automotive-image -n automotive-dev-operator-system

# Remove the annotation to resume operator management
kubectl annotate task build-automotive-image \
  automotive.sdv.cloud.redhat.com/unmanaged- \
  -n automotive-dev-operator-system
```

This works for both Tasks and Pipelines.

## Coding Guidelines

- Follow Go best practices and formatting (`make lint`).
- Add failing tests before starting implementation (red-green-refactor cycle).
- Keep functions small with a single responsibility.
- Use meaningful, self-documenting names for identifiers.
- Handle errors explicitly with idiomatic `if err != nil` patterns.
- Wrap errors with `fmt.Errorf` using `%w` to preserve the error chain.
- Avoid comments that restate what the code does; code should be self-explanatory.
- Do not use non-UTF-8 symbols; prefer textual representations.

## Make Targets

Run `make help` to see all available targets. Key targets:

| Target | Description |
|--------|-------------|
| `make build` | Build manager and init-secrets binaries |
| `make build-caib` | Build the caib CLI |
| `make build-api-server` | Build the API server |
| `make test` | Run unit tests with coverage |
| `make lint` | Run golangci-lint |
| `make lint-fix` | Run linter with auto-fix |
| `make generate` | Generate DeepCopy methods |
| `make manifests` | Generate CRDs, RBAC, webhooks |
| `make install` | Install CRDs on cluster |
| `make deploy` | Deploy operator to cluster |
| `make undeploy` | Remove operator from cluster |
| `make docker-build` | Build container images |
| `make docker-push` | Push container images |
| `make bundle` | Generate OLM bundle |

## Pull Request Process

1. Fork the repository and create a feature branch.
2. Make your changes following the coding guidelines.
3. Add tests for new functionality.
4. Run the full test suite: `make test && make lint`.
5. Run code generation if API types changed: `make generate manifests`.
6. Submit a pull request with a clear description of the changes.

## Related Documentation

- [Architecture](architecture.md) -- Component internals and CRD reference
- [Release Process](releasing.md) -- How releases are created
- [Architecture Decision Records](adr/0001-use-architecture-decision-records.md) -- Documented architectural decisions
