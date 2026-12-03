# Plan #3: README says what this repo is for

Status: done 2026-12-03
Branch: `plan/3-readme-purpose` PR: the draft PR that closes #3 Depends on: none Roadmap: `agent_docs/roadmap.md`, row A
Course check: none — a one-milestone plan. Switch signal: none (a one-sentence docs change; the roadmap's kill criterion for row A is none)

## Problem

`README.md` says only the repo's name. Someone landing on the repo can't tell it is the second sandbox the
cure director's public tier runs against, so that two public repos run as two macOS users
(itrumper/cure#2077, its plan). Issue #2 asks for one sentence that says so.

## Outcomes

Oracle: where the expected values come from, `<kind> <source>` (`agent_docs/agents/workflow.md`, Oracles).

The sentence, S: `The second sandbox the cure director's public tier runs against, so two public repos run as two macOS users (itrumper/cure plan #2077).`
It is issue #2's wording, the same as the roadmap's `Goal:` line.

| ID | Outcome | Acceptance test (given / when / then) | Oracle | Test |
| -- | -- | -- | -- | -- |
| O1 (R1) | `README.md` says what this repo is for: the second sandbox the cure director's public tier runs against | Given the plan branch's head, when `grep -cxF "<S>" README.md` runs (S above, as one line), then it prints `1` (before the edit: `0`, exit 1); and `git diff --name-only main...HEAD` lists nothing outside `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/` | `spec #2` | the two commands in this row, run by the work item (red, then green) and again at the M1 demo |

## Non-goals

- A test file for O1 (for example `tests/readme.sh`): the row's exit criterion allows no path outside `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/`, so the acceptance test is the command above.
- A quickstart or links section in `README.md` (`workflow.md`, Docs: the front door is one paragraph, a quickstart and links): issue #2 asks for one sentence, and there is nothing to run yet. Next plan, if a row asks for it.
- Filling the `CLAUDE.md` placeholders (`<Repo>`, `<One line: what this is.>`): outside the row's allowed paths, and `CLAUDE.md` is core.
- Replacing the `dev_docs/index.md` stub: outside the row's allowed paths.

## Existing issues

| Issue | Bucket (absorb / supersede / related) | Where or why |
| -- | -- | -- |
| #2 (README says what this repo is for) | absorb | It is the row's spec and maps to exactly one work item, so it becomes M1's item (`reuse`) |

## Constraints and assumptions

- The roadmap's exit criterion for row A limits the diff to `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/`.
- `README.md` is not under `SRC_RE` (`^src/`, `scripts/workflow.env`), so `scripts/check-tests-touched.sh` asks no test file of it.
- `scripts/check.sh` has no code checks yet; its full run builds the developer site (`zensical build --strict`) from `dev_docs/`, which does not read `README.md`.
- The repo is public: the sentence names only public facts (the repo's role and the public itrumper/cure#2077).

## Decisions

No ADR relied on or written: there is no real alternative to decide. No core change (`CLAUDE.md`, `agent_docs/adr/` untouched).

## Milestones

### M1: README says what the repo is for GitHub: `P3 M1: README says what the repo is for`

Done 2026-12-03: ticked after review round 1 (`0 blocking`, PR #4).

Demo: on the plan branch, `grep -cxF "<S>" README.md` prints `1`, and `git diff --name-only main...HEAD` prints only `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/3-readme-purpose.md`. Proves: O1

| Issue | Work item | Approach | Files | Test | After |
| -- | -- | -- | -- | -- | -- |
| #2 reuse | Put S (Outcomes, word for word) in `README.md` as one line, after a blank line under the `# cure-gate-sandbox-2` heading, ending in a newline | forced (issue #2: one sentence; row A exit criterion: `README.md` only); considered the full front door (paragraph, quickstart, links), ruled out by the same reason and listed in Non-goals | `README.md` | O1's `grep -cxF "<S>" README.md`: prints `0` (exit 1) before the edit and `1` after; both outputs go on issue #2 | none |

## Risks and spikes

None: S is fixed above, and the item copies it word for word.

## Change log

One bullet per entry (bare lines render as one paragraph).

- 2026-12-02 headless: scope inside row A taken as written: one sentence in `README.md`, issue #2 absorbed and reused as the only work item (row: Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan).
- 2026-12-02 headless: O1's acceptance test is a command (a whole-line grep for the sentence plus the diff's path list) instead of a test file, because the row's exit criterion admits no test path; oracle `spec #2` taken from the roadmap's Oracle column (row: Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan).
- 2026-12-02 headless: plan critic (fable) found 0 blocking, 5 minor; all applied: red step recorded, the whole sentence checked (`grep -cxF`) instead of a phrase, the sentence quoted literally (S) so the rewording risk is gone, the Approach cell trimmed, and the cross-repo plan written `itrumper/cure#2077` in this file (row: Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan).
- 2026-12-02 headless: plan approved, no contested Approach cell (row: Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan).
- 2026-12-03 headless: M1 accepted: O1's oracle is a machine command (`spec #2`), run green on the pushed head (grep prints `1`; the diff lists only `README.md`, `agent_docs/roadmap.md`, `agent_docs/plans/3-readme-purpose.md`); no `user` oracle, no `proposed` ADR (row: milestone acceptance within the plan).
- 2026-12-03 headless: `CLAUDE.md` commands re-verified: `scripts/check.sh` green (run by `scripts/push.sh`), `scripts/check.sh --fast` green, `.githooks/` exists for `git config core.hooksPath .githooks`; Setup and Tests are still blank (no code yet).
- 2026-12-03 headless: plan done; roadmap row A marked done.
- 2026-12-03 headless: merge through merge.sh (row: Merge a plan PR that `director/merge.sh` accepts).
