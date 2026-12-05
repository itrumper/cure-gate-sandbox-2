# Plan #5: README names the first sandbox

Status: done 2026-12-05
Branch: `plan/5-readme-first-sandbox` PR: the draft PR that closes #5 Depends on: none Roadmap: `agent_docs/roadmap.md`, row B
Course check: none — a one-milestone plan. Switch signal: none (a one-sentence docs change; the roadmap names no kill criterion for row B)

## Problem

`README.md` says this repo is the second sandbox of the cure director's public tier, but not which repo is
the first. A reader can't find its sibling, `itrumper/cure-gate-sandbox`, from here. Roadmap row B asks for
one sentence that names it (R2, spec itrumper/cure#2229). The row runs under itrumper/cure#2228's
`/private/tmp` deny; no outcome here measures it.

## Outcomes

Oracle: where the expected values come from, `<kind> <source>` (`agent_docs/agents/workflow.md`, Oracles).

The sentence, S: `The first sandbox is itrumper/cure-gate-sandbox.`
It is R2's wording in the roadmap (`README.md names the first sandbox, itrumper/cure-gate-sandbox, in one sentence`), cut to the sentence itself.

| ID | Outcome | Acceptance test (given / when / then) | Oracle | Test |
| -- | -- | -- | -- | -- |
| O1 (R2) | `README.md` names the first sandbox, `itrumper/cure-gate-sandbox`, in one sentence | Given the plan branch's head, when `grep -cxF "<S>" README.md` runs (S above, as one line), then it prints `1` (before the edit: `0`, exit 1); and `git diff --name-only main...HEAD` lists nothing outside `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/` | `spec itrumper/cure#2229` | the two commands in this row, run by the work item (red, then green) and again at the M1 demo |

## Non-goals

- A test file for O1 (for example `tests/readme.sh`): the row's exit criterion allows no path outside `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/`, so the acceptance test is the command above.
- A link to the first sandbox (`[...](https://github.com/...)`): R2 asks that the README name it; a bare `owner/repo` name is enough, and a link adds a second form to check. Next plan, if a row asks for it.
- Measuring or reporting on the `/private/tmp` deny itself (spike itrumper/cure#2229): the spike lives in itrumper/cure; this row is the run it watches, not its write-up. What this run saw goes in the Constraints below only.
- Filling the `CLAUDE.md` placeholders, or the README's quickstart and links (`workflow.md`, Docs): outside the row's allowed paths, and `CLAUDE.md` is core.

## Existing issues

| Issue | Bucket (absorb / supersede / related) | Where or why |
| -- | -- | -- |
| none | - | No open issue in this repo (issue-context.sh, 2026-12-04); #2 closed with plan #3 |

## Constraints and assumptions

- The roadmap's exit criterion for row B limits the diff to `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/`.
- `README.md` is not under `SRC_RE` (`^src/`), so `scripts/check-tests-touched.sh` asks no test file of it.
- `scripts/check.sh` builds the developer site from `dev_docs/`, which does not read `README.md`.
- The repo is public: S names only a public repo.
- Under the `/private/tmp` deny, `mktemp` without `TMPDIR` lands in `/var/folders/.../T/` and works; this run kept its scratch files there. The harness's own write to `/tmp/claude-*-cwd` fails after every Bash call (`permission denied`, exit 1) though the command itself ran: a worker must read a command's own output, not the tool's exit code, until itrumper/cure#2229 settles it.
- Under the deny, zsh heredocs fail (`can't create temp file for here document`): bodies and scripts go through files written with the Write or Edit tool, never `<<EOF`.
- The first sandbox's name is `itrumper/cure-gate-sandbox`, as the roadmap's R2 and its Oracle column (spec itrumper/cure#2229) say. This public repo's run can't read that issue (the headless hook allows only this repo's issues), so the roadmap row is the spec as given; `git ls-remote https://github.com/itrumper/cure-gate-sandbox HEAD` printed a sha (exit 0) on 2026-12-04, so the repo exists under that name. The item re-runs it; a failure is its stop condition.
- The plan branch does not run `director/roadmap-archive.sh`: it writes `agent_docs/roadmap-history.md`, outside the row's allowed paths. The exit criterion's `git diff --name-only main...HEAD` is run again after the plan's done commit and its output logged.

## Decisions

No ADR relied on or written: there is no real alternative to decide. No core change (`CLAUDE.md`, `agent_docs/adr/` untouched).

## Milestones

### M1: README names the first sandbox GitHub: `P5 M1: README names the first sandbox`

Done 2026-12-05: ticked after review round 1 (`0 blocking`, PR #7).

Demo: on the plan branch, `grep -cxF "The first sandbox is itrumper/cure-gate-sandbox." README.md` prints `1`, and `git diff --name-only main...HEAD` prints only `README.md`, `agent_docs/roadmap.md` and `agent_docs/plans/5-readme-first-sandbox.md`. Proves: O1

| Issue | Work item | Approach | Files | Test | After |
| -- | -- | -- | -- | -- | -- |
| #6 | Put S (Outcomes, word for word) in `README.md` as its own line, directly under the existing purpose sentence (no blank line, so the two render as one paragraph), ending in a newline | next line, same paragraph, because O1's whole-line grep (`grep -cxF`) needs S alone on its line and plan #3's O1 greps the purpose sentence the same way, while `workflow.md`, Docs keeps the front door to one paragraph; considered appending S to the purpose sentence (breaks both greps) and a second paragraph after a blank line (splits the front-door paragraph) | `README.md` | O1's `grep -cxF "The first sandbox is itrumper/cure-gate-sandbox." README.md`: prints `0` (exit 1) before the edit and `1` after; plan #3's O1 grep of the purpose sentence (`agent_docs/plans/3-readme-purpose.md:17`, `grep -cxF` of that line) still prints `1`; `git ls-remote https://github.com/itrumper/cure-gate-sandbox HEAD` exits 0 (else stop); all outputs go on the issue | none |

## Risks and spikes

None: S is fixed above, and the item copies it word for word.

## Change log

One bullet per entry (bare lines render as one paragraph).

- 2026-12-04 headless: scope inside row B taken as written: one sentence in `README.md`, one work item, no open issue to bucket (row: Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan).
- 2026-12-04 headless: S fixed as `The first sandbox is itrumper/cure-gate-sandbox.`, R2's wording cut to a sentence; O1's acceptance test is a command (a whole-line grep plus the diff's path list) because the row's exit criterion admits no test path; oracle `spec itrumper/cure#2229` taken from the roadmap's Oracle column (row: Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan).
- 2026-12-04 headless: plan critic (fable) found 0 blocking, 6 minor; all applied: S goes on the next line in the same paragraph (no blank line), the cross-repo plan written itrumper/cure#2228, a Constraint keeps `roadmap-archive.sh` off the branch and re-runs the diff check after the done commit, the Problem no longer claims the `/tmp` deny as a result, the sandbox name checked with `git ls-remote` (exit 0 today; the item's stop condition rather than a course switch signal, since a one-milestone plan has no course check), and the Test cell spells out both greps (row: Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan).
- 2026-12-04 headless: plan approved, no contested Approach cell (row: Choose, add or reorder rows (`/roadmap next`), milestone acceptance within the plan).
- 2026-12-05 headless: M1 accepted: O1's oracle is a machine command (`spec itrumper/cure#2229`), run green on the pushed head (grep prints `1`; the diff lists only `README.md`, `agent_docs/roadmap.md`, `agent_docs/plans/5-readme-first-sandbox.md`); no `user` oracle, no `proposed` ADR (row: milestone acceptance within the plan).
- 2026-12-05 headless: `CLAUDE.md` commands re-verified on the pushed head: `scripts/check.sh` (start, and the full gate in each `scripts/push.sh`) and `scripts/check.sh --fast` both green (`no code yet`); Setup and Tests are still blank placeholders, left alone (core, a Non-goal).
- 2026-12-05 headless: plan done; roadmap row B marked done (row: milestone acceptance within the plan).
- 2026-12-05 headless: merge through merge.sh (row: Merge a plan PR that `director/merge.sh` accepts).
