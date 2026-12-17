# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run standalone Go tests in the affected module.
3. Inspect direct consumers when changing a public or composition contract.
4. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.

Mutation testing is optional and local, not a universal contribution
prerequisite.

Do not add package-local workflows, permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

Use Go 1.27.3 for development and CI; the module minimum remains Go 1.27.0.
Root tests need no sibling checkout or ecosystem ledger:

```bash
GOWORK=off go test ./...
```

Ordinary tests run deterministic fuzz seeds and saved corpus regressions, not
active exploration. Direct Go tests skip live backend cases without
`POSTGRES_URL` or `VALKEY_ADDRESS` and the separate fault/continuity settings.
There are no test/build tags. An unconfigured Go test pass is not live
backend, partition, restore, failover or TLS/ACL qualification.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base. CI provides
PostgreSQL and Valkey as service containers and also runs the 12 selected
fencing/lifecycle tests at count 25, the four copied-source backend comparison
mutants in `scripts/check-fence-mutations.sh`, `scripts/check-docs.sh` and a
10000x fuzz smoke for each of the three fuzz targets.

Short active exploration selects one target:

```bash
GOMAXPROCS=2 GOWORK=off go test -run '^$' -fuzz '^FuzzKeyParsing$' -fuzztime=2s -parallel=1 -timeout=2m .
```

Live backend hardening is the separate explicit
`make -f verification/package.mk backend-hardening` campaign; run it only in a
disposable environment as described in [failover](docs/failover.md).
Fencing, acquisition, renewal, cancellation and adapter changes retain their
affected state-machine, refusal, cleanup and live backend assertions. Public
API changes retain compatibility and directly affected public consumers.
Report unavailable, skipped and failed boundaries honestly; local tests are not
hosted-CI or public-release qualification.

glippy accepts the existing findings recorded in `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
