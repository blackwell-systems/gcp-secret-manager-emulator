# GCP Secret Manager Emulator

[![Blackwell Systems](https://raw.githubusercontent.com/blackwell-systems/blackwell-docs-theme/main/badge-trademark.svg)](https://github.com/blackwell-systems)
[![Go Reference](https://pkg.go.dev/badge/github.com/blackwell-systems/gcp-secret-manager-emulator.svg)](https://pkg.go.dev/github.com/blackwell-systems/gcp-secret-manager-emulator)
[![Go Version](https://img.shields.io/badge/go-1.24+-blue.svg)](https://go.dev/)
[![Test Status](https://github.com/blackwell-systems/gcp-secret-manager-emulator/workflows/CI/badge.svg)](https://github.com/blackwell-systems/gcp-secret-manager-emulator/actions)
[![Version](https://img.shields.io/github/v/release/blackwell-systems/gcp-secret-manager-emulator)](https://github.com/blackwell-systems/gcp-secret-manager-emulator/releases)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-yellow?logo=buy-me-a-coffee&logoColor=white)](https://buymeacoffee.com/blackwellsystems)

> **IAM-enforced Secret Manager emulator** — Test secrets AND permissions locally, fail like production would.

A production-grade Secret Manager implementation with optional **pre-flight IAM enforcement**. Unlike standard emulators that allow everything, this can deny unauthorized requests using real IAM policies.

**Dual protocol support**: Native gRPC + REST/HTTP. No GCP credentials required.

## Quick Start

**Prerequisites:** Go 1.24+ or Docker

Get the emulator running in under 60 seconds. No GCP account or credentials needed.

**Option A: Docker (recommended -- no Go required)**
```bash
docker run -p 9090:9090 -p 8080:8080 ghcr.io/blackwell-systems/gcp-secret-manager-emulator-dual:latest
```

**Option B: Go install**
```bash
go install github.com/blackwell-systems/gcp-secret-manager-emulator/cmd/server-dual@latest
server-dual
```

Both options start the emulator with gRPC on `:9090` and REST on `:8080`.

**Verify it works:**
```bash
# Create a secret
curl -X POST "http://localhost:8080/v1/projects/my-project/secrets?secretId=my-secret" \
  -H "Content-Type: application/json" \
  -d '{"replication":{"automatic":{}}}'

# Add a value to it
curl -X POST "http://localhost:8080/v1/projects/my-project/secrets/my-secret:addVersion" \
  -H "Content-Type: application/json" \
  -d '{"payload":{"data":"'$(echo -n "hello-world" | base64)'"}}'

# Read it back
curl "http://localhost:8080/v1/projects/my-project/secrets/my-secret/versions/1:access"
```

**Used by** [Consensys web3signer](https://github.com/Consensys-Incorporated/web3signer), [Apereo CAS](https://github.com/apereo/cas) (11.4K stars), [Flipt](https://github.com/flipt-io/flipt) (4.9K) and [Camunda](https://github.com/camunda/camunda) (4.3K) in their test suites, and by [minisky](https://github.com/qamarudeenm/minisky), [dature](https://github.com/reagento/dature), [adorsys status-list-server](https://github.com/adorsys/status-list-server), [suve](https://github.com/mpyw/suve), [SeedStream](https://github.com/mferretti/SeedStream) and [dbadmin-mono](https://github.com/lagdo/dbadmin-mono) ([full list](#whos-using-this)).

---

## Why This Emulator Is Different

Most Secret Manager emulators skip authorization. This one can **enforce production-style IAM authorization policies** using the [IAM Emulator](https://github.com/blackwell-systems/gcp-iam-emulator) as a control plane.

| Approach | Example | When | Behavior |
|----------|---------|------|----------|
| Mock | Standard emulators | Never | Always allows |
| Observer | Post-execution analysis | After | Records what you used |
| **Control Plane** | **Blackwell (this)** | **Before** | **Denies unauthorized** |

Pre-flight enforcement catches permission bugs in development/CI, not production.

### The Hermetic Seal

GCP hermetic testing previously required either a live GCP project or vendor-specific mocks. Google's official emulators ignore authorization entirely — your tests pass locally because the emulator allows everything, then fail in production when IAM denies the request.

**The two bad options:**

1. **Fake Auth** - Emulator ignores permissions (fast, but catches zero IAM bugs)
2. **Staging Leak** - Call real GCP IAM API (hermetic seal broken, tests become flaky)

**With IAM enforcement enabled**, your tests:
- **Fail for the same authorization reasons production would** (`PermissionDenied` errors)
- **Run completely offline** (no network, no GCP credentials)
- **Execute deterministically** (0ms IAM propagation delay vs 1-60s in real GCP)

This is **true hermetic testing** - all dependencies sealed inside the boundary, no external leaks.

### Enforcement Modes

**Scope note:** IAM enforcement in this emulator is scoped for CI authorization testing. It validates authorization intent and high-risk permissions, not full GCP IAM semantic parity.

- **Off** (default) - No IAM checks, fast iteration
- **Permissive** - Enforce when IAM available, allow on connectivity errors (fail-open)
- **Strict** - Always enforce, deny on connectivity errors (fail-closed, CI-ready)

**The Security Paradox:**
> "A test that cannot fail due to a permission error is a test that has not fully validated the code's production readiness."

Use strict mode in CI to catch IAM bugs before deployment, not during Friday night incidents.

---

## Usage Modes

**Standalone** - Run independently for Secret Manager-only testing:
```bash
server-dual
# Single service, no IAM enforcement (mode=off)
```

**With IAM Enforcement** - Run standalone with IAM checks:
```bash
# Start IAM emulator first
cd ../gcp-iam-emulator && ./bin/server --config policy.yaml

# Start Secret Manager with enforcement
IAM_MODE=strict IAM_EMULATOR_HOST=localhost:8080 server-dual
# Now requires valid permissions for all operations
```

**Orchestrated Ecosystem** - Use with [GCP IAM Control Plane](https://github.com/blackwell-systems/gcp-iam-control-plane) for multi-service testing:
```bash
gcp-emulator start
# Secret Manager + KMS + IAM emulator
# Single policy file, unified authorization
```

**Choose standalone for simple workflows, IAM-enforced for production-like testing.**

---

## Features

### Core Functionality
- **Dual Protocol Support** - Native gRPC + REST/HTTP APIs (choose what fits your workflow)
- **SDK Compatible** - Drop-in replacement for official `cloud.google.com/go/secretmanager` (gRPC)
- **curl Friendly** - Full REST API with JSON, test from any language or terminal
- **Complete API** - 12 core methods implemented (all Secret Manager operations)
- **High Test Coverage** - 90.8% coverage with comprehensive integration tests

### IAM Enforcement (Optional)
- **Pre-Flight Authorization** - Checks permissions before data access
- **Deterministic Policy Evaluation** - Uses IAM Emulator control plane for decisions
- **Three Modes** - Off (default), Permissive (fail-open), Strict (fail-closed)
- **Production Semantics** - Same permission names as real GCP (`secretmanager.secrets.get`)
- **Fail Like Production** - Catch permission bugs in CI, not production

### Operations
- **No GCP Credentials** - Works entirely offline without authentication
- **Fast & Lightweight** - In-memory storage, starts in milliseconds
- **Docker Support** - Pre-built containers (gRPC-only, REST-only, or dual)
- **Thread-Safe** - Concurrent access with proper synchronization

## Supported Operations

### Secrets
- `CreateSecret` - Create new secrets with labels
- `GetSecret` - Retrieve secret metadata
- `UpdateSecret` - Modify secret metadata (labels, annotations)
- `ListSecrets` - List all secrets with pagination
- `DeleteSecret` - Remove secrets

### Secret Versions
- `AddSecretVersion` - Add new version with payload
- `GetSecretVersion` - Retrieve version metadata
- `AccessSecretVersion` - Retrieve version payload (respects version state)
- `ListSecretVersions` - List all versions with pagination and filtering
- `EnableSecretVersion` - Enable a disabled version
- `DisableSecretVersion` - Disable a version (prevents access)
- `DestroySecretVersion` - Permanently destroy a version (irreversible)

## Server Variants

> **Not sure which to pick?** Use `server-dual`. It does everything the others do.

| Variant | Protocols | Best For |
|---------|-----------|----------|
| `server-dual` | gRPC + REST | Most users -- works with SDKs and curl |
| `server` | gRPC only | Go/Python/Java SDK users who want minimal overhead |
| `server-rest` | REST/HTTP only | Shell scripts, curl, non-Go languages without gRPC |

### Install

```bash
# gRPC only (recommended for SDK users)
go install github.com/blackwell-systems/gcp-secret-manager-emulator/cmd/server@latest

# REST API only
go install github.com/blackwell-systems/gcp-secret-manager-emulator/cmd/server-rest@latest

# Both protocols
go install github.com/blackwell-systems/gcp-secret-manager-emulator/cmd/server-dual@latest
```

### Run Server

**gRPC server:**
```bash
# Start on default port 9090
server

# Custom port
server --port 8080
```

**REST server:**
```bash
# Start on default ports (gRPC: 9090, HTTP: 8080)
server-rest

# Custom ports
server-rest --grpc-port 9090 --http-port 8080
```

**Dual protocol server:**
```bash
# Start both protocols (gRPC: 9090, HTTP: 8080)
server-dual

# Custom ports
server-dual --grpc-port 9090 --http-port 8080
```

### Use with GCP SDKs

Point your existing GCP SDK code at the emulator instead of real GCP. No code changes needed beyond the connection setup.

> **Note:** Unlike some GCP emulators, this one does not currently support the `SECRETMANAGER_EMULATOR_HOST` environment variable for automatic SDK redirection. You need to configure the connection explicitly as shown below.

**Go:**
```go
ctx := context.Background()

// Connect to emulator instead of real GCP
conn, _ := grpc.NewClient(
    "localhost:9090",
    grpc.WithTransportCredentials(insecure.NewCredentials()),
)

client, _ := secretmanager.NewClient(ctx, option.WithGRPCConn(conn))
defer client.Close()

// Use client normally -- API is identical to real GCP
```

**Python:**
```python
from google.cloud import secretmanager
import grpc

channel = grpc.insecure_channel("localhost:9090")
client = secretmanager.SecretManagerServiceClient(
    transport=secretmanager.transports.SecretManagerServiceGrpcTransport(
        channel=channel
    )
)

# Use client normally
response = client.access_secret_version(
    name="projects/my-project/secrets/my-secret/versions/latest"
)
```

**Node.js:**
```javascript
const {SecretManagerServiceClient} = require('@google-cloud/secret-manager');

const client = new SecretManagerServiceClient({
  apiEndpoint: 'localhost:9090',  // Point at emulator
  // No credentials needed
});

const [version] = await client.accessSecretVersion({
  name: 'projects/my-project/secrets/my-secret/versions/latest',
});
```

### Use with REST API

**Start REST server:**
```bash
server-rest
# HTTP gateway listening at :8080
# Example: curl http://localhost:8080/v1/projects/test-project/secrets
```

**Create a secret:**
```bash
curl -X POST "http://localhost:8080/v1/projects/my-project/secrets?secretId=my-secret" \
  -H "Content-Type: application/json" \
  -d '{"replication":{"automatic":{}}}'
```

**Add a secret version:**
```bash
curl -X POST "http://localhost:8080/v1/projects/my-project/secrets/my-secret:addVersion" \
  -H "Content-Type: application/json" \
  -d '{"payload":{"data":"'$(echo -n "my-secret-data" | base64)'"}}'
```

**Access secret data:**
```bash
curl "http://localhost:8080/v1/projects/my-project/secrets/my-secret/versions/1:access"
```

**List secrets:**
```bash
curl "http://localhost:8080/v1/projects/my-project/secrets"
```

**Disable a version:**
```bash
curl -X POST "http://localhost:8080/v1/projects/my-project/secrets/my-secret/versions/1:disable"
```

**REST API matches GCP's official REST endpoints** - same paths, same JSON format, same behavior.

## Docker

### Build Docker Images

```bash
# Build all variants
make docker

# Or build individually
docker build --build-arg VARIANT=grpc -t emulator:grpc .  # gRPC only (default)
docker build --build-arg VARIANT=rest -t emulator:rest .  # REST only
docker build --build-arg VARIANT=dual -t emulator:dual .  # Both protocols
```

### Run Docker Containers

**gRPC only:**
```bash
docker run -p 9090:9090 gcp-secret-manager-emulator:grpc
```

**REST only:**
```bash
docker run -p 8080:8080 gcp-secret-manager-emulator:rest
# Access via: curl http://localhost:8080/v1/projects/test/secrets
```

**Dual protocol (both gRPC + REST):**
```bash
docker run -p 9090:9090 -p 8080:8080 gcp-secret-manager-emulator-dual:latest
# gRPC on :9090, REST on :8080
```

### In CI/CD

**GitHub Actions:**
```yaml
services:
  gcp-emulator:
    image: gcp-secret-manager-emulator-dual:latest
    ports:
      - 9090:9090
      - 8080:8080
```

**Docker Compose:**
```yaml
services:
  gcp-emulator:
    image: gcp-secret-manager-emulator-dual:latest
    ports:
      - "9090:9090"  # gRPC
      - "8080:8080"  # REST
    environment:
      - GCP_MOCK_LOG_LEVEL=debug
```

### Persistence (Optional)

By default the emulator keeps everything **in memory**, so secrets are lost when the
container stops. To keep secrets across restarts, set `GCP_MOCK_PERSIST=true` and mount
a volume at the fixed path **`/data`**. The emulator loads `/data/secrets.json` on startup
and writes it back atomically after every change (and a final flush on graceful shutdown).

```yaml
services:
  gcp-emulator:
    image: gcp-secret-manager-emulator-dual:latest
    ports:
      - "9090:9090"
      - "8080:8080"
    environment:
      - GCP_MOCK_PERSIST=true   # enable persistence
    volumes:
      - secret-data:/data       # secrets survive `docker compose down/up`

volumes:
  secret-data:
```

The same wiring is included (commented out, since persistence is opt-in) in
[`docker-compose.standalone.yml`](docker-compose.standalone.yml) — uncomment the lines to enable it.

> ⚠️ **Secrets are stored in plaintext JSON** on the mounted volume (the emulator does no
> encryption at rest). This is intended for local development and CI only — never point it
> at a volume holding real production secrets. See [SECURITY.md](SECURITY.md).

> Persistence is opt-in: leave `GCP_MOCK_PERSIST` unset to keep the default, zero-overhead
> in-memory behavior. Only secrets are persisted; IAM policies are not.

### Seeding initial secrets (Optional)

Set `GCP_MOCK_INIT_FILE` to a JSON file to pre-load secrets when the store starts **empty**.
This is the seed/fixtures pattern (like Postgres' `docker-entrypoint-initdb.d`): the file is
applied on a fresh store, but **ignored as soon as a persisted `secrets.json` has been loaded**,
so your runtime changes are never overwritten. With persistence off, the file is applied on every
start — handy for deterministic CI fixtures.

The init file is replayed through the normal create/add-version paths, so etags, create times and
checksums are generated exactly as for live requests.

```json
{
  "secrets": [
    {
      "project": "test-project",
      "id": "db-password",
      "value": "s3cr3t-value",
      "labels": { "env": "dev" },
      "annotations": { "team": "platform" }
    },
    {
      "project": "test-project",
      "id": "api-key",
      "versions": ["key-v1", "key-v2"]
    }
  ]
}
```

- `project` and `id` are required. Use `value` for a single version, or `versions` for several
  (the two are mutually exclusive). Values are UTF-8 strings.
- `labels` and `annotations` are attributes of the **secret**, not of individual versions
  (matching the GCP API), so they are set once regardless of how many versions you list.

Mount the file read-only and point the env var at it:

```yaml
services:
  gcp-emulator:
    image: gcp-secret-manager-emulator-dual:latest
    ports:
      - "9090:9090"
      - "8080:8080"
    environment:
      - GCP_MOCK_INIT_FILE=/init/init.json
    volumes:
      - ./init.json:/init/init.json:ro
```

A sample file is provided in [`examples/init.json`](examples/init.json).

**Interaction with persistence:**

| `GCP_MOCK_PERSIST` | `secrets.json` on disk | `GCP_MOCK_INIT_FILE` | Result |
|---|---|---|---|
| off | — | set | seed applied on every start |
| on | absent | set | seed applied, then persisted |
| on | present (even empty) | set | **seed ignored** — runtime state wins |

> ⚠️ The init file also contains **plaintext secrets** — keep it out of version control if it
> holds anything sensitive, and treat it as local/CI material only.

## Use Cases

- **Local Development** - Test GCP Secret Manager integration without cloud access
- **CI/CD Pipelines** - Fast integration tests without GCP credentials
- **Unit Testing** - Deterministic test environment
- **Demos & Prototyping** - Showcase GCP integrations offline
- **Cost Reduction** - Avoid GCP API charges during development

## IAM Integration

The Secret Manager emulator supports optional permission checks using the [GCP IAM Emulator](https://github.com/blackwell-systems/gcp-iam-emulator).

### Configuration

**Environment Variables:**

- `IAM_MODE` - Controls permission enforcement (default: `off`)
  - `off` - No permission checks (legacy behavior)
  - `permissive` - Check permissions, fail-open on connectivity errors
  - `strict` - Check permissions, fail-closed on connectivity errors (for CI)
- `IAM_EMULATOR_HOST` - IAM emulator address (default: `localhost:8080`)

### Usage

**Without IAM (default):**
```bash
server-dual
```

**With IAM (permissive mode):**
```bash
IAM_MODE=permissive IAM_EMULATOR_HOST=localhost:8080 server-dual
```

**With IAM (strict mode for CI):**
```bash
IAM_MODE=strict IAM_EMULATOR_HOST=localhost:8080 server-dual
```

### Principal Injection

Specify the calling principal for permission checks:

**gRPC:**
```go
ctx := metadata.AppendToOutgoingContext(ctx, "x-emulator-principal", "user:admin@example.com")
resp, err := client.CreateSecret(ctx, req)
```

**REST:**
```bash
curl -H "X-Emulator-Principal: user:admin@example.com" \
  -X POST "http://localhost:8080/v1/projects/my-project/secrets" \
  -H "Content-Type: application/json" \
  -d '{"secretId":"my-secret"}'
```

### Permissions

Secret Manager operations map to GCP IAM permissions:

| Operation | Permission | Resource |
|-----------|-----------|----------|
| CreateSecret | `secretmanager.secrets.create` | Parent project |
| GetSecret | `secretmanager.secrets.get` | Secret |
| UpdateSecret | `secretmanager.secrets.update` | Secret |
| DeleteSecret | `secretmanager.secrets.delete` | Secret |
| ListSecrets | `secretmanager.secrets.list` | Parent project |
| AddSecretVersion | `secretmanager.versions.add` | Secret |
| AccessSecretVersion | `secretmanager.versions.access` | Secret version |
| GetSecretVersion | `secretmanager.versions.get` | Secret version |
| ListSecretVersions | `secretmanager.versions.list` | Secret |
| EnableSecretVersion | `secretmanager.versions.enable` | Secret version |
| DisableSecretVersion | `secretmanager.versions.disable` | Secret version |
| DestroySecretVersion | `secretmanager.versions.destroy` | Secret version |

### Mode Differences

| Scenario | `off` | `permissive` | `strict` |
|----------|-------|--------------|----------|
| No IAM emulator | Allow | Allow | Deny |
| IAM unavailable | Allow | Allow | Deny |
| No principal | Allow | Deny | Deny |
| Permission denied | Allow | Deny | Deny |

**Use `off` for local dev, `permissive` for integration tests, `strict` for CI.**

---

### Why IAM Enforcement Uses Curated Permissions (On Purpose)

IAM enforcement in this emulator is deliberately scoped for **authorization testing**, not comprehensive permission modeling. The underlying IAM emulator checks a small set of built-in roles (primitives + Secret Manager + KMS) plus unlimited custom role definitions to catch the bugs that actually break production: missing permissions, wrong role assignments, and unauthorized destructive operations (delete, destroy, setIamPolicy). This curated-first approach catches 95% of real-world authorization bugs while maintaining hermetic execution (no GCP credentials required), deterministic behavior (0ms propagation delay vs 1-60s in real GCP), and zero maintenance burden from tracking GCP's evolving role catalog. If you need to test additional permissions, define them explicitly in the IAM emulator's `policy.yaml` as custom roles — this explicit approach is simpler, more reliable, and avoids the catalog staleness problem that plagues comprehensive IAM emulation. We optimize for **authorization failures that matter**, not theoretical IAM completeness.

---

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `GCP_MOCK_PORT` | `9090` | gRPC port (`server` only) |
| `GCP_MOCK_GRPC_PORT` | `9090` | gRPC port (`server-rest`, `server-dual`) |
| `GCP_MOCK_HTTP_PORT` | `8080` | HTTP port (`server-rest`, `server-dual`) |
| `GCP_MOCK_LOG_LEVEL` | `info` | Log level: debug, info, warn, error |
| `GCP_MOCK_PERSIST` | `off` | Persist secrets to `/data/secrets.json` across restarts (see [Persistence](#persistence-optional)) |
| `GCP_MOCK_INIT_FILE` | _(unset)_ | Seed secrets from a JSON file on a fresh store (see [Seeding](#seeding-initial-secrets-optional)) |
| `IAM_MODE` | `off` | IAM enforcement: off, permissive, strict |
| `IAM_EMULATOR_HOST` | `localhost:8080` | IAM emulator address |

### Command Line Flags

**gRPC server (`server`):**
```bash
server --help

Flags:
  --port int           Port to listen on (default 9090)
  --log-level string   Log level (default "info")
```

**REST and dual servers (`server-rest`, `server-dual`):**
```bash
server-dual --help

Flags:
  --grpc-port int      gRPC port to listen on (default 9090)
  --http-port int      HTTP port to listen on (default 8080)
  --log-level string   Log level (default "info")
```

## Documentation

📚 **[View Full Documentation](https://blackwell-systems.github.io/gcp-secret-manager-emulator/)**

- **[API Reference](docs/API-REFERENCE.md)** - Complete API documentation with examples
- **[Architecture Guide](docs/ARCHITECTURE.md)** - System design, components, and diagrams
- **[Roadmap](docs/ROADMAP.md)** - Planned features and future direction
- **[Changelog](docs/CHANGELOG.md)** - Version history and release notes
- **[Security Policy](SECURITY.md)** - Security guidelines and reporting
- **[Brand Guidelines](BRAND.md)** - Trademark and logo usage
- **[Maintainers](MAINTAINERS.md)** - Project maintainers and contact info

## Testing

```bash
# Run all tests
go test ./...

# With coverage
go test -cover ./...

# With race detector
go test -race ./...
```

## API Coverage

**Implemented (12 of 12 core methods):**
All Secret Manager operations are implemented.

**IAM methods (`SetIamPolicy`, `GetIamPolicy`, `TestIamPermissions`):**
- `SetIamPolicy` and `GetIamPolicy` keep a policy per resource in memory (not persisted), so SDK code that sets and reads policies runs unchanged. **These policies do not affect authorization.**
- `TestIamPermissions` asks the [IAM Emulator](https://github.com/blackwell-systems/gcp-iam-emulator) when enforcement is on, and grants every requested permission when it is off.

**To control who can do what, load policies into the IAM Emulator.** This emulator uses it as a centralized control plane instead of per-resource policy storage, and authorization is enforced pre-flight by its policy engine.

## Differences from Real GCP

**Intentional Simplifications:**
- Optional IAM enforcement (off by default, strict mode available for CI)
- Centralized policy evaluation (via IAM Emulator, not per-resource policies)
- In-memory storage by default; optional plaintext JSON persistence (no encryption at rest)
- No replication or regional constraints
- Simplified error responses (no retry-after headers)

**Perfect for:**
- Development and testing workflows
- CI/CD environments
- Local integration testing

**Not for:**
- Production use
- Security testing
- Performance benchmarking

## Project Status

Extracted from [vaultmux](https://github.com/blackwell-systems/vaultmux) where it powers GCP backend integration tests.

## Disclaimer

This project is not affiliated with, endorsed by, or sponsored by Google LLC or Google Cloud Platform. "Google Cloud", "Secret Manager", and related trademarks are property of Google LLC. This is an independent open-source implementation for testing and development purposes.

## Maintained By

Maintained by **Dayna Blackwell** — founder of Blackwell Systems, building reference infrastructure for cloud-native development.

[GitHub](https://github.com/blackwell-systems) · [LinkedIn](https://linkedin.com/in/dayna-blackwell) · [Blog](https://blog.blackwell-systems.com)

## Related Projects

- [**GCP IAM Control Plane**](https://github.com/blackwell-systems/gcp-iam-control-plane) - CLI to orchestrate the Local IAM Control Plane (this emulator + IAM + others)
- [GCP IAM Emulator](https://github.com/blackwell-systems/gcp-iam-emulator) - Policy engine (the brain) for IAM enforcement
- [GCP KMS Emulator](https://github.com/blackwell-systems/gcp-kms-emulator) - IAM-enforced KMS data plane
- [gcp-emulator-auth](https://github.com/blackwell-systems/gcp-emulator-auth) - Enforcement proxy library (the guard)

---

## Who's Using This?

Projects that run this emulator, each confirmed in the project's own repository (November 2026). The [Adopters page](https://blackwell-systems.github.io/gcp-secret-manager-emulator/#/ADOPTERS) links to the exact file in each one.

| Project | What it is | How it uses the emulator |
|---|---|---|
| [Consensys web3signer](https://github.com/Consensys-Incorporated/web3signer) | Ethereum validator signing service | GCP Secret Manager acceptance tests in CI, through Testcontainers |
| [Apereo CAS](https://github.com/apereo/cas) (11.4K stars) | Identity and single sign-on platform | CI tests for its GCP Secret Manager support |
| [Flipt](https://github.com/flipt-io/flipt) (4.9K stars) | Feature flag platform | Integration tests |
| [Camunda](https://github.com/camunda/camunda) (4.3K stars) | Process orchestration | End-to-end tests of its GCP secret store |
| [minisky](https://github.com/qamarudeenm/minisky) | Local GCP emulator | Its Secret Manager service |
| [dature](https://github.com/reagento/dature) | Type-safe configuration loader for Python | Integration tests, with the IAM emulator in strict mode |
| [Status List Server](https://github.com/adorsys/status-list-server) (adorsys) | Status list server for verifiable credentials | Rust integration tests |
| [suve](https://github.com/mpyw/suve) | CLI and TUI for cloud parameter and secret stores | Test and end-to-end environments |
| [SeedStream](https://github.com/mferretti/SeedStream) | Test data generator | Integration tests |
| [dbadmin-mono](https://github.com/lagdo/dbadmin-mono) | Database admin dashboard | Docker Compose secrets setup |

If you're using this Secret Manager emulator — in CI, locally, or in a test harness — I'd love to hear how you're using it.

- **What secret management bugs did you catch?** (unauthorized access, missing version permissions, replication issues)
- **Are you using IAM enforcement?** (integrated with gcp-iam-emulator, or running in permissive mode)
- **Which API are you using?** (gRPC, REST, or both)
- **What's still friction?** (missing methods, IAM integration complexity, performance issues)

Open an issue, start a discussion, or reach out directly:

📬 dayna@blackwell-systems.com

This helps shape the roadmap and ensures the project stays aligned with real-world needs.

---

## Trademarks

**Blackwell Systems™** and the **Blackwell Systems logo** are trademarks of Dayna Blackwell. You may use the name "Blackwell Systems" to refer to this project, but you may not use the name or logo in a way that suggests endorsement or official affiliation without prior written permission. See [BRAND.md](BRAND.md) for usage guidelines.

## License

Apache License 2.0 - See [LICENSE](LICENSE) for details.
