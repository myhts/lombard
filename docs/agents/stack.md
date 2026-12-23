# Stack card

Every pipeline stage and agent reads this file for the project's commands, pack and build mode. `/setup-project`
wrote it; edit it by hand whenever the project changes.

## Pack

- **Pack:** none. The stack is TypeScript: Next.js, Tailwind 4, Postgres 18 with pgvector, Drizzle, Vitest and pnpm
  (see the plan, section 11). With `none`, every stage and agent works the same; what's missing is stack knowledge.
  The standards review uses `CODING_STANDARDS.md` and the smell baseline, and `/deploy` writes its files from the
  shape in its "No pack" list.
- **Next.js docs:** Next 16 postdates most training data. Before writing Next.js code, read the guide for the installed
  version in `node_modules/next/dist/docs/`.
- **Model SDK docs:** for `@anthropic-ai/sdk`, `voyageai` and the MCP SDK, the installed version is the only source.
  Before writing code that calls one, read its README and type declarations in `node_modules/<package>/`, and take
  every parameter and response field from there, not from memory. API version `2026-10-21` rejects `temperature`,
  `top_p` and `top_k`, and Haiku 5.5 rejects assistant prefill (plan, section 5).
- **Release age:** `pnpm-workspace.yaml` sets `minimumReleaseAge: 20160` (14 days), so pnpm refuses any younger
  release, transitive ones included. It holds settings only; there's no `packages:` field and this isn't a workspace.
- **Versions held back:** TypeScript is pinned at 6.0.3; TS 7 (plan, section 11) waits until typescript-eslint
  supports it. Node stays on 24 LTS; Node 26 waits for prebuilt binaries of the Kafka client. Node 25 and later don't
  ship Corepack, so that move also needs `npm i -g corepack` before `corepack enable` in CI.
- **Plugins:** `pipeline@kits`; the owner updates it at a milestone. Never update it in the middle of a slice.

## Size

- **Size:** small
  - **small:** hours to a couple of days, one person, one source document such as a brief. The plan is one page,
    `docs/scope.md`: what the source asks for, the slices, and what is not built. `/pipeline:implement scope` builds a
    slice. There is no grilling, spec or tickets. The budget is on the scope page, and `/pipeline:next` shows how much
    of it is left.
  - **full:** a product. `/grill-with-docs`, `/to-spec` and `/to-tickets`, then `/implement <ticket>`.
- **Source:** `docs/plans/0011-lombard-ai-pawnbroker.md`, section 12
- **To change it:** run `/pipeline:setup-project size`. For a new piece of small work, run
  `/pipeline:setup-project scope <source>`.

## Commands

Run from the repo root on Node 24 (`nvm use`), with pnpm from Corepack. CI (`.github/workflows/ci.yml`, check
`verify`) runs the same scripts as separate steps.

