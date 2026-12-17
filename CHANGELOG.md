# Changelog

## Unreleased

### Changed

- Run CI with this repository's own `scripts/check.sh` and standard tools
  pinned in `tools/go.mod`: `go vet`, race-enabled tests, glippy, govulncheck,
  gosec, gitleaks and apidiff, with PostgreSQL and Valkey as service
  containers. The repository no longer depends on go-library-tools;
  `.golib.yaml`, `modules.json`, `packages.json`, the golib Makefile, the
  cspell setup, the API baseline and the `.verification` evidence are removed.

## 4.0.0 - 2026-12-16

### Changed

- Move the module to `github.com/faustbrian/go-lease/v4` and adopt
  `go-migrations/v5`. `postgres.GoMigration` returns a v5 migration with the
  same version, name, transaction mode, SQL and checksum, so ledgers written
  by go-migrations v4 runners stay valid. This is a major release because
  the exported `GoMigration` signature now names the v5 type. Migration:
  replace `github.com/faustbrian/go-lease/v3` with `/v4` and
  `github.com/faustbrian/go-migrations/v4` with `/v5` in imports, and build the
  go-migrations backend from a dedicated `*pgxpool.Pool`. No other API
  changes.
- v3 and v4 lease clients read and write the same PostgreSQL and Valkey state
  with the same key derivation and fencing tokens, so during a rolling upgrade
  they share one continuity epoch.

## 3.0.0 - 2026-10-22

### Changed

