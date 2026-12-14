# How I work

BakBakBox is a solo project, so my process has to catch my own mistakes. This is the routine that does it.

---

## Define "done" before starting

Each chunk of work starts with a short checklist script of what has to be true when it's finished. Then I
build until every check passes. The failing checks become the to-do list, and nothing is "done" on a
feeling.

## Prove the test can fail

For any change to game behaviour, I write the test first and watch it fail. To be really sure, I undo the
fix and check the test turns red again. A test that passes no matter what isn't testing anything.

## Layers of testing

```mermaid
flowchart LR
    U["Unit + property tests<br/>(rules, scoring)"] --> I["Integration<br/>(real database, real storage)"]
    I --> E["Browser end-to-end<br/>(Host + TV + phones together)"]
    E --> L["Load tests<br/>(thousands of fake players)"]
    L --> M["Manual play-test<br/>with real people"]
```

- **Property-based tests** throw thousands of random sequences of joins, answers and disconnects at the
  game rules and check nothing impossible ever happens (like negative scores or a player in two seats).
- **Type checking runs as its own gate**, separate from the tests. Passing tests don't prove the types are
  right.
- **Browser tests** drive a real Host, a real TV and several phones through full games.

## Small branches, honest history

- Every change happens on its own branch and is merged with a merge commit, never squashed. The history
  is the audit trail.
- Commit messages say *why*, not just what.
- A decision journal records every time I changed my mind and the reason, so future me doesn't undo a
  good decision by accident.

## AI-assisted, human-owned

I use AI coding agents as a fast pair-programmer, inside guardrails I set up: the same quality gates
apply, an independent review step runs before anything is merged, and every outward action (merge,
deploy, push) waits for my explicit go. The agent writes a lot of code; I own the design, the decisions
and what ships.

## Shipping

- Deploys are scripted, include a health check, and can be rolled back in one step.
- I check that no one is mid-game before deploying.
- After each release, dashboards and alerts confirm nothing regressed.
