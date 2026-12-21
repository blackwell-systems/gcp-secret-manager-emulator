# Architecture

> **Audience:** This document is for contributors and maintainers.
> If you just want to use the emulator, see the [README](../README.md)
> and [API Reference](API-REFERENCE.md).

This document describes the architecture and design decisions of the GCP Secret Manager Emulator.

## Overview

The GCP Secret Manager Emulator implements the Google Cloud Secret Manager v1 API via **dual protocol support**: native gRPC and REST/HTTP. It provides a complete implementation of core secret management operations without requiring GCP credentials or network connectivity.

**Design Principles:**
- **Dual Protocol** - Both gRPC (SDK compatible) and REST/HTTP (curl friendly)
- **Standard Compliance** - Implements official Secret Manager API (gRPC and REST)
- **Zero Dependencies** - Completely standalone, no cloud dependencies
- **Thread Safety** - All operations protected by RWMutex for concurrent access
- **In-Memory Storage** - Fast execution with deterministic behavior
- **Testing Focus** - Optimized for local development and CI/CD workflows

## System Architecture

### Dual Protocol Architecture

The emulator supports three deployment modes:

**1. gRPC-only (`server`)** - Lightweight, SDK-compatible
**2. REST-only (`server-rest`)** - HTTP gateway with internal gRPC backend
**3. Dual-protocol (`server-dual`)** - Both protocols exposed simultaneously

```mermaid
graph TB
    subgraph ClientApps["Client Applications"]
        A["Go SDK<br/>cloud.google.com/go/secretmanager"]
        B["Python SDK<br/>google-cloud-secret-manager"]
        C["curl / Scripts<br/>Any HTTP Client"]
        D["CI/CD Tests"]
    end

    subgraph EmulatorDual["Emulator (Dual Mode)"]
        E["gRPC Server<br/>Port 9090"]
        F["HTTP Gateway<br/>Port 8080"]
        G["Server Implementation<br/>SecretManagerServiceServer"]
        H["Storage Layer<br/>Thread-Safe In-Memory"]
    end

    subgraph DataStorage["Data Storage"]
        I[("Secrets Map<br/>sync.RWMutex")]
        J["Secret Metadata<br/>Name, Labels, CreateTime"]
        K["Secret Versions<br/>Version ID, Payload, State"]
    end

    A -->|gRPC| E
    B -->|gRPC| E
    C -->|HTTP/JSON| F
    D -->|gRPC or HTTP| E
    D -->|HTTP/JSON| F
    
    F -->|gRPC Client| E
    E --> G
    G --> H
    H --> I
    I --> J
    I --> K

    classDef serverClass fill:#1a472a,stroke:#2ea043,stroke-width:2px
    classDef gatewayClass fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px
    classDef storageClass fill:#1f2937,stroke:#6b7280,stroke-width:2px
    class E serverClass
    class G serverClass
    class H serverClass
    class F gatewayClass
    class I storageClass
```

## Component Architecture

### Server Layer

The server layer implements the `SecretManagerServiceServer` interface from the official GCP protobuf definitions.

```mermaid
classDiagram
    class SecretManagerServiceServer {
        <<interface>>
        +CreateSecret(CreateSecretRequest) Secret
        +GetSecret(GetSecretRequest) Secret
        +ListSecrets(ListSecretsRequest) ListSecretsResponse
        +DeleteSecret(DeleteSecretRequest) Empty
        +AddSecretVersion(AddSecretVersionRequest) SecretVersion
        +GetSecretVersion(GetSecretVersionRequest) SecretVersion
        +AccessSecretVersion(AccessSecretVersionRequest) AccessSecretVersionResponse
    }

    class Server {
        -storage Storage
        +NewServer() Server
        +CreateSecret() ✓
        +GetSecret() ✓
        +ListSecrets() ✓
        +DeleteSecret() ✓
        +AddSecretVersion() ✓
        +GetSecretVersion() ✓
        +AccessSecretVersion() ✓
        +ListSecretVersions() ✓
        +EnableSecretVersion() ✓
        +DisableSecretVersion() ✓
        +UpdateSecret() ✓
        +DestroySecretVersion() ✓
    }

    class Storage {
        -mu sync.RWMutex
        -secrets map[string]*StoredSecret
        +CreateSecret() Secret
        +GetSecret() Secret
        +ListSecrets() []Secret
        +DeleteSecret() error
        +AddSecretVersion() SecretVersion
        +AccessSecretVersion() AccessSecretVersionResponse
    }

    SecretManagerServiceServer <|.. Server : implements
    Server --> Storage : uses

    classDef serverClass fill:#1a472a,stroke:#2ea043,stroke-width:2px
    class Server serverClass
    class Storage serverClass
```