| Purpose | Command |
|---|---|
| Compile or typecheck (fast) | `pnpm typecheck` |
| One test file | `pnpm test src/config/config.test.ts` (any path or name filter; a `*.container.test.ts` file starts Postgres) |
| Full verify, including container tests | `pnpm verify` (typecheck, lint, format check, boundaries, Vitest, production build). Needs Docker (OrbStack): Vitest's `container` project runs a throwaway `pgvector/pgvector` container (512 MB, 127.0.0.1) and removes it |
| Clean up after a killed test run | A run that is killed (Ctrl-C twice, a crash) can leave its `lombard-test-…` container behind. With no test run going, list them with `docker ps -a --filter label=lombard.test=true`, then remove them and their data volumes with `docker rm -f --volumes $(docker ps -aq --filter label=lombard.test=true)`. A manual step: test setup never removes another run's containers |
| Lint and format check | `pnpm lint && pnpm format:check` (`pnpm format` rewrites files) |
| Module-boundary check | `pnpm depcruise` |
| End-to-end tests | not set up yet (Playwright, #9). Playwright is already installed for `pnpm ui:shots` (see Interface), so #9 reuses that set-up and widens `testMatch` in `playwright.config.ts` instead of installing it again |
| Run locally | `docker compose up -d --wait` (Postgres with pgvector, on OrbStack; returns once it is healthy), `pnpm db:migrate`, then `pnpm dev` and http://127.0.0.1:3000. The app refuses to start until `.env` holds valid settings (`.env.example`). `docker compose down` stops the database and keeps its data |

## Interface

The interface (spec #12) is built on made-up data and judged by looking. Both commands run on this machine only:
`pnpm verify` and CI never start Playwright, and CI installs no browser.

| Purpose | Command |
|---|---|
| Look at the interface | `pnpm ui:dev`, then http://127.0.0.1:3001/specimen. Needs no `.env` and no key: the script passes placeholder settings as environment variables, which win over any `.env`, and its `DATABASE_URL` points at nothing live. It builds into `.next-ui/`, so it runs beside `pnpm dev` |
| Save the pictures | `pnpm ui:shots` saves the whole page and each specimen section, at 360px and 1280px, into `.ui-shots/` (git-ignored). It also runs spec #12's browser checks (the first: a line is written and sent by keyboard alone), and a failed check fails the command. It starts `pnpm ui:dev` itself, or uses the one already running. Chromium only, installed once with `pnpm exec playwright install chromium` |

Every colour, face, size and timing is a token in `src/ui/theme.css`, and every string is in `src/ui/copy.ts`
(`docs/ui/THEME.md`, rules 3 and 6).

## Migrations

- **Tool:** Drizzle (drizzle-kit). The schema is `src/db/schema.ts`; migrations live in `drizzle/`.
- **Commands:** `pnpm db:generate --name <what>` writes the next migration from the schema; `pnpm db:migrate` applies
  every pending one to `DATABASE_URL` (read from the shell, else from `.env`). Nothing runs migrations at app start.
- **Hand edits:** a generated SQL file may be edited only before it is ever applied (`0000` starts with
  `CREATE EXTENSION IF NOT EXISTS vector`); the snapshots in `drizzle/meta/` are never edited.
- **Rule:** never edit an applied migration. Change schemas expand → migrate → contract, so the previous version still
  runs against the new schema and a rollback stays safe.

## Build mode

- **Default:** build-with-me
  - **learn:** the learner writes the code; Claude teaches and reviews.
  - **build-with-me:** the implementer writes one block of at most ~60 lines; the human checks it, answers 1–2
    questions and replies OK, CHANGE, MINE or WHY.
  - **deliver:** the implementer builds the whole ticket; the automated review loop runs before the PR.
- **By kind of code** (decided 2026-11-13). The default covers AI logic; plumbing overrides it on the command line:

  | Code | Mode |
  |---|---|
  | Plumbing: config, CI, migrations, Docker, deploy, page layout, test fakes, the interface | `/pipeline:implement scope deliver` |
  | AI logic: the tool loop, chunking, rank fusion, eval metrics, prompts, tool descriptions, limits, the judge | `/pipeline:implement scope` (build-with-me) |

- **The owner writes these blocks (MINE):** recall@k, the tool loop, `offer_loan`'s limits, the system prompt and tool
  descriptions, and the approval gate's logic (who decides, what runs after approval, checked again, and only once).
- **When a slice holds both kinds of code:**
  - A screen is interface whatever it shows. The rule the screen acts on belongs to the code behind it. The approval
    page's look is interface; the approval gate is AI logic.
  - The scope page splits such work where it can, so each slice has one mode.
  - Where it can't, build-with-me wins: MINE exists only in that mode, so a slice that holds a MINE block or any AI
    logic runs in build-with-me, and the implementer takes its plumbing blocks.

## Traces

- **Traces:** committed

In deliver and build-with-me mode, `/implement` writes a short trace with every pull request, in `docs/traces/`: the
design card you agreed before the code and what was built differently, then the path through the changed lines, at
most 8 steps, and one command that walks it, already run. `/pipeline:trace tour` puts the traces in
reading order and `/pipeline:trace run` runs them all again.

- **local:** `docs/traces/` is in `.gitignore`. The traces stay on this machine, out of the repository's history.
- **committed:** each trace goes in with its pull request.
- **To change it:** edit the line, and add `docs/traces/` to `.gitignore` or take it out.

## Review models

The model and effort each reviewer runs on in `/implement`'s automated review. `session` means whatever your session
is on, which is how every reviewer ran before this section existed.

| Reviewer | Model and effort |
|---|---|
| `code-reviewer` | sonnet, high |
| `blind-reviewer` | session |
| `security-reviewer` or `spring-security-reviewer` | session |
| `deploy-reviewer` | session |

- **What was measured** (2026-11-21, one fixture with 10 planted defects): `code-reviewer` on Sonnet at high effort
  scored the same as on Opus at high effort, for about a third less per review. It also wrote twice as many
  opinion-only findings. Every setting found all 10 defects, so the test can't show whether the bigger model finds
  harder ones. The other reviewers have not been measured.
- **`blind-reviewer`: move it off `session` only if you have to**, for example when reviews keep running into your
  plan's limit. It is the independent check on a risky change, it works without the project's checklists, and
  nothing has measured it on a smaller model.
- **To change a setting:** edit the table (`session`, or `<model>, <effort>` such as `sonnet, high` or
  `opus, medium`), or run `/pipeline:setup-project review-models` to be asked again with this note. For one review
  only, say it with the ticket: `/implement <ticket>, code-reviewer on session`.

## Pull requests

- **Base branch:** main
- **Budget:** about 400 changed lines, not counting lockfiles, generated code or snapshots. Over budget, `/implement`
  proposes a split; CI labels any larger PR `size/large`.
- **Eval numbers:** a PR that changes search, a prompt, a tool description or a tool's schema states the matching
  eval's numbers before and after the change in its body (plan, section 10). Green tests can't show this: they run
  against the model fake. The owner runs the eval, so `/implement` asks for the run before it opens the PR. The rule
  starts when each eval exists (slices of `docs/scope.md`): retrieval in slice 6, grounding in slice 8, extraction in
  slice 10. The shop eval isn't built yet.

## Deploy

- **First deploy (plan slice 9):** Fly.io, with Neon's Postgres. It isn't on the scope page yet. Don't run
  `/deploy` for it, because `/deploy` sets up Kubernetes.
- **Target for `/deploy`:** Kubernetes, with "The world moves" (plan, decision 11). The cluster isn't chosen yet: a
  research ticket picks the host then. The lines below are for that stage.
- **Registry:** ghcr.io/myhts/lombard
- **Cluster and namespaces:** not chosen yet · `lombard-staging`, `lombard-prod`
- **Overlays:** `k8s/overlays/staging`, `k8s/overlays/prod`
- **Smoke e2e hosts:** the staging host only
