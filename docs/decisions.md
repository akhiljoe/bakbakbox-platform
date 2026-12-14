# Key decisions

Some of the bigger choices I made, and why. Each one had a real alternative, and a couple I changed my mind
on later.

---

### 1. One server process, not microservices
**Choice:** a single Node.js process runs every room.
**Why:** a party room is small and chatty, so keeping it in one place's memory makes it fast and simple. Load
tests showed one process handles thousands of players. Splitting it up would have added network hops,
coordination bugs and cost, with nothing gained.
**Escape hatch:** if it ever outgrows one process, rooms can be split across workers by room code. That
works because a room never needs to talk to another room.

### 2. The server is the referee
**Choice:** all rules, timers and scores live on the server. Phones only display.
**Why:** fairness (no cheating), consistency (every screen agrees) and simpler clients. It also means a
phone that reconnects just asks "where are we?" and gets the full picture.

### 3. Games are pure plug-ins
**Choice:** a game module can't run timers, hold connections or touch the database. It only turns
(state, event) into new state.
**Why:** it makes games easy to test and impossible to break the platform with. It's the same idea as a
pure transform in a data pipeline: deterministic, replayable, no side effects.

### 4. Only three storage systems
**Choice:** PostgreSQL, Redis and object storage. Nothing else, ever.
**Why:** every new database is one more thing to back up, monitor, secure and understand at 2 a.m. Three
covers everything a product like this needs.

### 5. A VM with systemd, not Kubernetes
**Choice:** one small VM, the app as a system service, Cloudflare in front.
**Why:** at this scale, orchestration is cost without benefit. Deploys are a script, rollback is a script,
and I can reason about the whole box.

### 6. Scale on event-loop lag, not user count
**Choice:** the trigger for "we need more capacity" is how busy the server feels, not how many people are
connected.
**Why:** a hundred people playing a fast game can cost more than a thousand in a slow one. Lag is what
players actually feel.

### 7. Web app, no install
**Choice:** everything runs in the browser. Join with a code or a QR.
**Why:** at a party, nobody will install an app. The time from "want to play?" to "I'm in" has to be about
ten seconds.

### 8. Content outside the code, with one shared schema
**Choice:** questions live in the database, and a single schema package is the only definition of their
shape.
**Why:** content can change without a deploy, and the game and the content tool can never disagree about
what valid content looks like.

### 9. Simplest sign-in that works *(changed my mind)*
**Started with:** email magic links.
**Moved to:** Google sign-in only, and only for Hosts. Players never sign in.
**Why:** magic-link emails were slow and landed in spam, which is fatal when a room is waiting. And asking
players to sign in killed the "join in ten seconds" promise.

### 10. Rounds end when the timer ends *(changed my mind)*
**Started with:** a guessing round ended the moment someone got it right.
**Moved to:** the round ends when the timer closes, and everyone who got it right scores.
**Why:** "first correct wins" rewarded fast fingers over knowledge, and the quieter players at the
table (often the elders) stopped trying. A rules change, not a tech change, but it made the room more fun.
