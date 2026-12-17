# Changelog

## Unreleased

### Changed

- Run CI with this repository's own `scripts/check.sh` and standard tools
  pinned in `tools/go.mod`: `go vet`, race-enabled tests, glippy, govulncheck,
  gosec, gitleaks and apidiff, plus a `go doc` check and a fuzz smoke. The
  repository no longer depends on go-library-tools; `.golib.yaml`,
  `modules.json`, `packages.json`, the Makefiles, the cspell setup, the API
  text baseline and the `.verification` evidence are removed.

### Documentation

- Clarify proof-embedded root authentication, cooperative cancellation,
  builder-copy ownership, and the exact accounting scope of resource limits.
  Snapshot parsing validates structure but does not establish root authority
  or trusted raw-byte accounting; resume cannot recheck old leaf lengths.

## 1.1.2 - 2026-10-22

### Changed

- Publish the current source and documentation with a fresh immutable tag.
- Build with Go 1.27.3 to address GO-2026-6809 in `crypto/x509`.
  Consumers should use Go 1.27.3 or newer.

## 1.1.1 - 2026-10-07

### Changed

- Refresh the shared CI workflow while retaining the configured CLI,
  immutable tooling-source selection, and public Merkle-tree contracts.

### Security

- Update the repository development lock to smol-toml 1.9.0 for the
  patched TOML parser. The configured CLI retains its separate embedded
  spelling dependencies; this does not certify those dependencies.

## 1.1.0 - 2026-10-04

### Changed

- Require Go 1.27.0 or newer, replacing the v1.0.0 minimum of Go 1.26.6.
  Arrange the newer toolchain before upgrading; public APIs, proof formats,
  and runtime behavior remain unchanged.
- Update the test-only cbergoon comparison dependency from v0.2.0 to v0.5.0.
  Production package files continue to import only the standard library.
- Correct module metadata to distinguish test and comparison dependencies
  from runtime dependencies.

### Documentation

- Preserve the original v1.0.0 source record, dated August 25. Its signed tag
  and GitHub publication occurred on August 26, 2026; the original date is
  release-preparation history rather than evidence of earlier publication.

### Changed

- Adopt the final checksum-verified `go-library-tools` v1.4.0 CLI, schema-v2 cohesion
  metadata, and repository-local cohesion gate without changing the public API
  or runtime behavior.
- Pin reusable CI to the immutable v1.4.0 cohesion-enforcement workflow.
- Replace copied repository-local verification tooling with the released,
  checksum-pinned `go-library-tools` v1.2.0 CLI and the immutable
  `1f9629e5f27418600460b55a50a5b2fc81697fab` workflow while preserving the
  package's source-owned conformance, benchmark, and mutation evidence.

### Added

- Add machine-enforced RFC 9162 source and errata monitoring, decision and
  conformance records, preserved decision history, change control, and
  maintained-peer differential classifications. See the
  [specification decision register](docs/specification-decisions.md).

### Specification Decisions

- Correct the upstream status of inclusion and consistency decisions for
  editorial RFC 9162 Erratum 8670 without changing their selected behavior.
- MERKLETREE-DEC-005 sha256:5454c651c13d3afc7b34e037c1406bd430c810ff7d1df2e91f0636e373d201ee
- MERKLETREE-DEC-006 sha256:3675ecdd0eea242c2f2c6335a93cf9856fdcfdb7ead517d6ce6b892d45fe6100