- Move the module to `github.com/faustbrian/go-lease/v3`.
  `postgres.GoMigration` returns a `go-migrations/v4` migration with the same
  version, name, SQL and checksum; adopting it from go-migrations v2 requires
  the [ledger name upgrade](https://github.com/faustbrian/go-migrations/blob/v4.0.0/docs/operations.md#ledger-name-upgrade).
- Bind `adapters/service` hooks to `go-service/v3` and `adapters/queue` to
  `go-queue/v2` workers. Key derivation, schema and fencing tokens are
  unchanged.

### Removed

- Remove the deprecated `leasequeue`, `leasescheduler` and `leaseservice`
  facades. Import `adapters/queue`, `adapters/scheduler` or `adapters/service`;
  the package names are unchanged. The removal precedes the announced 180-day
  window because owned consumers move with this release.

## 2.1.0 - 2026-10-22

### Changed

- Publish the current source and documentation with a fresh immutable tag.
- Build with Go 1.27.3 to address GO-2026-6809 in `crypto/x509`.
  Consumers should use Go 1.27.3 or newer.

## Earlier unversioned notes (shipped by 2.1.0)

### Documentation

- Clarify lease admission clocks, native TTL granularity, fencing/guard authority,
  cooperative renewal/callback lifetimes and manager capacity/cleanup contracts.
- Document observation registration/loss and diagnostic redaction boundaries
  without changing executable lease, backend or adapter behavior.

### Changed

- Adopt Queue 1.1.2 while preserving lease-aware worker admission, fencing,
  cancellation, and the canonical and legacy Queue adapter contracts.

- Adopt pgx 5.11 while preserving the PostgreSQL pool constructor, lease
  schema, UTC record timestamps, and fencing contract.

### Security

- Use Go 1.27.2 and coherent compiler-compatible source tooling for CI,
  retaining Go 1.27.0 as the public module minimum. Applications need a
  patched-toolchain rebuild to receive standard-library security fixes.

## 2.0.0 - 2026-09-28

### Changed

- Move to the `go-lease/v2` module path and return the PostgreSQL schema as a
  `go-migrations/v2` migration. Callers must update lease imports; callers
  composing migrations must also adopt the migrations v2 type.

## 1.1.0 - 2026-09-09

### Added

- Add canonical queue, scheduler, and service integrations under
  `adapters/*`.

### Deprecated

- Deprecate `leasequeue`, `leasescheduler`, and `leaseservice` in favor of the
  canonical adapter paths while retaining source-compatible facades.

### Changed

- Reject nil and pre-canceled acquisition contexts before owner, capacity,
  clock, or backend work, and make Valkey inspection follow the same boundary.
- Make service-manager shutdown one caller-independent ordered cleanup with
  independently bounded waiters and a cached terminal result.

- Adopt schema-v2 cohesion metadata and a local cohesion gate for the public
  module, backed by the checksum-verified `go-library-tools` v1.4.0 release.
- Pin reusable CI to the immutable v1.4.0 W14-enforcement workflow.
- Resolve owned v1.0.0 dependencies through their canonical public module
  checksums instead of bootstrap-shadowed archives.
- Replace copied repository tooling with the pinned `go-library-tools` v1.4.0
  contract while retaining package-owned policy and verification evidence.

### Documentation

- Replace archived monorepo links and completed execution artifacts with a
  standalone, human-oriented documentation structure.
- Link the module to the immutable v1.4.0 Golib ecosystem index and family
  guidance.

## 1.0.0 - 2026-08-25

### Changed

- Exclude intentional nested modules from root local-proxy archives so local,
  bootstrap, CI, and public module checksums describe the same source
  boundary.

- Track the pinned documentation-tool lockfile so clean CI checkouts install
  the exact validated cspell dependency.

- Reconcile standalone dependency checksums against deterministic current
  module archives so CI, local verification, and release consumers resolve
  identical content.

- Harden standalone documentation validation with deterministic spelling and
  link checks, package-specific documentation gates, and repository-local
  contributor guidance.

### Documentation

- Link the package README to package-owned documentation.

### Changed

- Publish the module from its standalone `github.com/faustbrian/go-lease` identity while preserving its documented API and behavior.
- Remove unused CLI-related indirect dependencies from canonical module
  metadata.
- Normalize owned sibling requirements to the unpublished local `v0.0.0`
  source proxy so repository manifests contain no stale pseudo-versions.
- Refresh owned-module checksums against the final consolidated archives.
- Normalized standalone module metadata against the canonical owned dependency
  graph, including complete checksums for clean consumer resolution.

### Added

- Opaque Valkey ownership guards for atomic protected cache publication without
  exposing logical lease identities.
- Handle ownership snapshots for composing bounded client acquisition with
  protected adapters without reconstructing lease records.
- Fenced lease model with bounded acquisition and managed renewal.
- Deterministic memory reference backend.
- Native Valkey 9 backend with atomic server-time scripts.
- Native PostgreSQL backend with durable fence history and migrations.
- Queue, scheduler, service, and redacted observation integrations.
- Conformance, race, fuzz, mutation, benchmark, coverage, and operations gates.
- Disposable mutation checks for Valkey and PostgreSQL identity predicates.
- Restart-continuity and destructive-reset phases in the backend fault gate.
- Snapshot-rollback detection and Valkey replica-promotion evidence.
- Physical PostgreSQL replica-promotion fencing evidence.
- Valkey TLS trust, named ACL, and password rotation fault evidence.
- PostgreSQL transaction, cleanup, pool, isolation, and rolling-schema faults.
- Compatible and fail-closed incompatible Valkey rolling-script evidence.
- Direct queue and scheduler cancellation-on-loss evidence.
- Race-tested transactional protected-write fencing example.
- Blocking shuffled lifecycle stress gate and report.
- Disposable PostgreSQL replica authentication for the failover gate.
- Eager Valkey TLS rejection handling in the credential-rotation gate.
- Formal acquisition, handle, successor, and continuity epoch contracts.
- Full mutation and backend-fault gates before tagged release publication.

### Fixed

- Keep the conformance setup lease valid while slower durable backends prove
  contention before exercising the separate short-lived renewal boundary.
- Validate the binary API export baseline with the canonical `apidiff` gate
  instead of interpreting it as a text symbol list.
- Resolve internal Golib dependencies from the content-bound local source
  proxy until the dependency-ordered `v1.0.0` tags are published.
- Bound acquisition waits independently from injectable clock anomalies.
- Prevent observer re-entrancy from deadlocking handle state transitions.
- Reject corrupt or incompatible successful responses that change ownership.
- Redact backend cause text while preserving programmatic error identity.
- Isolate blocking observers behind bounded best-effort callback slots.
- Report PostgreSQL fence exhaustion as a permanent unavailable state.
- Bound handle admission with a conservative local monotonic deadline.
