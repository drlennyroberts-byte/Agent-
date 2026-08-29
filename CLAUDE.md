# CLAUDE.md

Guidance for Claude Code and other AI assistants working in this repository.

## Repository status: empty

As of 2026-08-29 this repository (`drlennyroberts-byte/Agent-`) contains **no
code**. There are no commits, no branches, and no files other than this
document. There is no build system, no dependency manifest, no test suite, and
no CI configuration.

Everything below the "Project overview" heading is therefore a template. Do not
treat the placeholder sections as descriptions of real code — fill them in from
the actual repository once code exists, and delete any section that never
becomes relevant.

**If you are asked to describe this codebase and it is still empty, say so.**
Do not infer a stack from the repository name.

## Working agreements (these apply now)

### Branching and pushing

- Do all work on the designated feature branch, never directly on the default
  branch. Create the branch locally if it does not exist.
- Push with `git push -u origin <branch-name>`.
- On network failure, retry the push up to 4 times with exponential backoff
  (2s, 4s, 8s, 16s). Do not retry on non-network failures — read the error.
- Prefer fetching a specific branch: `git fetch origin <branch-name>`.
- Do not open a pull request unless explicitly asked.
- Never rewrite history (rebase, amend, force-push) on a branch someone else
  may have checked out.

### Commits

- Write commit messages that state what changed and why, in the imperative
  mood ("Add token refresh", not "Added" or "Adds").
- Keep commits scoped to one logical change.
- Do not include model identifiers or tooling names in commit messages, PR
  bodies, or code comments.

### Scope discipline

- Implement what was asked. Do not silently widen a change, add speculative
  abstractions, or refactor unrelated code.
- If a request is blocked or underspecified, finish everything that is not
  blocked and state plainly what was left out and why.
- Report failures honestly: if tests fail, show the output; if a step was
  skipped, say so.

## Project overview

<!-- Fill in once the project exists. -->

**Purpose:** _TBD — what this project does and who uses it._

**Language / runtime:** _TBD_

**Entry point:** _TBD — the file or command a newcomer should read first._

## Repository structure

<!--
Fill in as directories appear. Describe what each top-level directory is
responsible for, not just its name. Example shape:

- `src/` — application source
- `tests/` — test suite, mirroring `src/`
- `scripts/` — one-off and maintenance scripts
-->

_TBD — no directories exist yet._

## Development workflow

<!--
Record the exact commands, verified by running them. Do not copy commands from
another project's conventions.
-->

| Task | Command |
| --- | --- |
| Install dependencies | _TBD_ |
| Run the app locally | _TBD_ |
| Run tests | _TBD_ |
| Run a single test | _TBD_ |
| Lint | _TBD_ |
| Format | _TBD_ |
| Type check | _TBD_ |

Before pushing, run the repository's fast checks (lint, format, type check,
and the tests covering the changed code). One validated push beats three
speculative ones.

## Conventions

<!--
Document conventions only after observing them in the code. Match the
surrounding code's naming, comment density, and idiom rather than importing a
personal style.
-->

- **Code style:** _TBD — record the formatter and its config file once chosen._
- **Naming:** _TBD_
- **Error handling:** _TBD_
- **Testing:** _TBD — framework, file layout, and what a typical test looks
  like._
- **Configuration and secrets:** _TBD — never commit credentials, tokens, or
  `.env` files. Add them to `.gitignore` before the first commit that would
  otherwise pick them up._

## Architecture notes

<!--
Reserve this for things that are not obvious from reading a single file:
cross-cutting invariants, data flow between components, why a surprising
decision was made.
-->

_TBD_

## Maintaining this file

Update `CLAUDE.md` in the same change that invalidates it — a new build
command, a moved directory, a changed test runner. A stale instruction file is
worse than a short one, so prefer deleting a section over letting it drift.
