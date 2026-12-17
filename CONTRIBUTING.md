# Contributing

## Before Editing

1. Read the README, [`AGENTS.md`](AGENTS.md) and the affected API contract.
2. Start with `go test ./...` or a focused package/test selector.
3. Inspect direct consumers when changing a public or composition contract.
4. Preserve unrelated work and generated/corpus provenance.

An ordinary fix stays in this repository. It does not require sibling checkouts,
Tools edits, ecosystem catalog updates or agent-goal ledgers. Change manifests
only when their owned facts change, not merely because source changed.

## Changes

Keep commits focused and conventional. Update changelogs for material public
behavior, compatibility or adoption changes, not CI-only administration.
Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification decision register](docs/specification-decisions.md), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.

Mutation testing is optional and local, not a required PR status. Investigate viable survivors and add focused regressions for real
defects; moving a campaign off PRs does not waive a confirmed correctness or
security defect. Equivalent/invalid mutants retain reviewed narrow dispositions.

Do not add machine-specific paths, bypass flags, or aggregate quality metrics
that hide a failing package.

## Verification

For ordinary source work, `go test ./...` runs deterministic tests, fuzz seeds
and saved corpus regressions without external services.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.
CI also checks that `go doc` renders every package and runs a short fuzz smoke
for each fuzz target. Documentation changes need relevant structure, links and
examples, not unrelated runtime work. Public API changes retain affected
compatibility and direct-consumer evidence. Profile and proof changes retain
conformance assertions; serialization changes retain parser regressions and
active fuzz smoke.

For longer active exploration, select one fuzz target and a small budget:

```bash
GOMAXPROCS=2 go test -run '^$' -fuzz '^FuzzParseInclusionProof$' -fuzztime=2s -parallel=1 -timeout=2m .
```

Run relevant RFC 9162/profile conformance assertions explicitly when those
contracts change:

```bash
go test -run '^(TestComputeRootMatchesRFC9162TreeHash|TestRFC9162InclusionProofMatchesIndependentAuditPaths|TestConsistencyProofMatchesRFC9162Examples|TestRFC9162PinnedReferenceFixture|TestRFC9162MatchesTransparencyDevMerkle)$' -count=1 .
```

Report unavailable or failed checks honestly. CI/configuration-only changes do
not require a module release.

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
