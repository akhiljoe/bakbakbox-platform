# Stories from the build

A few problems that taught me something. Each one: what happened, what I found, what I did.

---

## 📱 "The phone went to sleep and I lost my seat"

**What happened:** in early play-tests, people would lock their phone to grab a snack, come back and find
themselves kicked out as a "new" player with zero points.

**What I found:** mobile browsers aggressively kill background connections. A reconnecting phone looked
exactly like a stranger.

**What I did:** every player gets a private token saved on their phone. When they come back, it puts
them back in the same seat with the same score and the same secret role. The app also reconnects the moment
the page becomes visible again, keeps the screen awake during a game, and the server holds a seat open for
a while before giving up on it.

**Lesson:** on mobile, "disconnected" is the normal state, not an error.

---

## 🧪 Tests that failed only sometimes

**What happened:** the browser test suite would pass, then fail, then pass again with no code change.

**What I found:** two causes stacked together. The laptop was overloaded by running too many browser tests
in parallel, and some tests clicked buttons while an animation was still playing, so they "missed".

**What I did:** tagged the heaviest tests so they run with less parallelism, and made tests wait for the
screen to settle instead of a fixed time. Then I set a rule: a clean run means zero retries, and I read the
first failure, not the last.

**Lesson:** a flaky test is a real bug, either in the test or in the timing assumptions.

---

## 📈 How many players can one laptop handle?

**What happened:** before moving to the cloud, the first live nights ran from my laptop. I needed to know
when it would fall over.

**What I found:** with a load-testing tool simulating thousands of phones, the game logic maxed out
one CPU core long before memory became a problem. The tests also found two failures outside my code: a
proxy that crashed under load, and Windows running out of network ports.

**What I did:** swapped the proxy, widened the OS port range, and wrote the numbers down. The verdict was
that a real party night uses about 1–2% of one core. That gave me confidence to keep the infrastructure
small when moving to a cloud VM, and I re-ran the same test there.

**Lesson:** measure before you scale. Most "we need more servers" instincts are wrong.

---

## 🐢 The quiet players stopped playing

**What happened:** in the guessing game, the round ended as soon as someone got the answer. On our game
nights the same two fast-fingered friends won every round, and everyone else gave up.

**What I found:** it wasn't a bug, it was the design.

**What I did:** changed the rule so the round runs to the end of the timer and everyone who got it right
scores. I added a second chance for anyone who missed. Then I wrote tests that lock in
the new rule, so a later change can't quietly bring back "first one wins".

**Lesson:** watch real people use the thing. The data (who scored, who stopped answering) told the story.

---

## 🖥️ The blank QR code

**What happened:** on one machine the room's QR code showed as a solid white square, so nobody could scan
it.

**What I found:** nothing was wrong in the app. A browser "auto dark mode" setting was repainting the
QR's colours.

**What I did:** documented it in the troubleshooting guide, and made the room code easy to type as a
fallback.

**Lesson:** not every bug is in your code. Check the environment before rewriting things.

---

## 🔐 Secrets in a hidden-role game

**What happened:** in Hunters and Voyagers, the whole game depends on nobody knowing who the bad guys are.

**What I found:** it's easy to accidentally broadcast "the full game state" to everyone, and then anyone
who opens the browser's developer tools can see every role.

**What I did:** every message is addressed to an audience, and each phone's view is built separately,
containing only what that player is allowed to know. Tests check that one player's secrets never appear in
another player's messages.

**Lesson:** design for the curious player, not just the honest one.
