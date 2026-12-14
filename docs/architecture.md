# Architecture

This page explains the main pieces of BakBakBox and how they fit together. It stays high level: no code,
just the shape of the system and why it looks that way.

---

## The three screens

Everyone in the room uses the same web app, but in one of three roles:

| Role | Device | What it does |
|---|---|---|
| **Host** | Laptop, tablet or phone | Creates the room, picks games, starts rounds, can kick or pause |
| **TV / display** | Any big screen with a browser (or Chromecast) | Shows the board, timers, reveals and scores. Read-only. |
| **Player** | Their own phone | Answers, votes, bluffs. Sees private info (like a secret role). |

One codebase serves all three. The URL decides which experience you get, and every layout adapts to
phone, tablet and desktop sizes.

---

## The big picture

```mermaid
flowchart TB
    subgraph Clients["Browsers (no app install)"]
        direction LR
        HOST["Host"]
        TV["TV / display"]
        PH["Players' phones"]
    end

    EDGE["Cloudflare<br/>(TLS, caching, tunnel)"]
    PROXY["Reverse proxy"]

    subgraph App["Game server (one Node.js process)"]
        direction TB
        RT["Real-time layer<br/>(WebSockets)"]
        ENG["Game engine<br/>rooms · timers · scoring"]
        GAMES["Game modules<br/>Fakey · Hunters · Voyagers · ..."]
        API["HTTP API<br/>sign-in · content · uploads"]
        RT --> ENG --> GAMES
    end

    CMS["Content tool<br/>(separate app)"]
    PG[("PostgreSQL")]
    S3[("Object storage")]
    GRAF["Grafana<br/>dashboards + alerts"]

    Clients --> EDGE --> PROXY --> App
    App --> PG
    App --> S3
    CMS --> PG
    App -.metrics.-> GRAF
```

---

## The main ideas

### 1. The server is the referee
The phones never decide anything. The server owns the clock, the rules and the scores, and it sends each
screen only what that screen should see. A player's phone never receives the other players' secret roles,
so even a curious player poking at the browser can't cheat.

### 2. Every message has the same envelope
Everything over the live connection uses one message format: a version number, a type, a sequence number,
the room, a server timestamp and the payload. That made things like "ignore duplicate messages" and
"reject old clients after a breaking change" solvable in one place instead of in every game.

### 3. Messages go to an audience
Each update is addressed to an audience: *the Host*, *all players*, *one player*, *the TV* or
*spectators*. The TV gets the big reveal; one phone gets "you are a Hunter 🤫".

### 4. Games are plug-ins
Each game is a self-contained module with strict rules: it can't start its own timers, open network
connections or touch the database. It receives events ("player submitted", "timer ended") and returns the
new state. The platform does everything else. That's why adding a game doesn't mean touching the core,
and why games are easy to test.

```mermaid
flowchart LR
    E["Event<br/>(answer, vote, timer)"] --> M["Game module<br/>(pure rules)"]
    S["Current state"] --> M
    M --> N["New state"]
    M --> O["What to show<br/>(per audience)"]
    N --> P["Platform<br/>timers · broadcast · persistence"]
    O --> P
```

### 5. Phones are unreliable, so reconnecting is built in
Phones lock, switch apps, drop Wi-Fi and run out of battery mid-round. Every player carries a token that
lets them walk back into their seat with the same score and the same secret role. The Host can even move
their controls from the laptop to their phone mid-game.

### 6. Content lives outside the code
Questions, prompts and board content live in the database and are managed through a separate content tool.
A shared schema checks every item is the right shape before it can be used, so the game and the content
tool can never disagree about what a valid question looks like.

### 7. Look and feel is swappable
The visual layer (art, colours, sounds, animations and copy) is packaged as a "skin" that sits on top of
the same game logic. The game doesn't care how it looks.

---

## Where it runs

- **One small cloud VM** (ARM, 2 cores) running the server as a system service. No containers or Kubernetes
  in production; it isn't needed at this size.
- **Cloudflare** in front for TLS, caching of static assets and a secure tunnel, so no ports are open to
  the internet.
- **PostgreSQL** for accounts, content and game history; **object storage** for uploaded photos and sounds.
- **Grafana** for dashboards and alerts, plus an uptime check.
- Releases are a manual, scripted deploy with a health check and an easy rollback, done when no one is
  mid-game.
