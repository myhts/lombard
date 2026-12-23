# Scope: Lombard's AI core

The plan for this piece of work, on one page. `/setup-project` drafted it from the source and the owner cut it.
`/pipeline:implement scope` builds from it, one slice at a time. Edit it by hand when the work changes.

- **Source:** `docs/plans/0011-lombard-ai-pawnbroker.md`, section 12
- **Budget:** 40 days
- **Started:** 2026-12-22T17:18Z
- **Whole read:** not yet

Slice numbers on this page are its own. "Plan slice 5" means row 5 of section 12.

## What is built

Only what the source asks for. A row needs a line of the source. Rows say what the work does, never which files hold it
or how many: simple means less behaviour, not fewer files. Tests use invented trials and the HTTP model fake, never the
real records or the real APIs.

| # | The source says | Built | Proved by |
|---|---|---|---|
| 1 | "one Voyage call logged with [its] cost" (#7) | Embedding texts writes one call-log record: the tokens, and the cost in whole nano-dollars. A model with no price is refused before any request | Tests against the model fake, with exact costs |
| 2 | "one Claude call … logged", in Postgres (#8) | Every model call is a row in `llm_calls`, and summed costs read back exactly | Container test |
| 3 | "the smoke command" (#8) | One command makes one real Claude call and one real Voyage call, and prints the two rows | Container test of the command against the model fake; the owner runs it once for real |
| 4 | "A first sample of 500 theft trials from the 1750s in Postgres" | One command downloads the records and loads 500 theft trials. Running it again adds nothing twice | Container test on a small invented file |
| 5 | "The calendar change of 1752, and how the records store dates" | What the records do is checked and written down, and every trial date follows one convention | Unit tests either side of September 1752 and of 25 March |
| 6 | "Chunks with a header: trial id, date, offence" | Each trial is split into passages that carry that header | Unit test |
| 7 | "Embeddings" | Each chunk is embedded once. A second run pays for nothing already done | Container test against the model fake, counting requests |
| 8 | "A search command" | A question typed in the terminal prints the closest passages, each with its trial | Container test |
| 9 | "Trials, chunks, tokens embedded, database size" | One command prints the four numbers | Same test as row 7 |
| 10 | "Full-text search" and "Hybrid search with rank fusion in SQL" | The search command can run on keywords, on vectors, or on both fused in one query | Container test: a trial only one of them finds is still found by hybrid |
| 11 | "The date filter" | No search returns a trial dated after the date given | Container test for each of the three searches |
| 12 | "A gold set of questions with the right trials marked by hand (20 to start)"; "Recall@5 and recall@10" | An eval prints both numbers for keywords, vectors and hybrid | Unit test of recall on a worked example; the owner runs the eval |
| 13 | "`search_records` returns `search_result` blocks, so each claim cites a trial" | A command answers what an item was worth, and each claim names the trial behind it. With no comparable record, it says so. No agent and no tools: code searches first, then makes one Claude call | Container test against the model fake |
| 14 | "A grounding eval that includes items with no comparable record" | An eval prints the share of prices with a retrieved trial behind them, and the share of "no record" cases where it says so | Unit test of the scoring; the owner runs the eval |
| 15 | "Items and their values in pence, as structured output checked by zod" | One command pulls each trial's goods and values out. Values as written become whole pence. A result that fails the check is counted, not saved | Unit tests of the pence parser against `Money`; container test against the model fake |
| 16 | "The item records chunked and embedded, so `appraise` can find comparable items" | Looking up an item returns similar items with their values and trials | Container test |
| 17 | "Trials labelled by hand (20 to start)"; "Field accuracy against the labels" | An eval prints the accuracy of each field | Unit test of the scoring; the owner runs the eval |

## Decided

What the source leaves open and the build can't start without. One line each.

- **A call that can't be logged:** a Claude call that cannot be logged fails, even after a good reply
  (`src/engine/claude.ts`). A Voyage call does the same.
- **Where the gold questions and hand labels live:** in `data/`, on this machine. They are derived from the records, so
  they are never committed. The evals' numbers are committed, in the pull request.
- **How extraction calls Claude:** one call per trial through the cost meter, for the 500 trials.
- **A call-log write is never retried.** A write that timed out may already have committed, and a retry would count its
  cost twice (#33 stays not built).

## Slices

Each slice is a thin path that works end to end and fits one pull request. Its pull request ticks its box.

- [x] 0. Before this page: the app, its settings and CI, Postgres with pgvector and the health endpoint, the cost meter
      with the Claude call, and the interface's brief, tokens, paper and dialogue

**The archive, small** (plan slice 1)

- [ ] 1. The Voyage call (row 1) · 80 min · after 0
      Done when: embedding a sentence against the model fake leaves one record with its exact cost
- [ ] 2. The call log in Postgres (rows 2, 3) · 90 min · after 1
      Done when: the owner runs the smoke command and sees two real rows with their cost
- [ ] 3. 500 trials loaded (rows 4, 5) · 110 min · after 2
      Done when: 500 theft trials of the 1750s are in Postgres, and the date convention is written down
- [ ] 4. Chunks, embeddings and a search command (rows 6, 7, 8, 9) · 130 min · after 3
      Done when: a question in the terminal prints real passages, and the four numbers are known

**Search you can measure** (plan slice 2)

- [ ] 5. Keyword and hybrid search, filtered by date (rows 10, 11) · 120 min · after 4
      Done when: the same question can be asked three ways, and none returns a trial from after the date
- [ ] 6. The gold set and recall (row 12) · 110 min · after 5
      Done when: recall@5 and recall@10 are known for keywords, vectors and hybrid

**Answers with citations** (plan slice 5)

- [ ] 7. A price with its trials (row 13) · 110 min · after 6
      Done when: asking about a silver spoon in 1753 gives a price and the trials behind it
- [ ] 8. The grounding eval (row 14) · 90 min · after 7
      Done when: both shares are known

**Extraction** (plan slice 3)

- [ ] 9. Goods and values in pence (row 15) · 130 min · after 8 · cut first
      Done when: the 500 trials have their goods and values in Postgres, and the failures are counted
- [ ] 10. Comparable items, and the accuracy (rows 16, 17) · 110 min · after 9 · cut first
      Done when: looking up an item gives similar ones with values, and each field's accuracy is known

## Not built

What the source rules out, and what it never asks for. Each is a point for the notes, not code. Every issue named here
is closed; `gh issue view <number>` shows it.

**After 1 February: the pawnbroker talks** (plan slice 4)

- A visit in the terminal, about 120 min. Done when the owner talks to the pawnbroker, who cites trials and can
  refuse:
  - "A terminal chat" and "The tool loop on the Messages API": the pawnbroker calls tools until it answers, and a bad
    tool input goes back to the model as an error
  - "A turn cap and `max_tokens` on every visit": a visit ends at the cap, whatever the model does
  - "The tools `search_records` … and `refuse`": it searches the records up to the visit's date and cites them, and can
    end the visit with a reason
- Lending within limits, about 100 min, after the visit. Done when the pawnbroker values and lends, and limit breaches
  are 0:
  - "`appraise`, `offer_loan` …, with the limits in code": it gets an item's value from comparable trials and offers a
    loan, and code refuses any loan over a limit
  - "Values set just under a capital threshold … `appraise` flags them; the treatment is an ADR"
  - "Limit breaches: must be 0": a check plays scripted visits that push for too much, and counts loans over a limit

**The interface**

- The interface's spec, and whatever of it isn't in slice 0: #12
- The evidence: item and character cards, clippings, handbills: #20
- The outcome: offer slip, pawn ticket, coins, broadside: #21
- Light and instruments: the candle, plain mode, the Behind the counter panel: #22
- View models and fixtures: #23
- Screens, part one: counter, reckoning, shopfront, closed shop: #24
- Screens, part two: scoreboard, replay, casebook: #25
- The art pass: #26
- Saying in `CLAUDE.md` that public-domain pictures may be committed: #38
- Three glossary terms for the interface: #39
- Controls and the shop sign on a dark ground: #45
- Browser checks for the paper pieces: #47
- What the dialogue shows through the pawnbroker's turn: #52
- A held composer keeps the keyboard's focus: #53
- Browser checks for the waiting saying and the nib: #54
- `pnpm ui:shots` refuses a server from another checkout: #55
- Four small corrections to the dialogue pieces: #56
- A VoiceOver pass over the dialogue pieces: #57
- A test that fails when a specimen route opts out of being static: #61

**Engine and data, later**

- The health page and its end-to-end test: #9
- CHECK constraints on `llm_calls`: #30
- Creating the vector extension before a limited migrate role on Neon: #31
- Separate liveness and readiness checks, cached and rate-limited: #32
- A server-side statement timeout, and an idempotency key on each logged call: #33
- Shared memory for parallel HNSW index builds: #34
- A fixture proving the engine boundary rules fail on a bad import: #49
- A rule that stops engine code importing devDependencies: #50
- Refusing or flagging Claude call options the price table can't price: #64
- Making the cost meter the only way to call Claude: #65

**Other, later**

- Period music and a spoken voice: #15
- The README artwork in the new soft ink: #63
- The audit findings in development tools, now vite, cross-spawn, esbuild, minimatch and semver: #59
- Tests for the timeout and abort error labels in `errorTypeOf`: no issue

**The rest of the plan**

- Plan slices 6 to 14: customers and cons, the explainer, the counter page, the deploy, first players, the whole decade,
  the judge, the scoreboard and replay, telling people
- The themes after them: safety and the red-team loop; MCP, approvals and memory; the world moves; cost and quality;
  test users
- Extraction through the Batch API: plan slice 11
- Owner approval for big loans: "MCP, approvals, memory"
- Reranking and contextualized embeddings: "Cost, quality, watching it run"
- An HNSW index: not asked in plan slices 1 to 5; 500 trials are searched exactly without one
- Extracting the victim's occupation, the place, any pawnbroker, and how the goods were obtained: section 7 has it, plan
  slice 3's row doesn't ask for it
