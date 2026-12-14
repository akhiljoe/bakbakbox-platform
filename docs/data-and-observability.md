# Data & observability

My day job is data engineering, so this is the part I enjoyed designing most: what to store, where to
store it, and how to know the system is healthy without staring at it.

---

## Where data lives

I kept to three kinds of storage and deliberately didn't add more.

```mermaid
flowchart LR
    subgraph Hot["Live game (in memory)"]
        R["Rooms, players,<br/>timers, scores"]
    end

    subgraph Durable["Durable"]
        PG[("PostgreSQL<br/>accounts · content ·<br/>game history")]
        OS[("Object storage<br/>photos · sounds ·<br/>event logs")]
    end

    R -->|end of game| PG
    R -->|async, batched| OS
    CMS["Content tool"] --> PG
    PG -->|questions for a round| R
```

| Data | Where | Why there |
|---|---|---|
| Live room state | Server memory | Fast. A party round needs answers in milliseconds, not database round-trips. |
| Accounts, game history, content | PostgreSQL | Relational, needs to be correct and queryable |
| Photos, sounds, event logs | Object storage | Cheap, big, write-once |
| Rate limits, short-lived caches | Redis | Small and fast; only where it's needed |

**The rule I followed:** nothing slow sits in the path of a live game. Game history is written when a game
ends, and event logs go through a small in-memory queue that drains in the background. If storage is slow,
the game doesn't notice.

---

## Content as data

The questions and prompts are data, not code:

- Every content item has a **common envelope** (game, language, status, family-friendliness rating, etc.)
  plus a **game-specific payload**.
- One **shared schema package** validates content in both the game server and the content tool, so there's
  no way for the two to drift apart.
- Content is **versioned**. When a game's content shape changes, old items are upgraded on read, so nothing
  has to be rewritten in place.
- Items move through a **status ladder** (draft → reviewed → live), so half-finished content never reaches a
  real room.
- Hosts can also add their own questions and photos for a personal touch.

---

## Schema changes

- Every database change is a numbered migration, checked into the repo and run in order.
- Migrations are tested against a real PostgreSQL in the test suite, not mocked.
- Before a deploy, a check confirms the database and the code agree on which migrations exist.

---

## Observability

```mermaid
flowchart LR
    S["Game server"] -->|metrics| P["Prometheus format"]
    P --> G["Grafana dashboards"]
    G --> A["Alerts"]
    S -->|structured JSON logs| L["Logs"]
    U["Uptime check"] -->|/healthz| S
```

What I watch:
- **Event loop lag.** The single most important number. If it climbs, the server is too busy and players
  will feel lag. This is also the signal I picked for "time to scale out", rather than player count.
- **Live rooms and connected players**, right now and over time
- **Errors and rejected messages**, by type
- **Memory and CPU** on the VM

Every log line carries the same correlation fields (room, session, game, round, phase), so one bad round
can be traced from start to finish.

---

## Clean numbers

A small but real data-quality problem: before launch I ran plenty of load tests and bot games, which
polluted the play counts. The fix was to mark a **baseline date** and count only real games after it, and to
keep test traffic recognisable so it can always be filtered out.

---

## Capacity testing

I load-tested the real production path (internet → Cloudflare → proxy → server) with thousands of
simulated players:

- A typical party night (a handful of rooms) uses about **1–2% of one CPU core**.
- On a 2-core VM the box fills up at **several thousand players at once**.
- **CPU runs out first, not memory.** Each player costs roughly half a megabyte.
- Along the way the tests found two real problems outside the app: a proxy that crashed under load, and the
  OS running out of connection ports. Both were fixed before launch.
