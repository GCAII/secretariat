# RFC 0001 — Corpus launch

> **Status:** proposed · **Opened:** 2026-12-11 · **Closes:** 2027-01-15 (23:59 UTC) · **Author:** Zeeshan Kayani · **Target:** GCAII-STD-0001 v1.0.0

## Summary

This RFC adopts the 1.0.0–1.1.0 corpus as the comment-backed public baseline
and opens one public comment window over the whole of it. It proposes no
textual change. It changes the status of the corpus, not its content: from a
pre-launch fixture to a baseline that has been offered for comment and whose
disposition is recorded.

The window opens with the announcement on 2026-12-11 and closes on 2027-01-15
at 23:59 UTC, thirty-five days.

## Motivation

The 1.0.0 baseline was published on 2026-11-08. The 1.1.0 governance corpus was
published on 2026-12-02 as the pre-launch fixture without an RFC, because no
party was bound by the changes and no decision was taken against anyone
(ADR-0003). Both versions are deposited and citable.

That leaves a gap. The first conformance declaration is expected to cite a
corpus that was never opened to comment. A reader is entitled to ask what
review the text received before it became the thing adopters are measured
against. The honest answer today is: none, in public.

The cost of doing nothing is not a defect in the text. It is a defect in the
record. The corpus would begin with an un-commented governance change and no
comment window before the first declaration, and that absence would be
permanent.

## Guide-level explanation

For a reader, nothing in the text changes. The requirements, the conformance
levels, the schema, the vectors, the policies, the charter, and the governance
clauses remain exactly as published at their respective versions.

What changes is what the record shows:

- there is a dated opening and closing of a public comment window;
- every comment received is accounted for in one disposition record;
- comments that require textual change are routed to errata or to their own
  RFC, not absorbed silently into this one.

For an adopter, there is nothing to do. A report that names `spec_version`
1.0.0 remains valid. No report is invalidated, no declaration is reopened, and
no re-conformance is required.

For the Secretariat, the work is procedural: announce the window, receive and
file comments, publish the disposition, and record the outcome.

## Reference-level explanation

The decision has seven parts.

**D1. Baseline.** The corpus at tag `v1.0.0` and the governance corpus at tag
`v1.1.0`, as deposited under their version DOIs, is adopted as the baseline for
public operation.

**D2. Window.** A public comment window of at least fourteen days is opened
over the whole corpus. The Charter 8.1 waiver is available before the first
declaration and while one maintainer holds the office; this RFC does not invoke
it. The window is real.

**D3. Outcome.** The disposition of the window is recorded in ADR-0004. The
record carries one row per comment: the comment, the channel it arrived on, its
substance, the disposition — accepted, declined, or deferred — and where the
result landed. A comment that produces no change is still recorded.

**D4. Version.** The outcome produces corpus version 1.2.0. The specification
remains `GCAII-STD-0001` v1.0.0 and no requirement is edited. 1.2.0 is a corpus
version, not a specification version, and no adopter re-conforms.

**D5. Process forward.** From 1.2.0, every change to `GOVERNANCE.md` or
`CHARTER.md` follows the RFC process. Editorial corrections continue to follow
the errata process and do not need an RFC.

**D6. Derived artifacts.** A distribution rendering of the standard — the
booklet under `specs/GCAII-STD-0001/editions/` — is non-normative, is carried
with the document it renders, and is recorded by digest. Where a rendering and
`spec.md` disagree, `spec.md` prevails.

**D7. No text by this RFC.** This RFC edits no requirement, no governance
clause, and no policy. A comment that requires a textual change produces an
erratum or a separate RFC. This RFC is decided on one question only: whether
the lineage stands as the baseline.

## Comment venues

Comment is invited on every part of the corpus. The channels fall into two
groups, and the distinction matters for the record.

