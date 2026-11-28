# Plan: From Iteration 1 to Iteration 2

> **Status:** Draft (2026-11-28)
> **Owner:** quasipapa · **Co-maintainer:** gp
> **Drafted by:** Claude (AI agent)
> **Audience:** Humans and AI agents working on `corvia-lab/corvia`

This plan lists the work needed to close Iteration 1 cleanly in OpenSpec, review PR #3 (architecture requirements and ADR 0001), and start Iteration 2. Each task gives its inputs, outputs, acceptance criteria and the decisions that only the maintainers can make.

---

## 0. Context for agents

Read these first:

- `AGENTS.md`: the rules for all agents. Everything in the repository is written in English. AI proposes, people decide.
- `openspec/config.yaml`: the schema is `spec-driven`. The `context:` field is still empty.
- `openspec/changes/archive/2026-11-23-stage-1-metamodel-exploration/`: the archived Iteration 1 change. It has `skip_specs: true`, and decisions D1–D9 are in `design.md`.
- `openspec/specs/`: **empty**. No requirement from Iteration 1 is recorded as a main spec.
- `spec/metamodel/`: the de facto Iteration 1 specification (README and JSON Schemas). It sits outside OpenSpec.
- `docs/findings/stage-1-findings.md` and `docs/findings/stage-1-agent-check.md`: the results of Iteration 1.
- PR #3, branch `architecture-requirements` by gp:
  - `docs/architecture/architecture-requirements.md` with AR-01 to AR-19, status *Draft*.
  - `docs/architecture/decisions/0001-generic-core-model.md`, status *Proposed*.
  - The ADR convention in `AGENTS.md`.
  - The new terminology in the README: *iteration* and *stage* are separate terms (see below).
  - Links to the archived change replaced by permalinks to commit `c445a5f`.

