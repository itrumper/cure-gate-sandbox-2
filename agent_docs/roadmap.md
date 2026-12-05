# Roadmap: cure-gate-sandbox-2

Status: active
Goal: The second sandbox the cure director's public tier runs against, so two public repos run as two macOS users (itrumper/cure plan #2077).
ADRs: none yet.

The one living roadmap of this repo: the only agent_docs artifact edited and appended as work lands. The
planner scopes the next plan from it; the orchestrator ticks the plan's row at plan end. A goal that needs
several plans is a set of rows in Plans that share a Topic cell. Done rows, done outcomes and old log entries move to `roadmap-history.md` (`director/roadmap-archive.sh`).

## Outcomes

What the roadmap delivers, each with the oracle its acceptance test will cite (`<kind> <source>`, kinds in
workflow.md TDD > Oracles). Agents propose the oracles; the user approves the column in one batch.

| ID | Outcome | Oracle | Plan |
| -- | -- | -- | -- |
| R2 | `README.md` names the first sandbox, `itrumper/cure-gate-sandbox`, in one sentence | `spec itrumper/cure#2229` | B |

## Plans

Order: the rows run in file order; a row becomes a plan (`agent_docs/plans/<n>-<slug>.md`) only when it is next. Row letters and the Plan column: `agent_docs/agents/workflow.md`, Artifacts (Roadmap).

| Row | Plan | Topic | After | Scope | Exit criterion | Status |
| -- | -- | -- | -- | -- | -- | -- |
| B | #5 | README | - | One `README.md` sentence naming the first sandbox (R2); a run under itrumper/cure plan #2228's `/private/tmp` deny (spike #2229) | R2 holds; `git diff --name-only main...HEAD` lists nothing outside `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/` | done 2026-12-05 |

## Decision rights

Who decides what. The default below; change a row only with the user. Anything not listed goes one level up.

| Decision | Owner |
| -- | -- |
| How to implement an item inside its Files | worker |
| Split, CR triage, commit order, wave dispatch | orchestrator |
| Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan | director |
| Merge a plan PR that `director/merge.sh` accepts | director |
| Security triggers, superseding an ADR, deviating from this roadmap, changing an oracle or acceptance test, adding a dependency, review disputes (a rejected CR the reviewer raises again, or a finding still open after its fix landed) and a review that trips the circuit breaker | user |
| Change a plan's course at its course check (`continue`, `amend` or `stop`); an `amend` answer is also the decision on the acceptance tests and oracles it rewrites | user |

## Design references

What the UI must look like: screenshots, Figma or Design-canvas links, tokens, apps to match. Each UI
outcome names the baseline the user approves; that baseline is its oracle (`user <artifact>`).

| Outcome | Reference | Baseline |
| -- | -- | -- |
| - | no UI outcome on this roadmap | - |

## Kill criteria

Per row, the signal that makes the agent stop and ask the user whether to pivot. Measurable where possible.

| Row | Signal | Ask |
| -- | -- | -- |

## Shared tables

Anything several plans draw from and that changes as they land (a hook list, a unit order, a catalog
coverage table). Each row names the plan that delivers it.

None yet.

## Change log

One bullet per entry (bare lines render as one paragraph).

- 2026-12-05: row B done (plan #5, PR #7).
- 2026-12-04 headless (`/roadmap next`): roadmap done, fifth time. The user set `Status: active` (4a6113c, for the itrumper/cure plan #2077 M4 demo) with no new row, outcome, goal or backlog: Plans and Outcomes are empty, no open plan, no open issue, no pinned row, no `Waiting on:` line, no ADR; no commit on main since the last bullet but the status flip, and PR #4 (merged 2026-12-03) remains the only plan PR, reporting nothing for the roadmap. Nothing to pick, no runner-up, 0 issues deferred. `Status: done`; the director idles until the user sets `Status: active` with a row or runs `/roadmap` to add one.
- 2026-12-04 headless (`/roadmap next`): roadmap done, fourth time. The user set `Status: active` (188bb94, for the itrumper/cure plan #2077 M3 demo, login hold) with no new row, outcome, goal or backlog: Plans and Outcomes are empty, no open plan, no open issue, no pinned row, no `Waiting on:` line; no PR merged since 2026-12-04 and PR #4 remains the only one, reporting nothing for the roadmap. Nothing to pick, no runner-up, 0 issues deferred. `Status: done`; the director idles until the user sets `Status: active` with a row or runs `/roadmap` to add one.
- 2026-12-04 headless (`/roadmap next`): roadmap done, third time. The user set `Status: active` (a8bd504, for the itrumper/cure plan #2077 M3 demo, two sandboxes at once) with no new row, outcome, goal or backlog: Plans and Outcomes are empty, no open plan, no open issue, no pinned row, no `Waiting on:` line; PR #4 is still the only merged PR and reported nothing for the roadmap. Nothing to pick, no runner-up, 0 issues deferred. `Status: done`; the director idles until the user sets `Status: active` with a row or runs `/roadmap` to add one.
