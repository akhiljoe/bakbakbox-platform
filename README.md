# BakBakBox

**Party games for a room full of people. The TV is the game board, and everyone's phone is the controller.**

▶ **Play it:** [bakbakbox.com](https://bakbakbox.com)

<!-- media/hero.gif: TV screen + 3 phones playing a round -->
![BakBakBox in action](media/hero.gif)

---

## What is this?

You know that moment at a family get-together or a college reunion when everyone is on their phone?
BakBakBox turns that around: the phones become the way you play *together*.

- One person is the **Host**. They open BakBakBox on a laptop or a TV.
- Everyone else **joins from their phone** with a 4-letter room code. No app to install, no sign-up.
- The big screen shows the questions, the timer and the funny reveals. The phones are for answering, voting and lying to your friends.

It's built for Indian groups: the humour, the references and the way families actually play together
(grandparents included).

> The source code is private. This repo is the public home of the project: what it is, how it's built,
> and the problems I ran into along the way.

---

## What you can do

- 📱 **Join in ten seconds.** Scan a QR or type a 4-letter code. No app, no account, works on mobile data.
- 🤫 **Private answers, public reveals.** You answer secretly on your phone, and the TV reveals everything at once.
- 📺 **Any screen is the stage.** Smart TV, laptop, projector or Chromecast.
- 👑 **The Host is in charge.** Pick games, tune timers and rules, play along or just run it, and move the
  controls to your phone mid-game.
- 🖼️ **Bring your own questions.** Hosts write their own quiz sets, complete with photos and sounds.
- 🔁 **Phones sleep, games don't.** Lock your phone, come back, and you're in the same seat with the same score.
- 👀 **Late joiners watch live** and react with emojis until the next game.
- 👨‍👩‍👧 **Family mode** by default, so it works with grandparents in the room.

👉 Full tour: [What you can do with BakBakBox](docs/features.md)

---

## The games

| Game | In one line |
|---|---|
| **Fakey** | Everyone shares one true fact about themselves. Everyone else writes fake ones. Spot the truth. |
| **Hunters** | A quiet village, a few secret Hunters. Talk, accuse, vote, and try to survive the night. |
| **Voyagers** | A pirate ship, a chest of treasure, and a few Mutineers hiding in the crew. Who sank the boat? |
| **Stat Wars** | A survey asked real people a question. One player guesses the number; everyone else bets on how wrong they are. |
| **Hot Seat** | One board, one brave player in the hot seat, everyone else whispering "I knew that". |
| **Overrated** | Someone wrote a very emotional review. Work out what they were reviewing. |
| **Quiz Night** | The Host asks, you answer. The Host is always right, even when they're not. |

<!-- media/games-grid.png: one screenshot per game -->

---

## How it's built (the short version)

```mermaid
flowchart LR
    subgraph Room["🏠 The living room"]
        TV["📺 TV / laptop<br/>(game board)"]
        H["💻 Host controls"]
        P1["📱 Phone"]
        P2["📱 Phone"]
        P3["📱 Phone"]
    end

    subgraph Cloud["☁️ Server"]
        GS["Game server<br/>(real-time engine)"]
        DB[("Database<br/>accounts, content,<br/>game history")]
        OBJ[("File storage<br/>photos, sounds")]
        MON["Monitoring<br/>& alerts"]
    end

    TV <-->|live updates| GS
    H <-->|live updates| GS
    P1 <-->|live updates| GS
    P2 <-->|live updates| GS
    P3 <-->|live updates| GS
    GS --> DB
    GS --> OBJ
    GS -.metrics.-> MON
```

- **One server runs every room.** Phones and the TV hold a live connection to it. The server owns the clock,
  the scores and the rules; the screens only show what the server tells them.
- **Every game plugs into the same engine.** A new game is a self-contained module: it describes its rounds,
  and the platform handles joining, reconnecting, timers, scoring screens and the TV.
- **Simple, boring infrastructure on purpose.** One small cloud VM, a database, file storage and monitoring.
  Load tests showed it handles a few thousand players at once, far more than a party needs.

More detail:
- 🏗️ [Architecture](docs/architecture.md): the pieces and how they talk
- 🎮 [How a game works](docs/how-a-game-works.md): the life of a room, from code to final scores
- 📊 [Data & observability](docs/data-and-observability.md): what gets stored, measured and watched
- 🧭 [Key decisions](docs/decisions.md): the choices I made and why
- 🐛 [Stories from the build](docs/stories.md): problems I hit and how I solved them
- 🛠️ [How I work](docs/how-i-work.md): testing, quality gates and shipping

---

## Tech stack

**Backend:** Node.js, TypeScript, Fastify, Socket.IO, Zod
**Frontend:** React, Vite (one codebase for the Host, the TV and the phones)
**Data:** PostgreSQL, Redis, S3-compatible object storage
**Infra:** Linux VM with systemd, Cloudflare, Caddy
**Observability:** Prometheus metrics, Grafana dashboards and alerts, structured logs
**Testing:** Vitest, property-based tests, Playwright (browser), k6 (load)

---

## By the numbers (roughly)

- 7 live games, each with its own art, rules and sounds
- Rooms of up to 12 players, plus spectators and any number of TVs
- Thousands of automated tests: unit, browser end-to-end and load
- Load-tested to a few thousand simultaneous players on a 2-core VM
- About 7 months of steady building, nights and weekends

---

## Why I built it

I'm a data engineer by day. I wanted to build something end to end: real-time systems, product design,
infrastructure and running something live that real people use. Party games turned out to be a great
excuse. They need low latency, they can't crash mid-game (people notice!), and the feedback is instant:
either the room is laughing or it isn't.

📬 Happy to walk through any part of it, just reach out.