### REST Gateway Layer

The REST gateway (`internal/gateway`) provides HTTP/JSON access to the gRPC server.

**Architecture:**
- **HTTP Router:** Parses GCP REST API paths (`/v1/projects/{project}/secrets/...`)
- **gRPC Client:** Internal gRPC client connects to the gRPC server
- **JSON Marshaling:** Converts between JSON (HTTP) and Protobuf (gRPC)
- **Path Mapping:** Maps REST URLs to gRPC method calls

**Key Features:**
- Matches GCP's official REST endpoint format
- Base64 encoding for secret payloads
- Proper HTTP status codes (200, 201, 404, etc.)
- `/health` endpoint for readiness checks

**Implementation:**
```go
// Gateway creates internal gRPC connection
gateway := gateway.NewServer("localhost:9090")

// Routes HTTP requests to gRPC methods
POST   /v1/projects/{p}/secrets/{s}:addVersion
  → grpcClient.AddSecretVersion(...)

GET    /v1/projects/{p}/secrets/{s}/versions/{v}:access
  → grpcClient.AccessSecretVersion(...)
```

### Storage Layer

The storage layer maintains in-memory state with thread-safe access.

```mermaid
classDiagram
    class Storage {
        -mu sync.RWMutex
        -secrets map[string]*StoredSecret
        +CreateSecret()
        +GetSecret()
        +ListSecrets()
        +DeleteSecret()
        +AddSecretVersion()
        +AccessSecretVersion()
        +Clear()
        +SecretCount()
    }

    class StoredSecret {
        +Name string
        +CreateTime Timestamp
        +Labels map[string]string
        +Annotations map[string]string
        +Replication Replication
        +Versions map[string]*StoredVersion
        +NextVersion int64
    }

    class StoredVersion {
        +Name string
        +CreateTime Timestamp
        +State SecretVersion_State
        +Payload []byte
    }

    Storage --> StoredSecret : manages
    StoredSecret --> StoredVersion : contains

    classDef primaryClass fill:#1a472a,stroke:#2ea043,stroke-width:2px
    classDef dataClass fill:#1f2937,stroke:#6b7280,stroke-width:2px
    class Storage primaryClass
    class StoredSecret dataClass
    class StoredVersion dataClass
```

## Request Flow

### Create Secret with Version

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant St as Storage
    participant M as Secrets Map

    C->>+S: CreateSecret(parent, secretId)
    S->>S: Validate request
    S->>+St: CreateSecret(parent, secretId, metadata)
    St->>St: Lock mutex (write)
    St->>M: Check if exists
    alt Secret exists
        St-->>S: AlreadyExists error
        S-->>C: AlreadyExists error
    else Secret doesn't exist
        St->>M: Store secret metadata
        St->>St: Unlock mutex
        St-->>-S: Secret metadata
        S-->>-C: Secret metadata
    end

    C->>+S: AddSecretVersion(secretName, payload)
    S->>S: Validate request
    S->>+St: AddSecretVersion(secretName, payload)
    St->>St: Lock mutex (write)
    St->>M: Get secret
    alt Secret not found
        St-->>S: NotFound error
        S-->>C: NotFound error
    else Secret found
        St->>M: Generate version ID
        St->>M: Store version with payload
        St->>St: Unlock mutex
        St-->>-S: SecretVersion metadata
        S-->>-C: SecretVersion metadata
    end
