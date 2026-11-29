# Contributing to corvia

> **Status:** Draft (2026-11-29)
> **Drafted by:** Grok 4.7 (Cursor agent), from the decision recorded in the [transition plan](docs/drafts/plan-iteration-1-to-2.md) (task T1)
> **Decided:** quasipapa, 2026-11-28, on what a pull request approval means (below)
> **Open:** where this file sits in the rule set (decision M1) and whether the status model is agreed (decision M2). Recommendations are marked as recommendations.

This file records how reviews, approvals and artifact status work. [AGENTS.md](AGENTS.md) remains the source of truth for how AI agents work in this repository until the maintainers decide M1.

**Recommendation for M1, not a decision:** make this file the shared rulebook for humans and agents, and keep `AGENTS.md` as the agent-specific rules that point here. GitHub shows `CONTRIBUTING.md` when someone opens a pull request.

## Reviews and approvals

**Decision (quasipapa, 2026-11-28):** Approving a pull request does **not** mean agreeing with its content, such as accepting an ADR or a requirement. Content acceptance is recorded only through the status of the artifact.

**Rationale:**

- We work iteratively and refine as we go. A pull request does not have to deliver the final content.
- A pull request must be consistent with the state it was built on.
- Separating merge from acceptance keeps pull requests small and lets drafts land early, so maintainers and agents can build on them.
- Content decisions stay visible in the artifacts themselves, not hidden in pull request approvals ("AI proposes, people decide", [AGENTS.md](AGENTS.md)).

### Approval checklist

A pull request is ready to approve when all of the following hold:

1. It is consistent with the base it was built on. References are correct, and frozen or archived content is cited by permalink.
2. It is internally consistent: IDs, cross-references and links resolve.
3. Status lines are honest. Anything not decided is *Draft* or *Proposed*.
4. Open questions are marked as open decisions and not decided silently.
5. It follows [AGENTS.md](AGENTS.md): English, sources cited, facts, assumptions and recommendations separated, AI contribution visible, no secrets or private network details.
6. CI passes (validation, tests, diagram workflow).

Not required: final content, or agreement with every proposal.

## Status of artifacts

**Proposal for decision M2, not agreed.** The maintainers have not accepted this table. Until they do, use it as the working proposal: do not mark an artifact `Accepted` unless both maintainers have accepted that artifact in its status line.

| Artifact | Proposed or in progress | Accepted | Later |
|---|---|---|---|
| ADR | `Proposed` | `Accepted (YYYY-MM-DD, quasipapa, gp)`, set in its own small commit or pull request | `Superseded by NNNN` or `Rejected` |
| Architecture requirement (AR-nn) | `Proposed`, or `Open decision` | `Accepted` per requirement, as a status column in the overview table | `Superseded` |
| OpenSpec requirement | delta spec in `openspec/changes/<change>/` | archived, which merges it into `openspec/specs/` | modified or removed by a later change |
| Draft, finding, journal | status line (`Draft`, …) | — | — |

An ADR stays `Proposed` when the pull request that introduces it is approved. [ADR 0001](docs/architecture/decisions/0001-generic-core-model.md) is `Proposed`.

## Open maintainer decisions that affect this file

Prepared here, not made:

| ID | Decision | Recommendation |
|---|---|---|
| M1 | Where do the rules for humans and agents live? | This file becomes the shared rulebook. `AGENTS.md` links to it and stays the agent-specific source. |
| M2 | How is content acceptance recorded per artifact type? | The status table above. |
