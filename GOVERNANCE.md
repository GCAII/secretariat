# Governance

> **Status:** Active · **Version:** 1.1.0 · **Date:** 2026-12-02

This document defines how GCAII makes decisions, who may make them, and how a decision can be challenged. It complements [`CHARTER.md`](CHARTER.md).

## 1. Roles

| Role | Responsibility | Authority |
|---|---|---|
| **Maintainer / Editor** | Review and merge changes, publish releases, appoint auditors | Merge and release |
| **Secretariat** | Keep the canonical record: publish versions, assign identifiers, record declarations | Duties, not powers: it does not approve, certify, accredit, or enforce |
| **Auditor** | Run or review conformance evidence | Conformance findings only |
| **Contributor** | Propose changes, file issues, submit test vectors | None beyond contribution |
| **Adopter** | Implement or deploy a GCAII specification | None over the standard |

Roles are listed in [`MAINTAINERS.md`](MAINTAINERS.md). A contributor becomes a maintainer by sustained, reviewed contribution and nomination by an existing maintainer.

### 1.1 Auditors

Until the third active maintainer is recorded, auditors are appointed by the
maintainer of record. From that date, auditors are appointed by consensus of the
active maintainers. An appointment is recorded with the auditor's scope and the
date. Independence is assessed under
[`specs/GCAII-STD-0001/conformance.md`](specs/GCAII-STD-0001/conformance.md),
Section 2.1.

### 1.2 Secretariat

The Secretariat is a standing procedural office. It carries duties, not powers:
it publishes, numbers, and records, and it does not approve, certify, accredit,
or enforce. It continues while the initiative exists, it confers no legal
representation, and it confers no personal benefit beyond public goodwill.

The founding holder serves until the third maintainer is recorded. From that
date the holder is appointed after a public comment period of at least 14 days,
by consensus of the active maintainers other than the holder, and recorded
publicly. Comment informs the appointment; it does not decide it.

The outgoing holder promotes the successor and hands over the record intact. The
endorsement is recorded with the appointment; it is a duty of the office, not a
condition.

If no holder is appointed, the office is vacant and the record stands as it is.

## 2. Decision rule

Two kinds of questions are decided differently:

- **Technical questions** (does an implementation meet a requirement?) are settled by reproducible evidence and the conformance harness. They are not decided by vote.
- **Governance questions** (should the requirement exist? what is in scope?) are settled by rough consensus of active maintainers after public comment.

This resolves the tension between "evidence over authority" and "community governance": evidence decides facts, consensus decides scope.

## 3. RFC process

1. Open an issue or draft an RFC from [`rfcs/0000-template.md`](rfcs/0000-template.md).
2. Announce a public comment period of at least 14 days for normative changes,
   except as [`CHARTER.md`](CHARTER.md) Section 8.1 provides before the first
   conformance declaration is recorded.
3. Discuss in the RFC thread; summarize objections in the document.
4. Maintainers seek rough consensus.
5. If consensus is blocked, a fallback vote is held: two-thirds of active maintainers, quorum of half.
6. Record the outcome as an ADR in [`decisions/`](decisions/README.md).
7. Update the changelog and, for a release, the registry.

## 4. Voting fallback

- Eligible voters: active maintainers listed in `MAINTAINERS.md`.
- Quorum: half of eligible voters.
- Threshold: two-thirds of votes cast for normative changes; simple majority for process changes.
- Votes are public and recorded in the ADR.

A vote is a last resort. If a vote is routine, the governance is broken.

## 5. Conflicts of interest

Maintainers must disclose employment, consulting, or financial interests that could affect a decision. A conflicted maintainer may argue but must abstain from the final decision. Disclosures are recorded in the ADR.

### 5.1 Conflicts when abstention would leave no decision-maker

A conflicted maintainer discloses the interest and abstains. If abstention would
leave no one able to decide, the decision is recorded as deferred, and the
conflicted maintainer may act only by recording the conflict in the same entry.
An entry made under this paragraph is marked `conflict disclosed` and is open to
appeal under Section 6.

## 6. Appeals

Any participant may appeal a conformance or governance decision under [`programs/appeals.md`](programs/appeals.md). Appeals are decided by a panel of maintainers not involved in the original decision.

## 7. Records

- Decisions: `decisions/ADR-*.md`
- Releases: `documents/registry.yaml`
- Meeting notes, if any: `documents/meetings/`
- Public comment: linked from the RFC

Records are public unless they contain a security embargo or personal data.

## 8. Removal and emeritus

### 8.1 Removal and emeritus

Removal for cause requires a recorded decision, an appeal under Section 6, and
the agreement of every other active maintainer. A decision under this section
requires at least one other active maintainer to make it; at one maintainer no
removal is available.

A maintainer may be moved to emeritus for inactivity only after 12 months, with
30 days' written notice, and with the agreement of every other active
maintainer. No other route to removal exists.

This section applies for as long as the initiative exists. An amendment may
strengthen it; a repeal is recorded as a new version, and the text it repeals
remains canonical.

### 8.2 Transition protection

For 24 months after the third active maintainer is recorded in
[`MAINTAINERS.md`](MAINTAINERS.md), no maintainer may be moved to emeritus
without their own written consent, and removal for cause requires the agreement
of every other active maintainer.

The window applies to every maintainer, not to a named person. It opens on the
date the third maintainer is recorded and closes 24 months later. It is recorded
as a decision record and is not renewable. After it closes, 8.1 applies in its
ordinary form.

## 9. Amendments

Changes to this document follow the RFC process. Changes to the Charter follow [`CHARTER.md`](CHARTER.md) Section 8.
Changes to Sections 1.2, 5, 8, and 10 of this document require unanimity of the
active maintainers, in addition to the RFC process.

## 10. Continuity

The record outlives the role that keeps it. Three commitments make that
true rather than aspirational:

- **Mirror.** The repository is mirrored to a second location before the first
  conformance declaration is recorded. The mirror is a copy, not a fork: it is
  expected to match.
- **The record is the text, not the person.** Any copy of a release whose
  digest matches is canonical. No permission is required to read, quote, or
  archive it.
- **If maintenance stops.** The repository remains the record. No further
  versions are issued, the changelog is closed rather than rewritten, and
  the registry is left as it stands.

Nothing required to read the record is held in a private place. There is no
secret key whose loss would make a published version unreadable.

### 10.1 Canonical location

Canonical status attaches to the text, not to the address (Section 10). A
maintainer may designate a canonical location: a repository, a mirror, or an
archive. The designation is recorded as a decision record naming the location
and the digest it publishes.

A designation changes the pointer, not the text. It does not withdraw canonical
status from any copy whose digest matches, and it does not prevent any holder of
such a copy from publishing it. Where designations conflict, both remain valid
pointers to the same text, and the digest decides which copy is which.

If a designated location is lost, transferred, or becomes unavailable without a
recorded decision, a maintainer may designate a new location. The prior
designation is marked superseded, never deleted.