- MERKLETREE-DEC-001 sha256:fa3421258576aa3899d8782dd7e304111f5df49a99991077bf56607d145987b5
- MERKLETREE-DEC-002 sha256:5f24b34120614a05f9dad87961f65941c6317fc1bfe48d06fd9b854e0b7fcb5d
- MERKLETREE-DEC-003 sha256:4488606b3445e521712b3b60287623c05640f1cfdee6deac982138eaa1b14783
- MERKLETREE-DEC-004 sha256:7a474513e24c5867ac652498f3c058e4604341757afeb96f2b171f88a3afb0f6
- MERKLETREE-DEC-005 sha256:21d7a3ea1e852de9a13d45af0fbbc2e2e49e58b5db8399de7ab6d3e016f5d3d6
- MERKLETREE-DEC-006 sha256:861a972c86744474044c13a11d0fceb16019d9e687b2b6d65e380410bc9590f5
- MERKLETREE-DEC-007 sha256:ab62348a7244890d5a98b2d52286fa531e722799c35af86918fa99c97c33ed90
- MERKLETREE-DEC-008 sha256:858f53d0d73d548035a0464028cea2d192aefa560df297a7c28e066c934d8895
- MERKLETREE-DEC-009 sha256:43717310bf90946ab65f19048c1d0c534d0e034cd3d3af1a456006e6c0eae4eb
- MERKLETREE-DEC-010 sha256:fe09d5afe9f074364a5c999dcf5b778756de8d22c4094bfa5e2e01ebbd39e4c6

### Documentation

- Align repository policy and consumer guidance on root `v<version>` tags and
  nested-module `<module-directory>/v<version>` tags.

- Document stable-v1 maturity, the exact Go and package identifiers, and the
  portable-Go boundary; link executable examples and complete support and
  security navigation.

- Publish the module's family, capabilities, ownership, lifecycle, supported
  environments, and package-selection metadata, with versioned ecosystem
  navigation from the README.
- Replace archived monorepo links and completed execution artifacts with a
  standalone, human-oriented documentation structure.

## 1.0.0 - 2026-08-25

### Changed

- Upgrade the cryptographic dependency set to its current secure releases.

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

- Link the package README to the repository-wide Golib documentation portal.

### Changed

- Publish the module from its standalone `github.com/faustbrian/go-merkle-tree` identity while preserving its documented API and behavior.
- Link compatibility guidance directly to the canonical specification decision
  register.
- Pin the RFC 9162 reference corpus and record the security, resource,
  compatibility, and wire consequences of every profile and format decision.

### Added

- Explicit versioned identities for the canonical binary and RFC 9162
  profiles, with SHA-256 selected by stable algorithm identity.
- Bounded, cancellation-aware root construction from ordered raw leaves using
  RFC 9162 domain separation and non-power-of-two tree shape.
- Pre-copy raw-leaf byte limits for untrusted leaf ingestion.
- Immutable root identities that bind the profile, version, algorithm, digest,
  and exact tree size without aliasing caller memory.
- Immutable snapshots that retain node digests for deterministic logarithmic
  RFC 9162 inclusion-path generation without retaining raw leaf bytes.
- Independently verifiable inclusion proofs binding the complete operation
  identity, with typed malformed, unsupported, resource, and authentication
  failures.
- Caller-owned incremental builders with atomic append and batch-append
  operations whose immutable snapshots remain stable after later mutations.
- RFC 9162 consistency proof generation and independent verification binding
  both complete root identities, with bounded hostile-input traversal.
- Deterministic multi-inclusion proofs with canonical index ordering, minimal
  frontier nodes, explicit resource limits, and independent verification.
- Atomic streaming root construction that retains only a logarithmic digest
  frontier and never retains raw leaves or the full node tree.
- Versioned canonical binary encodings for roots and all proof operations,
  with strict structural decoding, operation-specific resource limits, and
  independently owned decoded state.
- Canonical persisted snapshots with complete node-integrity validation,
  cumulative byte accounting, explicit hostile-input limits, and independent
  mutable builder resumption.
- Pinned RFC 9162 reference fixtures and differential root, inclusion, and
  consistency evidence against `transparency-dev/merkle`.
- Reproducible native benchmark tracks for required ecosystem packages, with
  explicit semantic and ownership boundaries that prevent unlike speed claims.
- Adoption, migration, error recovery, hostile-input, structure-selection, and
  security guidance for the complete pre-v1 API.