```

### Access Secret Version

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant St as Storage
    participant M as Secrets Map

    C->>+S: AccessSecretVersion(versionName="latest")
    S->>S: Validate request
    S->>+St: AccessSecretVersion(versionName)
    St->>St: Lock mutex (read)
    St->>St: Parse resource name
    St->>M: Get secret
    alt Secret not found
        St-->>S: NotFound error
        S-->>C: NotFound error
    else Version is "latest"
        St->>M: Find highest ENABLED version
        alt No enabled versions
            St-->>S: NotFound error
            S-->>C: NotFound error
        else Enabled version found
            St->>M: Get version payload
            St->>St: Unlock mutex
            St-->>-S: Payload + metadata
            S-->>-C: Payload + metadata
        end
    end
```

## Thread Safety Model

The emulator uses `sync.RWMutex` to protect concurrent access to the secrets map:

```mermaid
stateDiagram-v2
    [*] --> Unlocked

    Unlocked --> ReadLocked : RLock()
    Unlocked --> WriteLocked : Lock()

    ReadLocked --> Unlocked : RUnlock()
    ReadLocked --> ReadLocked : RLock() (multiple readers)

    WriteLocked --> Unlocked : Unlock()

    note right of ReadLocked
        Multiple concurrent readers allowed
        Operations: Get, List, Access
    end note

    note right of WriteLocked
        Exclusive access (single writer)
        Operations: Create, Delete, AddVersion
    end note
```

**Locking Strategy:**
- **Read Operations** (`RLock`): `GetSecret`, `ListSecrets`, `AccessSecretVersion`, `GetSecretVersion`
- **Write Operations** (`Lock`): `CreateSecret`, `DeleteSecret`, `AddSecretVersion`
- **Lock Scope**: Entire operation duration to ensure consistency
- **No Deadlocks**: Lock ordering is deterministic (storage lock only)

## API Coverage

### Implemented Methods

| Method | Status | Purpose | Usage in vaultmux |
|--------|--------|---------|-------------------|
| `CreateSecret` | + Implemented | Create secret metadata | Yes - CreateItem |
| `GetSecret` | + Implemented | Get secret metadata | Yes - metadata retrieval |
| `ListSecrets` | + Implemented | List secrets with pagination | Yes - Init check |
| `DeleteSecret` | + Implemented | Delete secret and versions | Yes - DeleteItem |
| `AddSecretVersion` | + Implemented | Add version with payload | Yes - CreateItem |
| `GetSecretVersion` | + Implemented | Get version metadata | No |
| `AccessSecretVersion` | + Implemented | Get version payload | Yes - GetItem |
| `UpdateSecret` | + Implemented | Modify secret metadata | No |
| `ListSecretVersions` | + Implemented | List versions with filtering | No |
| `EnableSecretVersion` | + Implemented | Re-enable disabled version | No |
| `DisableSecretVersion` | + Implemented | Disable version (soft-delete) | No |
| `DestroySecretVersion` | + Implemented | Permanently destroy version | No |

### Unimplemented Methods

| Method | Status | Reason |
|--------|--------|--------|
| IAM methods | ~ Partial | `SetIamPolicy`/`GetIamPolicy` keep an in-memory policy per resource that does not affect authorization; `TestIamPermissions` and all enforcement use the centralized IAM Emulator |

**Coverage:** 12 of 12 core methods (100%) - all Secret Manager operations implemented. The IAM methods are implemented as an in-memory policy store (SetIamPolicy, GetIamPolicy) and a check against the IAM Emulator (TestIamPermissions). Stored policies do not affect authorization; authorization is handled via the external IAM Emulator control plane.

## Resource Naming

The emulator follows GCP Secret Manager naming conventions:

```mermaid
graph LR
    A[projects/test-project] --> B[secrets/my-secret]
    B --> C[versions/1]
    B --> D[versions/2]
    B --> E[versions/latest]






```

**Format:**
- Secret: `projects/{project}/secrets/{secret-id}`
- Version: `projects/{project}/secrets/{secret-id}/versions/{version-id}`
- Latest: `projects/{project}/secrets/{secret-id}/versions/latest`

**Version IDs:**
- Auto-incrementing integers: "1", "2", "3", ...
- Special alias: "latest" resolves to highest ENABLED version
- Version numbers never reused (even after deletion)

## Pagination

List operations support cursor-based pagination:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ListSecrets(pageSize=10, pageToken="")
    S-->>C: Secrets[0-9], nextPageToken="10"

    C->>S: ListSecrets(pageSize=10, pageToken="10")
    S-->>C: Secrets[10-19], nextPageToken="20"

    C->>S: ListSecrets(pageSize=10, pageToken="20")
    S-->>C: Secrets[20-24], nextPageToken=""

    Note over C,S: Empty token means no more results


```

**Implementation:**
- Page token is a simple integer offset (stringified)
- Default page size: 100 (if not specified)
- `ListSecrets` returns results in stable alphabetical order by name on every call
- `ListSecretVersions` returns versions in ascending numeric order (1, 2, 3, ..., 10, 11)

## Deployment Modes

### Standalone Binary

```mermaid
graph LR
    A[go install] --> B[~/go/bin/server]
    B --> C[./server --port 9090]
    C --> D[gRPC Server :9090]


```

### Docker Container

```mermaid
graph TB
    A[Dockerfile] --> B[Multi-stage Build]
    B --> C[Builder: golang:alpine]
    B --> D[Final: alpine:latest]
    C --> E[Compiled Binary]
    E --> D
    D --> F[Container Image<br/>amd64 + arm64]
    F --> G[Run on Port 9090]



```

### Embedded in Tests

```mermaid
graph TB
    A[Go Test File] --> B[import github.com/.../internal/server]
    B --> C[server.NewServer]
    C --> D[grpc.NewServer]
    D --> E[Register Service]
    E --> F[net.Listen :0]
    F --> G[Test Against Emulator]



```

## Testing Architecture

```mermaid
graph TB
    subgraph "Test Suites"
        A[Unit Tests<br/>internal/server]
        B[Integration Tests<br/>internal/server]
        C[Client Tests<br/>vaultmux]
    end

    subgraph "Test Targets"
        D[Storage Layer<br/>Thread Safety]
        E[Server Layer<br/>gRPC Handlers]
        F[Full Workflow<br/>Create→Access→Delete]
        G[Pagination<br/>Large Result Sets]
    end

    A --> D
    A --> E
    B --> F
    B --> G
    C --> F

    H[Coverage: 90.8%] --> A
    H --> B





