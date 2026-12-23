# Lombard

An AI pawnbroker game set in 1750s London, written in TypeScript. The design is in
`docs/plans/0011-lombard-ai-pawnbroker.md`; read the section you need, not the whole file.

## Rules for this repo

- **Secrets:** never read `.env` or print a key. The Claude and Voyage keys live only in `.env` (git-ignored) and CI
  secrets.
- **Data:** never commit Old Bailey data or anything derived from it (CC BY-NC 4.0). `data/` is git-ignored; the repo
  holds code and the download script only.
- **Money:** the game's money is whole pence, as integers, never floats. LLM spend is integer nano-dollars
  (`docs/adr/0001-llm-cost-in-nano-dollars.md`).
- **Models:** every model call uses Claude Haiku 5.5 (`claude-haiku-5-5`) unless an ADR says otherwise.
- **API calls in tests:** tests use the HTTP model fake and never call the real APIs. Evals that call the real APIs run
  only when the owner asks.
- **`learn/`:** this folder holds the owner's private study notes and exercises (git-ignored), and isn't part of the
  product.
  - Don't edit it unless asked.
  - When explaining a concept, you may point to the matching note there.

## Agent skills

### Issue tracker

None. This project opens no issues: the work is on `docs/scope.md`, and a new idea is a line under "Not built" there.
The old issues are closed; `gh issue view <number>` still shows one. `docs/agents/issue-tracker.md` describes the old
set-up, so don't follow it.

### Domain docs

Single context: `GLOSSARY.md` and `docs/adr/` at the root. See `docs/agents/domain.md`.

## Build order

- **Order:** the slices on `docs/scope.md`, from the top, one at a time. A slice is built with
  `/pipeline:implement scope`. There are no issues, and no `/to-spec` or `/to-tickets`.
- **Slice numbers:** the scope page has its own. The plan's are written "plan slice 5".
- **Nothing pulled forward:** a technique the plan schedules later (reranking, caching, a bigger model) stays under "Not
  built", even to fix a poor number. Say which eval shows the need, and the owner decides.
- **Small first:** a slice starts on the sample sizes in section 12 of the plan and is scaled up only after its number
  exists.
- **Mode by kind of code:** plumbing in `deliver`, AI logic in build-with-me. The stack card has the table.
- **Pipeline version:** held between milestones. Don't suggest updating the plugin; the owner decides when.

## Pipeline

Stack, commands, size and build mode: `docs/agents/stack.md`. This project is **small**: the plan is one page,
`docs/scope.md`.

- **Scope:** build only what has a row on the scope page. Anything else, however sensible, is proposed as a line
  under "Not built" and stays out until the owner moves it.
- **Each slice:** `/pipeline:implement scope`. **Each PR:** `/pipeline:human-review <PR>`, then the human merges.
- **Design card:** `/implement` shows one screen before any code: a sketch, each part and its job, and the
  decisions that are yours. Nothing is built until you agree it.
- **Traces:** each PR comes with a short trace in `docs/traces/`. It opens with that card and what was built
  differently, and its command has already run. Read them in the order `docs/traces/README.md` gives;
  `/pipeline:trace run` runs them all again.
- **Simple means less behaviour, not fewer files.** Each file has one job. A plan, spec or ticket says what the work
  does; it never fixes a list or a number of files.
- **Tiny change** (one idea, easy to redo): make it, then open a PR.
- **Not used here:** `/grill-with-docs`, `/to-spec` and `/to-tickets`. They belong to the full size;
  `/pipeline:setup-project size` switches.
- **Between phases:** start each command in a fresh session (`/clear`). End each phase by naming the next command.
