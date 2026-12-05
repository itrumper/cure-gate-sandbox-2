# Roadmap history

## Done rows

| Row | Plan | Topic | After | Scope | Exit criterion | Status |
| -- | -- | -- | -- | -- | -- | -- |
| A | #3 | README | - | One `README.md` sentence (R1). | R1 holds (`spec #2`); `git diff --name-only main...HEAD` lists nothing outside `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/` | done 2026-12-03 |
| B | #5 | README | - | One `README.md` sentence naming the first sandbox (R2); a run under itrumper/cure plan #2228's `/private/tmp` deny (spike #2229) | R2 holds; `git diff --name-only main...HEAD` lists nothing outside `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/` | done 2026-12-05 |

## Done outcomes

| ID | Outcome | Oracle | Plan |
| -- | -- | -- | -- |
| R1 | `README.md` says what this repo is for: the second sandbox the cure director's public tier runs against | `spec #2` | A |
| R2 | `README.md` names the first sandbox, `itrumper/cure-gate-sandbox`, in one sentence | `spec itrumper/cure#2229` | B |

## Done kill criteria

| Row | Signal | Ask |
| -- | -- | -- |
| A | none: a one-sentence docs change | - |

## Change log

- 2026-12-04 headless (`/roadmap next`): roadmap done, fourth time. The user set `Status: active` (188bb94, for the itrumper/cure plan #2077 M3 demo, login hold) with no new row, outcome, goal or backlog: Plans and Outcomes are empty, no open plan, no open issue, no pinned row, no `Waiting on:` line; no PR merged since 2026-12-04 and PR #4 remains the only one, reporting nothing for the roadmap. Nothing to pick, no runner-up, 0 issues deferred. `Status: done`; the director idles until the user sets `Status: active` with a row or runs `/roadmap` to add one.
- 2026-12-04 headless (`/roadmap next`): roadmap done, third time. The user set `Status: active` (a8bd504, for the itrumper/cure plan #2077 M3 demo, two sandboxes at once) with no new row, outcome, goal or backlog: Plans and Outcomes are empty, no open plan, no open issue, no pinned row, no `Waiting on:` line; PR #4 is still the only merged PR and reported nothing for the roadmap. Nothing to pick, no runner-up, 0 issues deferred. `Status: done`; the director idles until the user sets `Status: active` with a row or runs `/roadmap` to add one.
- 2026-12-03 headless (`/roadmap next`): roadmap done again. The user set `Status: active` (c818cca, for the itrumper/cure plan #2077 M3 demo) with no new row, outcome, goal or backlog: Plans and Outcomes are empty, no open plan, no open issue, no pinned row, no `Waiting on:` line; PR #4 (the only PR merged since the last bullet) reported nothing for the roadmap. Nothing to pick, no runner-up, 0 issues deferred. `Status: done`; the director idles until the user sets `Status: active` with a row or runs `/roadmap` to add one.
- 2026-12-03 headless (`/roadmap next`): roadmap done. No row left to pick (row A done: plan #3, PR #4, which reported nothing for the roadmap), no open plan, no open issue, 0 issues deferred, no runner-up. `Status: done`; the director idles until the user sets `Status: active` or runs `/roadmap`.
- 2026-12-03: row A done (plan #3, PR #4).
- 2026-12-02: first roadmap (user, by hand, for the plan #2077 M2 demo in itrumper/cure): R1 and row A (#2, one README sentence), next.

## Deferred

## Plans notes

## Row notes
