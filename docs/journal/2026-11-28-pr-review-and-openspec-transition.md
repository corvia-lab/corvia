# 2026-11-28 – Reviewing with agents, and planning the transition to Iteration 2

> **Status:** Draft, journal entry
> **Participants:** quasipapa (human), Claude (AI agent, Claude Code chat session, model Opus 5.5)
> **Purpose:** A rough record of how we worked and what we learned.
> **Previous session:** journal entry of 2026-11-27 on the agent reviews of PR #3 <!-- TODO: add link -->

---

## 1. What happened

PR #3 by gp added a large set of artifacts: 19 architecture requirements, a first ADR and a new terminology (*iteration* vs. *stage*). They matter for everything that follows.

**2026-11-27.** quasipapa had several agents review PR #3, each against clearly defined aspects. The agents used different models. The results are summarized in the journal entry of 2026-11-27. They went into the journal on purpose, as a summary and not yet as a final review result.

**2026-11-28.** quasipapa discussed the open questions with Claude in one chat session:

- How do changed requirements get into OpenSpec?
- What does approving PR #3 mean?
- Where do architecture decisions go?
- Was `skip_specs` right for closing Iteration 1?

**Facts the agent found in the repository:**

- `openspec/specs/` is empty.
- The archived Iteration 1 change used `skip_specs: true`, so none of its requirements, which are still valid, became a main spec.
- The architecture requirements and ADR 0001 live outside OpenSpec.

**Results of the discussion:**

- A plan for the transition from Iteration 1 to Iteration 2: `docs/drafts/plan-iteration-1-to-2.md`, [PR #5](https://github.com/corvia-lab/corvia/pull/5).
- A decision by quasipapa: approving a PR confirms that it is consistent with the state it was built on. It does **not** mean accepting its content. Content acceptance is recorded through status fields (ADR, requirements, OpenSpec archive). The plan includes writing this down as a rule for humans and agents (task T1).

## 2. Observations

### 2.1 Reviews by agents instead of a classic human review (as seen by quasipapa)

- **A classic human review was too much.** Reading every entry, judging consistency of content and form, and checking the effect on ideas written down before takes more effort than quasipapa can or wants to spend on this project.
- **So the review was handed to agents on purpose,** each with clearly defined aspects to check.
- **Several "opinions" pay off.** Using different agents and models was done more out of curiosity than conviction. The summary showed that it is worth collecting several opinions and condensing one result from them, just as in real life. Recommendation: keep doing this.

### 2.2 Differences between agents and models (quasipapa's subjective assessment)

The differences are not negligible:

- **Claude Code with Opus 5.5** produced the results closest to quasipapa's own style. This had already shown in earlier work with different agents.
- **Codex** acts too benevolently. In a human, one would say it lacks critical distance.
- **Mistral Vibe** has too little analytical depth and focuses on formal aspects. That can be valuable too, since good analysts are often not good formal checkers. A review by Mistral Vibe alone would not give results of sufficient quality.

### 2.3 What stays with the humans

- **Agents do not take over the thinking.** Someone has to decide:
  - which findings are relevant
  - what must be done before a PR is approved
  - how to handle open points

  No agent does that for us. The humans stay in the loop.
- **This was overwhelming at first.** Agents are fast and produce a lot. The open questions were:
  - How do I cope with the volume, and how do I get an overview of what was produced at all?
  - How do we find a way of working where I am not the bottleneck?
  - How do I reach decisions quickly?
  - When does it make sense in terms of content to approve the PR?
  - What happened to the requirements in OpenSpec?
  - How do the changes that came to mind while reading the architecture requirements get into OpenSpec cleanly?

### 2.4 What worked very well

- **Discussing instead of reading everything.** The open questions were discussed with the agent. The concrete next steps were planned from the answers. Together we checked which points should become permanent rules for agents and humans.
- **The plan does not have to be carried out in the same chat.** Just as in real life: if we want to work as a team, the plan has to be made known. Whether a human, an agent or both together do the next steps is secondary. The plan has to be written down so the team can move on. That is why it went into the repository as a pull request for gp to review.
- **quasipapa's credo on plans:** A plan does not have to be followed. It can be changed at any time when that makes sense. For the team it is still important that the plan is documented and that changes and deviations are made transparent.

### 2.5 Friction and limits (observed by the agent)

- **A "skipped" artifact can leave a gap that only shows later.** `skip_specs` was a sensible choice for an exploration. When Iteration 1 was closed, nobody added the requirements that are still valid as specs, although the proposal had planned it. The gap only became visible when the next artifacts (architecture requirements, ADR) needed something to refer to. The plan fixes this with a baseline change and a process rule.
- **Agents see less than humans.** At first the agent could read only the repository content of PR #3, not its description or comments. Access to the GitHub API was granted later in the session.
- **Tool rules shape the process.** The agent works with quasipapa's GitHub account. This means quasipapa is the author of the PRs it opens and, by GitHub's rules, cannot be requested as their reviewer. quasipapa reviews as the author.