```

**Test Strategy:**
- **Unit Tests** - Test individual methods in isolation
- **Integration Tests** - Test complete workflows with gRPC server
- **Concurrency Tests** - Verify thread safety under load
- **Race Detection** - All tests run with `-race` flag in CI

## Design Decisions

### 1. In-Memory Storage (with optional persistence)

**Decision:** Use an in-memory map by default, with opt-in JSON file persistence.

**Rationale:**
- Fast execution (<1 second for full test suite)
- Deterministic behavior (no file system dependencies)
- Simple cleanup (just restart process)
- Matches emulator use case (ephemeral testing)
- When long-lived state is needed (`GCP_MOCK_PERSIST`), a single JSON snapshot is
  loaded on startup and written back atomically by one background flusher

**Trade-offs:**
- - Data lost on restart (default)
- + No file I/O complexity on the default path
- + No cleanup needed
- + Fast test execution
- + Optional durability without changing the default behavior or adding dependencies

**Persistence design (when enabled):**
- JSON chosen over SQLite to preserve the zero-dependency, `CGO_ENABLED=0` static
  build and keep the snapshot human-inspectable for dev/CI
- A versioned on-disk schema decoupled from the in-memory structs (proto fields such
  as `Replication` serialized via `protojson`); the fixed path `/data/secrets.json`
- A single background goroutine is the sole writer (mutations only mark state dirty),
  which coalesces bursts, keeps disk I/O off the request path, and avoids stale-write
  races; a final flush runs on graceful shutdown
- Scope is secrets only — IAM policies are not persisted (control-plane concern)

**Seeding (when `GCP_MOCK_INIT_FILE` is set):**
- A starting set of secrets is loaded from a JSON file, but only on a fresh store —
  it is skipped once a persisted snapshot has been loaded, so runtime state always
  wins (the seed/fixtures pattern). With persistence off, it applies on every start.
- Replayed through the normal CreateSecret/AddSecretVersion paths, so etags, create
  times and crc32c are generated as for live requests.

### 2. Thread Safety via RWMutex

**Decision:** Protect all storage access with `sync.RWMutex`.

**Rationale:**
- Simple mental model (all operations are atomic)
- Correct concurrent behavior guaranteed
- Multiple concurrent readers supported
- Low contention in testing workloads

**Trade-offs:**
- - Coarse-grained locking (entire map)
- + No deadlocks possible
- + Easy to reason about
- + Sufficient for testing loads

### 3. Complete API Implementation

**Decision:** Implement all 12 core Secret Manager methods including full version lifecycle.

**Rationale:**
- 100% coverage of vaultmux requirements
- Full version lifecycle support (Enable, Disable, Destroy)
- Covers all common and advanced testing scenarios

**Trade-offs:**
- + Full API coverage for comprehensive testing
- + Supports version state management workflows
- - Larger codebase than minimal CRUD subset

### 4. Optional IAM Integration

**Decision:** Provide opt-in IAM enforcement via external IAM Emulator control plane.

**Rationale:**
- Default mode (`off`) keeps emulator simple for basic use
- Permissive/Strict modes catch permission bugs in CI
- Centralized policy via IAM Emulator, not per-resource IAM methods
- Pre-flight enforcement matches production authorization flow

**Trade-offs:**
- + Catches real authorization bugs in development/CI
- + Zero overhead when disabled (default)
- + Deterministic policy evaluation (no propagation delays)
- - Requires IAM Emulator for enforcement features
- - Policies set with SetIamPolicy are stored but not enforced; enforcement uses the IAM Emulator

## Performance Characteristics

| Operation | Complexity | Notes |
|-----------|-----------|-------|
| CreateSecret | O(1) | Map insert with lock |
| GetSecret | O(1) | Map lookup with RLock |
| ListSecrets | O(n) | Iterate all secrets |
| DeleteSecret | O(1) | Map delete with lock |
| AddSecretVersion | O(1) | Map insert with lock |
| AccessSecretVersion | O(v) | Find latest among v versions |

**Typical Performance:**
- Single operation: <1ms
- Full test suite: <1 second
- 1000 secrets: <100ms to list
- Concurrent operations: Scales with CPU cores (readers)

## Future Enhancements

Potential features if needed by the community:

1. **Metrics** - Prometheus-style metrics for monitoring
2. **Multiple Projects** - Currently all secrets in one project
3. **IAM Enforcement** - Pre-flight permission checks via IAM Emulator control
   plane are available today (v1.2.0+). Per-resource IAM policy methods
   (SetIamPolicy, GetIamPolicy) are not planned — see ROADMAP.md.

## References

- [GCP Secret Manager API](https://cloud.google.com/secret-manager/docs/reference/rpc)
- [Protocol Buffers](https://github.com/googleapis/googleapis/tree/master/google/cloud/secretmanager)
- [Official Go Client](https://pkg.go.dev/cloud.google.com/go/secretmanager)
- [Vaultmux Integration](https://github.com/blackwell-systems/vaultmux)
