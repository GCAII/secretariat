# ADR-0003 — Conformance governance at 1.1.0

> **Status:** Accepted · **Version:** 1.0.0 · **Date:** 2026-12-02 · **Supersedes:** none

## Context

The corpus at 1.0.0 addressed one maintainer and no adopter. It had no removal
procedure, no conflict route, no canonical-location rule, and no appointment rule
for the office that keeps the record. `CHARTER.md` 8.1 requires a recorded ADR
for a Charter amendment, and `GOVERNANCE.md` 3.6 requires one for any normative
change.

## Decision

Publish the pre-launch fixture at 1.1.0. No RFC is held at this version. The RFC
process begins with RFC-0001, which opens the lineage from 1.0.0 through this
version for public comment and records its outcome at 1.2.0. Seven changes:

1. `GOVERNANCE.md` 8.1 — removal and emeritus require a recorded decision, an
   appeal, and the agreement of every other active maintainer; no removal at one
   maintainer; the section applies while the initiative exists.
2. `GOVERNANCE.md` 8.2 — for 24 months after the third maintainer is recorded,
   emeritus requires the subject's written consent; recorded and non-renewable.
3. `GOVERNANCE.md` 5.1 — where abstention would leave no decision-maker, the
   conflict is recorded and the entry is marked `conflict disclosed`.
4. `GOVERNANCE.md` 10.1 — canonical status attaches to the text; a designation
   changes the pointer, never the text.
5. `GOVERNANCE.md` 1.2, `CHARTER.md` 1.3 — the Secretariat is a standing office,
   appointive from the third maintainer, appointed after public comment by
   consensus of the other maintainers.
6. `GOVERNANCE.md` 1.1 — auditors are appointed by the maintainer of record
   until the third maintainer, then by consensus.
7. `CHARTER.md` 8.3, `GOVERNANCE.md` 9 — unanimity for the constitutional
   sections.

## Pre-launch status

This version is the pre-launch fixture. On 2026-12-02 the repository held one
maintainer, who is also the author of the text, no conformance declaration, and
no adopter. The Secretariat had not been deployed and no RFC had been opened.
The amendment rule in `CHARTER.md` 8.1 at 1.0.0 governs changes to an instrument
already in use; no party was bound and no decision was taken against anyone. The
record states this plainly rather than describing the version as a waiver or as
an RFC adoption.

RFC-0001 opens the lineage for comment. It runs for at least fourteen days and its
outcome is recorded in ADR-0004. That decision produces 1.2.0. From 1.2.0
forward, every change to `GOVERNANCE.md` or `CHARTER.md` follows the RFC process.

## Thresholds at one maintainer

At one maintainer, two-thirds and unanimity are the same one vote. The thresholds
are written at 1.1.0 and become effective at two maintainers, which is the first
point at which a decision can be taken against someone. The unanimity rule takes
effect with this version and therefore applies to every later change.

## Consequences

- No RFC is held at 1.1.0. RFC-0001 opens the lineage for comment and produces
  1.2.0; ADR-0004 records it.
- `GOVERNANCE.md`, `CHARTER.md`, `TERMS.md`, and `README.md` are 1.1.0, dated
  2026-12-02. The release tag is `v1.1.0`, and the commit it names is the
  release hash. No archive bundle is created. A version DOI is minted when the
  tag is deposited, and it is recorded after publication.
- `GCAII-STD-0001` remains 1.0.0. No adopter re-conforms and no report becomes invalid.
- `CITATION.cff` is 1.1.0, dated 2026-12-02, and carries no `doi` field at the
  tag, so the deposit does not inherit the 1.0.0 identifier. The version DOI is
  added when the deposit is recorded. The 1.0.0 version DOI remains the baseline
  for the specification.
- The registry gains `GOVERNANCE-1.1.0-2026-12-02`. Its `archive` field is null
  at the tag and is filled with the version DOI when the deposit is recorded.
- `ADR-0002` uses "GCAII Standards" as the series name. That wording is
  historical and is not amended; the current name is GCAII Conformance Standards.
- Every threshold is dormant at one maintainer and binding at two.

## Links

- [Governance](../GOVERNANCE.md)
- [Charter](../CHARTER.md)
- [Maintainers](../MAINTAINERS.md)
- [Registry](../documents/registry.yaml)
