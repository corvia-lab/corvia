# Agent pre-check of PR #3: architecture requirements and ADR 0001

> **Status:** Draft (2026-11-29)
> **Checked by:** Grok 4.7 (Cursor agent), against task T2 of the [transition plan](../drafts/plan-iteration-1-to-2.md)
> **Independence:** This is not the T2 maintainer review. The agent worked for the author of the pull request (gp), fixed the group A points on the branch and then checked the result. The maintainer review by quasipapa is still required.
> **Pending:** quasipapa's review and approval, and quasipapa's group C points.
> **Pull request:** [corvia-lab/corvia#3](https://github.com/corvia-lab/corvia/pull/3), branch `architecture-requirements`
> **Scope:** Consistency with the T1 checklist. This review does not accept any requirement or ADR.

The plan's T2 output also names a GitHub review for group A. That review was not submitted: the task that produced this file forbids GitHub comments and reviews. Group A points are corrected on the branch instead. Decision M3 (where a review lives) is open. This file follows the path proposed in T2 and does not decide M3.

## Result

**Pending maintainer review.** Approval is a maintainer action. This agent does not approve or merge the pull request. When quasipapa has reviewed the pull request, this section records the result (approved or changes requested).

Group A inconsistencies found in the check are corrected on this branch. ADR 0001 remains **Proposed**. No architecture requirement is **Accepted**.

Nothing in this file is a maintainer decision. M1–M6 and the T6 decisions stay open and are listed at the end.

### T1 checklist

| # | Check | Result |
|---|---|---|
| 1 | Consistent with the base. Frozen content cited by permalink. | **Pass, after the fixes below.** Commit `c445a5fa9c89ff2a2179209fdbec637d63327a36` is an ancestor of `main` (**fact**, `git merge-base --is-ancestor`). At that commit the linked files exist under `openspec/changes/stage-1-metamodel-exploration/` (**fact**, `git ls-tree`). On current `main` the same change lives under `openspec/changes/archive/2026-11-23-stage-1-metamodel-exploration/` and is not edited. |
| 2 | IDs, cross-references and links resolve. | **Pass, after the citation fixes below.** Requirement IDs are AR-01 to AR-19. The part-to-letter example matches the business letter items (**fact**, see group B). |
| 3 | Status lines are honest. | **Pass.** The document is Draft. ADR 0001 is Proposed. The overview status column is `Proposed` or `Open decision`. Nothing is Accepted. |
| 4 | Open questions stay open. | **Pass.** Sections headed **Open decision** are not resolved. The status column repeats that. |
| 5 | Follows AGENTS.md. | **Pass for this update:** English, sources cited, facts separated from recommendations, AI contribution named, no secrets. |
| 6 | CI passes. | **Local checks on 2026-11-29:** `python3 -m pytest` — 54 passed; `python3 tools/validate.py` on `examples/smart-home`, `examples/enterprise` and `examples/business-letter` — exit 0. The restored `metamodel.puml` comment matches `main`. The drawing in `metamodel.svg` is the same as on `main`; only the embedded `plantuml-src` payload differed (**fact**). That SVG is restored from `main`, so source and drawing match. A local re-render was not committed: this environment's Graphviz lays the diagram out differently (2215×1338 locally, 2300×1252 in the file). |

Still required before a maintainer approves: the maintainers apply this checklist themselves. Content agreement is not required (decision of 2026-11-28, recorded in [CONTRIBUTING.md](../../CONTRIBUTING.md)).

## Group A — blocked consistency, corrected on the branch

These were inconsistencies, wrong citations or a status that would have overstated acceptance. They are not content decisions.

| ID | What was wrong | Correction |
|---|---|---|
| ADR 0001 | A pull request approval could have been read as accepting the decision. | Status stays `Proposed`. The header states that approval does not accept it. |
| AR-01 to AR-19 | The overview had no per-requirement status, so acceptance was not visible. | Status column added. No row is `Accepted`. |
| AGENTS.md | The documentation table from this pull request listed ADR statuses as `Proposed`, `Accepted`, `Superseded`. The T1 proposal also has `Rejected`, and it separates approval from acceptance. | The architecture rows stay. The decisions row points at the proposed status values in CONTRIBUTING.md, including `Rejected`. A `CONTRIBUTING.md` row states that M1 and M2 are open. |
| Terminology | This pull request rewrote documents from before 2026-11-26 so that project cycles said "Iteration 1". The plan says those documents are kept as written. `stage` is only Development, Test or Production. | That wording is restored. The README now states iteration, stage and promotion as in the plan. New documents keep "Iteration". File names such as `stage-1-findings.md` are unchanged. |
| AR-01 | The rationale called initial concept §2 the core idea. §1 is the core idea. §2.1 and §2.2 are the generic model and its types. | Citation corrected. |
| AR-04 | "The Iteration 1 models … share no vocabulary" is broader than the findings, which say that of the smart home and enterprise models. | Sentence narrowed to those two models. The business letter model is a third isolated model (**fact** from the findings decision: it could also be expressed). |
| AR-07 | The open decision said Home Assistant reports `dev-lr-plug` and the router reports `dev-lr-plug-router`. Those are corvia item IDs. The external IDs are `switch.living_room_plug` and `client-17`. | The example now uses the item IDs and the external IDs from `examples/smart-home/items.yaml`. |
| AR-11 | "Open question 8" is ambiguous. The findings number two bullets as 8. | The rationale names "Transitive connections" and mentions the duplicate number. The findings file is not edited. |
| AR-13 | The rationale said the findings doubt that a purely generic UI is accepted. The assessment says that cannot be judged yet. | Wording now follows the findings. D3 and D7 are described as written in the archived design. |
| ADR 0001, alternatives | The generic-UI row said the findings "doubt" acceptance. The RDF row attributed D1's property-graph point (special constructs for n-ary relationships) to RDF. D1's RDF reason is weight and the UI. | Both cells now follow `design.md` D1 and the findings assessment. |

## Group B — consistent with the end of Iteration 1, and more concrete

These can become scenarios or baseline requirements later (plan tasks T4 and T5). This review does not add those specs. **Recommendation**, not a decision: use ADDED against the future baseline, and do not treat the open decisions in group "left open" as requirements yet.

The part-to-letter check is a **fact** of this review: `part-tariff-row` is a child of `part-tariff-table` (`contains_subpart` `cs-tariff-row`); that table is a part of `doc-summary` (`contains_part` `cp-summary-tariff`); `doc-summary` is contained by `let-welcome` and `let-change` only. The clause about adding the reverse edge is a requirement, not a fact about the current file.

| AR-ID | Observation | Affected capability | Proposed change | Source |
|---|---|---|---|---|
| AR-02 | Relationships as items, including n-ary relationships and relationships on relationships, is design D1 and held at the end of Iteration 1. | metamodel | ADDED (baseline, T4) | Archived design D1; AR-02 |
| AR-03 | The first letter of a new group, the group and `member_of` are submitted together, or none of them becomes visible. The example model already requires one group per letter and at least one letter per group. | metamodel | ADDED (scenario) | AR-03; `examples/business-letter/model.yaml` `member_of`; plan T5 |
| AR-08 | Promoting the pending rename of `dev-lr-plug` performs zero connector writes, and corvia can name the stage, connector, external ID and proposed value before any write-back. What happens to the pending change itself is not this scenario; it stays open (T6). | synchronization | ADDED (scenario) | AR-08; `examples/smart-home/items.yaml`; plan T5 |
| AR-10 | An agent can read incoming relationships, items that lack a relationship, and a place for known gaps. Write access is later. Iteration 1 had YAML files and an agent check, not an API or MCP server (design D6, findings question 6). | not one of the four T4 capabilities (the plan's example change is `add-agent-read-access`) | ADDED | AR-10; findings question 6; `docs/findings/stage-1-agent-check.md` |
| AR-11 | The reference query from `part-tariff-row` returns `let-change` and `let-welcome`, once each, and still does if the reverse edge between the tariff table and its row is added. | metamodel | ADDED (scenario) | AR-11; `examples/business-letter/items.yaml`; findings, "Transitive connections"; plan T5 |
| AR-12 | A full backup taken after the rename is proposed in Test, and before promotion, restores the model, items, relationships, bindings, stage versions, history and that pending rename, and performs zero external writes. | not one of the four T4 capabilities | ADDED (scenario) | AR-12; plan T5 |
| AR-01 | A model change and the data corrections it requires are one write, rejected together if any item would still be invalid. Iteration 1 showed that three domains fit one meta-model. It did not show this write protocol. | metamodel | ADDED | AR-01 |
| AR-09 | UI, connectors, importers and agents use one documented, versioned API. Design D6 says agents read the YAML files and that an API comes later. | not one of the four T4 capabilities | ADDED | AR-09; archived design D6 |

## Group C — content disagreement or a new maintainer idea

**Open, to be added by quasipapa.** This agent has no maintainer disagreement and no new content idea to add. quasipapa noted changes that came to mind while reading the architecture requirements ([journal of 2026-11-28](../journal/2026-11-28-pr-review-and-openspec-transition.md), section 2.3). They belong in this table and go to plan task T5 or T6, not into this pull request. Points that are already marked open in the pull request are listed below and are not reclassified as disagreements.

| AR-ID | Observation | Affected capability | Proposed change | Source |
|---|---|---|---|---|
| — | *to be added by quasipapa* | | | |

## Left open — not decided here

### Maintainer decisions M1–M6

From the transition plan. Recommendations there stay recommendations.

| ID | Decision | Blocks |
|---|---|---|
| M1 | Where the rules for humans and agents live. Recommendation: `CONTRIBUTING.md` as the shared rulebook. | T1, if the file is to become that rulebook. The approval rule itself is already decided and is recorded. |
| M2 | How content acceptance is recorded per artifact type. Recommendation: the status table in `CONTRIBUTING.md`. | T1 and T2, for treating that table as agreed. The status column uses it as a proposal. |
| M3 | Where a pull request review goes. Recommendation: blocking points in the GitHub review, requirement points in `docs/reviews/`. | T2, for the agreed place. This file uses the proposed path. |
| M4 | Where the OpenSpec process is documented. Recommendation: `docs/process/openspec-workflow.md`. | T3. Not started. |
| M5 | Which Iteration 1 decisions D1–D9 and requirements are still valid. | T4. Not started. |
| M6 | Where quality requirements AR-14 to AR-19 live. Recommendation: keep them in the architecture requirements and point to them from `openspec/config.yaml`. | T3 and T5. Not started. |

### T6 decisions

Not started. Each stays open. ADR 0001 is not accepted.

| Order | Decision | Source |
|---|---|---|
| 1 | Accept ADR 0001, or revise it | ADR 0001 |
| 2 | License criterion for linked libraries, distributed images, and services the operator supplies | AR-18 |
| 3 | Confirm the volume and concurrency targets. AR-14 stays `Proposed`, not `Accepted`, until then. | AR-14 |
| 4 | Model boundaries and references across models | AR-04 |
| 5 | Unit of versioning and promotion; whether Development, Test and Production can live in separate installations | AR-05 |
| 6 | Pending changes on promotion; write-back targets per stage | AR-08 |
| 7 | Identity across sources: link or merge, and counting | AR-07 |
| 8 | Reference workload, latency targets, measurement boundary | AR-15 |
| 9 | Physical storage, after the experiment in 8 | ADR 0001, AR-11, AR-15 |

### Also not done

T3, T4, T5 and T7 are out of scope for this update. The journal entry T7 names already exists on `main` (`docs/journal/2026-11-28-pr-review-and-openspec-transition.md`) and was not rewritten.