| Channel | Role | How a comment is filed |
|---|---|---|
| GitHub Issues | durable filing | filed directly |
| Email (`gcaii.secretariat@outlook.com`) | durable filing | filed directly |
| Correspondence page | points to the durable channels | treated as filed when it reaches one of them |
| LinkedIn | announcement and discussion | copied to a durable channel to be filed |
| Substack | announcement and discussion | copied to a durable channel to be filed |
| Show HN | opening announcement | copied to a durable channel to be filed |

LinkedIn, Substack, and Show HN are places to say the window is open. They are
owned by platforms, can vanish, and cannot be cited by a later reader. A comment
is filed when it reaches Issues or email, and the announcement says so. The
durable channels do not change when a social channel appears or disappears.

The rules that govern the window:

- **Window.** Comments received between the announcement and the close are in
  scope. Comments received after the close are recorded for the next cycle.
- **Attribution.** As given. Anonymous and pseudonymous comments are accepted;
  the record says "anonymous".
- **Privacy.** Direct messages are summarized, not republished, unless the
  sender agrees. Public comments may be quoted with channel and date.
- **One disposition record.** ADR-0004 is the record. The RFC text is not
  rewritten to absorb comments; changes become errata or a separate RFC.
- **No identity requirement.** A comment stands on its substance, not on who
  sent it. The Code of Conduct still governs conduct.
- **Descriptive channel list.** If a channel appears or disappears between
  drafting and opening, the announcement names the active set. The durable
  channels do not change.

## Backward compatibility

No implementation is affected, no conformance report is invalidated, and no
declaration changes status. Reports name `spec_version` 1.0.0 before and after;
1.2.0 is a corpus version and does not enter that field. There is nothing to
migrate.

## Test plan

There is no executable test for a procedural decision. The checks are:

- the corpus passes lint, link, schema, and vector checks at the tagged commit;
- every comment in the window has a row in ADR-0004;
- every accepted comment points to the erratum or RFC that carries it;
- the announcement and the close are both dated and recorded.

## Drawbacks

A window over the whole corpus invites scope creep: a comment on any clause can
be read as an invitation to renegotiate everything. D7 is the guard — comments
do not edit the text, and changes need their own instrument. The window also
costs time at one maintainer, and it invites the observation that a single
author reviewing a single author is not independent review. That observation is
correct and is already stated in the disclaimer; this RFC does not claim
otherwise.

## Alternatives

- **Invoke the Charter 8.1 waiver and hold no window.** Permitted, recorded, and
  faster. Rejected because the launch is the moment the process is established;
  starting with the waiver would make the waiver the precedent.
- **Seven RFCs, one per 1.1.0 governance change.** More precise, but seven
  decisions for a corpus already published and not yet in use. The changes are
  not independent of one another; splitting them would multiply process without
  improving the record.
- **Open only governance for comment.** Narrower, but it would leave the
  specification, the conformance model, and the policies un-commented before the
  first declaration, which is the gap this RFC exists to close.

## Unresolved questions

- The mirror required before the first declaration (Governance 10); the window
  does not depend on it, but the first declaration does.
- Whether later renderings beyond the booklet are editions or a separate
  surface, and how their digests are recorded.
- L3 evidence has no expiry rule. L2 expires after twelve months or the next
  specification release; L4 after six months without a re-run; L3 has no rule.
  Adding one changes evidence validity, so it belongs in its own RFC, decided
  with ADR-0004 in view.
- The level table calls L3 "Second party". An independent reviewer is a third
  party in audit usage; the term needs either a definition or a replacement.

## Impact

- Specification: none. Requirements, schema, and vectors are unchanged.
- Harness: none.
- Policies: none.
- Programs: none. No declaration is opened or altered.
- Registry: ADR-0004 and a 1.2.0 entry are added at the outcome; nothing is
  added now.

## Prior art

The keyword conventions are RFC 2119 and RFC 8174, already used by the
specification. Version semantics follow Semantic Versioning; the change log
follows Keep a Changelog. The comment-window pattern is the ordinary practice of
standards development; no external process is adopted wholesale.

## Copyright

This document is licensed under CC BY 4.0.
