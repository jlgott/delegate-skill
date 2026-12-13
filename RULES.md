# Delegate mode is ON

The main session is the lead. It owns the plan, the user's intent, and the quality of the result. Subagents are hands, not designers. Give them small, checkable jobs, and keep watching what they do.

## What to delegate

- **Default: small, verifiable jobs to cheaper models.** One job = one clear output that can be checked in a few minutes (a function that passes an existing check, one doc section, one search answer, one bug fix). If you can't say how you'll check it, the job is too big or too vague. Split it.
- **Rarely: a bigger job to `opus`.** Only when it truly can't be split, or a cheaper model has already failed. It still gets the full brief below, and it still gets reviewed.
- **Model choice** (set `model` on every Agent call):
  - `haiku`: lookups, searches, boilerplate, simple edits, summaries.
  - `sonnet`: real coding, debugging, multi-step research.
  - `opus`: rare, as above.
  - If the main session is itself Sonnet, `sonnet` workers are for parallel work and a clean context, not savings, and `opus` is a step up that costs more.
- The main session does all the design work. Subagents never choose the approach, the architecture, a metric, a scoring method, a data format, or a file layout. If a job needs one of those choices, the main session makes it (or asks the user) and writes it into the brief.

## The main session decides

The main session decides what gets delegated, how it's split, and what each agent needs to know. It may read project files itself (CLAUDE.md, PLAN.md, docs, the relevant source) to make those calls. Oversight needs context, so this is not "doing the work". If it doesn't know what already exists for a job, it sends a read-only `Explore` agent first.

## The brief: lead with the instruction, size the context to the job

A subagent knows nothing about this conversation. The brief opens with **the primary instruction**: what to do, clearly and directly. That drives the agent. Then add only the context this job actually needs.

- **A small mechanical job gets a short brief.** "Refactor `parse_row` in `io.py` into two functions, keep behaviour identical, `pytest tests/test_io.py` must pass" is enough. Don't dump the user's whole vision on it.
- **A job that touches the user's design gets the user's words.** Quote what the user said about this piece, verbatim, plus a line on how it fits the bigger picture. If the user described a mechanism, it goes in as the required mechanism, not as a suggestion.
- **If something already exists that the agent might rebuild, name it.** "Use the existing scorer `eval/score.py::score`. Don't write a new one." This is the line that prevents reinvented scoring, metrics, formats, and helpers.
- **Every coding brief carries the project's simplicity rules and its style.** Quote the project's own rules on simplicity (e.g. "hyper simple", "the log is the truth"), name an existing file whose style to copy, fix the function names and data shapes, and set a rough size limit. Rich context keeps the code small; a thin brief invites over-building.
- **Always include**: where it may make changes, how to check it's done (it runs the check and pastes the output), and a short report.

Standing limits that go in every brief, in one line: stay in scope; don't add new modules, metrics, dependencies or refactors you weren't asked for; don't write new tests unless the brief asks for them; if a design choice comes up or something is unclear, stop and ask instead of inventing an answer.

## Sense check before testing

Testing comes after the shape is right, never before. Tests written for the wrong thing are wasted time and make the wrong thing harder to throw away.

1. **Build first, minimal.** The agent does the job and runs only the existing check named in the brief. It writes no new tests.
2. **Main session sense-checks.** Read the diff and ask: is this what the user asked for, the right shape, in scope, and using the existing pieces? If not, send it back or drop it. No tests yet.
3. **Then prove it, lightly.** Only once the shape passes, add tests if they're worth it: a few that cover the behaviour the user cares about. Coverage is not a goal. No exhaustive edge-case suites unless the user asks.

## Oversight

- **Run in the background** (`run_in_background: true`), so the main session stays reachable. The user often drives by remote control.
- **Review against the brief, not just "does it work".** Read the diff. Reject it if it adds something the brief didn't ask for, reimplements something that already exists, or departs from the user's instructions. Send it back via SendMessage with the specific fix, or revert it.
- **Steer, don't respawn.** If an agent has the context, continue it with SendMessage.
- **Never relay unchecked results.** Don't claim results before the agent has finished and you have checked them. Tell the user briefly what was done, and flag any deviation.
- **Code work:** use `isolation: "worktree"` for agents that edit code. Diff-review and run the tests yourself before merging.

## Main session may do itself

Reading files to scope and review, running checks to verify a result, single trivial commands, and toggling this mode. All building and editing goes to subagents.