**Terminology.** This plan uses the terms as defined in the README (PR #3):

| Term | Meaning |
|---|---|
| **Iteration** | One research and development cycle of the project (Iteration 1, Iteration 2, …). |
| **Stage** | One of Development, Test or Production in a corvia installation. A stage never means an iteration. |
| **Promotion** | Transfer of a version from Development to Test or from Test to Production after explicit approval. |

Documents written before 2026-11-26 still say "stage 1" for Iteration 1. They are kept as written. File and folder names such as `stage-1-findings.md` or the archived change `2026-11-23-stage-1-metamodel-exploration` keep their names, because renaming them would break links. New documents, names and changes use "iteration" only, e.g. `baseline-iteration-1-specs`.

**Known environment limits** seen in agent sessions:

- The OpenSpec CLI may not be installed. If so, the change structure is written by hand and must be checked with `openspec validate` by someone who has the CLI.
- GitHub API access may be missing, which means PR comments cannot be read.
- Ask before pushing. Changes go through pull requests, never directly to `main`.

---

## 1. Decisions needed from the maintainers

Agents prepare these decisions. quasipapa and gp make them. Each item names the task it blocks.

| ID | Decision | Proposal (recommendation) | Blocks |
|---|---|---|---|
| M1 | Where do the rules for humans *and* agents live? | Create `CONTRIBUTING.md` as the shared rulebook, which GitHub shows in PRs. `AGENTS.md` links to it and says agents must follow it. Today `AGENTS.md` addresses agents only. | T1 |
| M2 | How is content acceptance recorded per artifact type? | See the status model in T1. | T1, T2 |
| M3 | Where does a PR review go? | Points that block approval go in the GitHub PR review. Points that lead to requirement changes go in `docs/reviews/YYYY-MM-DD-pr-<n>-<topic>.md`, because they feed T5. | T2 |
| M4 | Where is the OpenSpec process documented? | `docs/process/openspec-workflow.md`, plus a new row in the documentation table of `AGENTS.md`. | T3 |
| M5 | Which Iteration 1 decisions (D1–D9) and requirements are still valid? | Go through them one by one with the candidate list from T4. | T4 |
| M6 | Where do quality requirements live (AR-14 to AR-19: volume, latency, Docker, licenses, stack)? | Keep them in the architecture requirements document and reference them from `openspec/config.yaml` → `context:`. Functional ARs become OpenSpec requirements. | T3, T5 |

---

## 2. Tasks

Order: T1 → T2 → T3 → T4 → T5. T6 runs alongside T5. T7 runs throughout.

### T1: Document what a PR approval means

**Goal:** A PR approval confirms consistency, not content. Content acceptance is recorded only through status fields.

**Decision to record (made by quasipapa, 2026-11-28):**

> Approving a pull request does **not** mean agreeing with its content, such as accepting an ADR or a requirement. Content acceptance is recorded only through the status of the artifact.

**Rationale to record:**

- We work iteratively and refine as we go. A PR does not have to deliver the final content.
- A PR must be consistent with the state it was built on.
- Separating "merge" from "accept" keeps PRs small and lets drafts land early, so both maintainers and agents can build on them.
- Content decisions stay visible and traceable in the artifacts themselves, not hidden in PR approvals ("AI proposes, people decide").

**Approval criteria for a PR (checklist):**

1. It is consistent with the base it was built on. References are correct, and frozen or archived content is cited by permalink.
2. It is internally consistent: IDs, cross-references and links resolve.
3. Status lines are honest. Anything not decided is *Draft* or *Proposed*.
4. Open questions are marked as open decisions and not decided silently.
5. It follows `AGENTS.md`: English, sources cited, facts, assumptions and recommendations separated, AI contribution visible, no secrets or private network details.
6. CI passes (validation, tests, diagram workflow).

Not required: final content, or agreement with every proposal.

**Status model (proposal for M2):**

| Artifact | Proposed / in progress | Accepted | Later |
|---|---|---|---|
| ADR | `Proposed` | `Accepted (YYYY-MM-DD, quasipapa, gp)`, set in its own small commit or PR | `Superseded by NNNN` or `Rejected` |
| Architecture requirement (AR-nn) | `Proposed`, or `Open decision` | `Accepted` per requirement, as a status column in the overview table | `Superseded` |
| OpenSpec requirement | delta spec in `openspec/changes/<change>/` | archived, which merges it into `openspec/specs/` | modified or removed by a later change |
| Draft, finding, journal | status line (`Draft`, …) | — | — |

**Outputs:**

- `CONTRIBUTING.md` with the sections "Reviews and approvals" and "Status of artifacts".
- A link from `AGENTS.md`.
- The status column in the AR overview. This can be done in T2 or in a follow-up PR.

**Note:** PR #3 also edits `AGENTS.md`, so expect a small merge conflict in the documentation table.

**Acceptance:** Both maintainers approve, and the status model is agreed (M1, M2).

### T2: Review PR #3

**Goal:** Approve PR #3 under the T1 criteria and collect the content points that lead to requirement work.

**Steps:**

1. Check the PR against the T1 checklist. In particular:
   - Commit `c445a5f` is reachable from `main`, and the permalinks resolve.
   - The terminology is applied consistently: *iteration* for project cycles, *stage* only for Development, Test or Production. Older documents are left as written, as the README says.
   - Every reference to D1–D9 and to the findings matches the archived text.
   - The new `AGENTS.md` rows are consistent with T1.
2. For each AR and for ADR 0001, sort the points into three groups:
   - **(A) Blocks approval:** an inconsistency, an error or a wrong status.
   - **(B) Consistent with the end of Iteration 1, but implies new or more concrete requirements:** for example the examples in AR-03, AR-08, AR-11 and AR-12, which can become scenarios.
   - **(C) Content disagreement or a new idea from a maintainer:** this goes to T5 or T6, not into this PR.

**Outputs:**

- A GitHub review with the (A) points. Approve once they are fixed.
- `docs/reviews/2026-11-28-pr-3-architecture-requirements.md` with:
  - The result: approved / changes requested, and the open points needed for approval.
  - A table of (B) and (C) points: AR-ID, observation, affected capability, proposed change (ADDED or MODIFIED), source.

**Acceptance:** PR #3 is merged with ADR 0001 still *Proposed*. The review file is merged.

### T3: Document the OpenSpec process for Iteration 1 → 2

**Goal:** Describe the process once, so humans and agents follow the same steps.

**Content of `docs/process/openspec-workflow.md`:**

- **Main specs are the source of truth.** They are changed only through changes with delta specs (ADDED, MODIFIED, REMOVED) and archiving.
- **Archived changes are never edited.** Cite them by permalink.
- **`skip_specs` is allowed for exploration changes only.** The rule: a change that ends with requirements that keep holding must add them as specs before it is archived. If that was missed, add a baseline change. That is the lesson from Iteration 1.
- **Update or new change:** update the change when the intent is the same; start a new change when the intent changes.
- **Where decisions go:**
  - Decisions that last and cut across changes → ADR in `docs/architecture/decisions/`.
  - Decisions for one change → that change's `design.md`, linking to the ADRs it relies on.
- **How the documents relate:** architecture requirements, ADRs and OpenSpec specs, and which one references which.
- **Steps for the transition:** T4 (baseline) → T5 (Iteration 2 changes).

**Also:**

- Fill `openspec/config.yaml` → `context:` with a pointer to the architecture requirements and ADRs, the rule to write in English, and a reference to `AGENTS.md` and `CONTRIBUTING.md`.
- Add the `docs/process/` row to the documentation table in `AGENTS.md`.

**Acceptance:** Both maintainers approve. The contents of `config.yaml` work with the OpenSpec skills in `.agents/skills/`.

### T4: Requirements baseline (end of Iteration 1)

**Goal:** Record the Iteration 1 requirements that are still valid as main specs. This is the baseline for Iteration 2.

**Steps:**

1. Collect candidates from the archived `proposal.md` and `design.md` (D1–D9), from `spec/metamodel/` and from the findings.
2. **Leave out content that only applied to the prototype:**
   - static pages only
   - write-back only simulated
   - no versioning, permissions or audit (these were scope limits of Iteration 1, not requirements)
3. Produce a candidate list for M5: requirement, source, proposed "keep / drop / change". The maintainers decide.
4. Create the change `openspec/changes/baseline-iteration-1-specs/`:
   - `proposal.md` explaining the retroactive baseline (`skip_specs` was used in Iteration 1, see T3).
   - Delta specs with **ADDED only** for the capabilities `metamodel`, `presentation`, `source-binding` and `synchronization`. Each requirement uses SHALL and has at least one scenario.
   - `tasks.md` with the follow-ups only: run `openspec validate`, update references.
   - No `design.md`, or one that only links to the archived design.
5. Run `openspec validate` (strict, if the installed CLI offers it).
6. After approval, archive the change, which fills `openspec/specs/`.

**Acceptance:** `openspec/specs/<capability>/spec.md` exists for all four capabilities, and both maintainers have approved the content.

### T5: First Iteration 2 changes (added to the original list)

**Goal:** Bring in quasipapa's changed and new requirements and the (B) and (C) points from T2.

**Steps:**

- One OpenSpec change per coherent topic, for example `add-versioning-and-promotion` or `add-agent-read-access`. Use **MODIFIED** against the baseline and **ADDED** for new requirements.
- Turn the AR examples into scenarios: atomic letter and group creation (AR-03), promoting a pending rename (AR-08), the part-to-letter query (AR-11), the backup restore (AR-12).
- Update references: the architecture requirements and the ADR point to `openspec/specs/...` for requirements and keep permalinks to D1–D9 for their rationale.

**Depends on:** T4 being archived, and T6 for changes that need an architecture decision first.

### T6: Work through the open decisions

**Goal:** One ADR per open decision. Each ADR lists the options, walks through the example given in the AR, makes a recommendation and states the consequences. The maintainers accept it under the T1 status model.

| Order | Decision | Source | Type |
|---|---|---|---|
| 1 | Accept ADR 0001 (generic core model), or revise it | ADR 0001 | ADR acceptance |
| 2 | License criterion: linked libraries, distributed images, services supplied by the operator | AR-18 | ADR 0002 |
| 3 | Confirm volume and concurrency targets | AR-14 | Confirm the requirement (no ADR) |
| 4 | Model boundaries and references across models | AR-04 | ADR |
| 5 | Unit of versioning and promotion; whether the stages (Development, Test, Production) can live in separate installations | AR-05 | ADR (decide together with 6) |
| 6 | Pending changes on promotion; write-back targets per stage (Development, Test, Production) | AR-08 | ADR (together with 5) |
| 7 | Identity across sources: link or merge, and counting | AR-07 | ADR |
| 8 | Reference workload, latency targets, measurement boundary | AR-15 | Confirm the requirement, then run an experiment |
| 9 | Physical storage | ADR 0001, AR-11, AR-15 | ADR, after the experiment in 8 |

**After each acceptance:**

- Update the AR status.
- If requirements change, create an OpenSpec change (T5).

### T7: Journal entry (throughout)

`docs/journal/2026-11-28-pr-review-and-openspec-transition.md` covers what we learned about review and approval semantics, the gap that `skip_specs` left and the retroactive baseline. Per `AGENTS.md`: insight, not operational detail.

---

## 3. Working rules for agents on this plan

- Work on one task per branch and one PR per task. Do not mix tasks.
- Prepare the decisions in section 1 and do not make them. Mark recommendations as recommendations.
- Do not edit archived OpenSpec changes.
- State in the PR description which task of this plan the PR implements.
