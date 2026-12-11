# Changelog

All notable changes to GCAII standards and governance are recorded here. Entries begin at the 1.0.0 baseline; the pre-1.0 draft was never released and is not archived.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **RFC-0001, corpus launch.** A proposal that makes no textual change: it
  adopts the 1.0.0–1.1.0 lineage as the comment-backed baseline and opens a
  public comment window of at least fourteen days, 2026-12-11 to 2027-01-15.
  The outcome is recorded in ADR-0004. It records the L3 expiry gap and the
  second-party term as unresolved questions.
- **Distribution booklet.** `specs/GCAII-STD-0001/editions/` carries the v1.0.0
  booklet and its digest. It is a rendering; `spec.md` remains normative.

### Changed

- `traceability.md` states the table convention explicitly: **None** in the
  Gate column marks a CORE requirement; **None** in the Vector column means no
  target is named. No requirement changed.

### Fixed

- `documents/README.md` no longer says the registry holds a single release
  entry; it holds one per published version.
- `programs/conformance.md` states that review is volunteered and creates no
  queue position or obligation, matching the standard's no-service rule.
- `programs/audit.md` mirrors the 1.1.0 appointment thresholds and records that
  service is voluntary.
- `INDEX.md` names RFC-0001, its status, and its comment window rather than
  saying no RFC is open.
- `MILESTONES.md` records the compiled booklet.

## [1.1.0] — 2026-12-02

### Added

- **Permanent removal due process.** `GOVERNANCE.md` 8.1: removal requires a
  recorded decision, an appeal, and the agreement of every other maintainer;
  emeritus requires 12 months, notice, and the same agreement. No removal is
  available at one maintainer, and the section applies while the initiative
  exists.
- **Transition protection.** `GOVERNANCE.md` 8.2: for 24 months after the third
  maintainer is recorded, emeritus requires the subject's written consent. It
  applies to every maintainer, is recorded, and is not renewable.
- **Conflict route.** `GOVERNANCE.md` 5.1: when abstention would leave no
  decision-maker, the conflict is recorded in the entry and marked
  `conflict disclosed`.
- **Canonical location.** `GOVERNANCE.md` 10.1: a maintainer may designate a
  location; the designation changes the pointer, never the text.
- **Secretariat as a standing office.** `GOVERNANCE.md` 1.2, `CHARTER.md` 1.3,
  `MAINTAINERS.md`: standing, appointive from the third maintainer, appointed
  after public comment by consensus of the other maintainers, with the outgoing
  holder's endorsement recorded.
- **Auditor appointment decay.** `GOVERNANCE.md` 1.1: appointed by the
  maintainer of record until three, then by consensus.
- **Constitutional thresholds.** `CHARTER.md` 8.3 and `GOVERNANCE.md` 9:
  unanimity for Charter 1.2, 1.3, 8, 9 and Governance 1.2, 5, 8, 10.
- **Pre-declaration waiver.** `CHARTER.md` 8.1: before the first conformance
  declaration and while one maintainer holds the office, the comment period may
  be waived, and the waiver is recorded in the ADR.
- **Terms in the corpus.** `TERMS.md` is tracked from 1.1.0; it restates
  existing conditions and adds none.

### Changed

- Governance and architecture published as the pre-launch fixture; no RFC held
  (ADR-0003). RFC-0001 opens the corpus for comment and records its outcome at
  1.2.0.
- `GOVERNANCE.md`, `CHARTER.md`, `TERMS.md`, and `README.md` are 1.1.0, dated
  2026-12-02. Specification text is unchanged; `GCAII-STD-0001` remains 1.0.0,
  and no adopter re-conforms.
- The series name is `GCAII Conformance Standards` in `CHARTER.md` 1.4 and
  `README.md`. `ADR-0002` keeps its historical wording and is not amended.
- `CHARTER.md` 8.2 defines the point at which an amendment takes effect.
- `GOVERNANCE.md` 10 states the mirror as a condition to be met before the first
  declaration, not as an existing fact.

### Fixed

- `TERMS.md` 7 no longer claims the file stands outside the released corpus.
- `INDEX.md` no longer links to an RFC that does not exist, no longer lists a
  website that has not been built, and carries no undefined markers.
- `.github/workflows/ci.yml` retries transient link failures and runs on the Node 24 action majors; no content changed.

## [1.0.0] — 2026-11-08

### Added

- **Baseline corpus.** Initial publication of `GCAII-STD-0001` (v1.0.0), establishing baseline requirements for constrained, zero-telemetry edge inference of sub-billion-parameter language models.
- **Closed capability set.** Defined six independent boolean capabilities (`persists_prompt_data`, `persists_index`, `processes_personal_data`, `stores_data_at_rest`, `declares_network_channel`, `supports_deterministic_mode`) with strict reporting rules.
- **Machine-executable conformance schema.** Published a strict JSON Schema (Draft 2020-12) at `specs/GCAII-STD-0001/schemas/conformance-report.schema.json`, validating 28 required requirement results, capability gates, and L1–L4 evidence tiers.
- **Test vectors.** Added a positive vector (`test-vectors/schema/full-report-l1.json`) and a negative vector (`test-vectors/schema/not-applicable-without-capability.json`).
- **Traceability matrix.** Added `traceability.md`, mapping all 28 requirements to capability gates, policy elaborations, target test vectors, and observable boundary evidence.
- **Versioning policy.** Added `versioning.md`, defining patch, minor, and major semantics for a standard.
- **Environment and hygiene infrastructure.** Standardised repository governance, strict LF normalisation via `.gitattributes`, cross-platform editor defaults (`.editorconfig`), workspace hygiene (`.gitignore`), and Markdown lint rules (`.markdownlint.json`).
- **Open-science licensing.** Added the canonical CC BY 4.0 `LICENSE` and immutable metadata governance in `CITATION.cff` and `documents/registry.yaml`.
- **Zenodo deposit.** Published the 1.0.0 corpus on 2026-11-09 as [10.5281/zenodo.24089533](https://doi.org/10.5281/zenodo.24089533) (version DOI; concept `10.5281/zenodo.24089532`). Bundle `secretariat-v1.0.0.zip`, SHA-256 `3b33cca8…962951`.

### Changed

- Repository documents are Active at version 1.0.0, dated 2026-11-08.
- Conformance is expressed through independent capability declarations rather than the retired profile vocabulary.

### Deprecated

- Nothing yet. Deprecations are recorded from 1.0.0 forward, or when the conformance harness moves to its own public repository.

### Removed

- The pre-1.0 draft changelog entries. The 0.1.0 draft was never released.

### Fixed

- Nothing yet.

### Security

- Nothing yet.
