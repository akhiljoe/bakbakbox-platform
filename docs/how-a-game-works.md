# How a game works

The life of a BakBakBox room, from typing in a code to the final scoreboard.

---

## A night in five steps

![A game night, step by step](../media/diagrams/game-night.png)

1. **Create.** The Host opens the site and gets a 4-letter room code. The TV shows the code and a QR.
2. **Join.** Players scan or type the code, pick a name and an avatar, and land in the Lobby.
3. **Play.** The Host picks a game. Each round follows the same rhythm: a prompt, a timer, everyone answers
   on their phone, then a reveal on the TV.
4. **Score.** Points are worked out on the server and shown with a scoreboard between rounds.
5. **Wrap up.** Final podium, and the game's history is saved.

---

## The phases of a round

Every game, however different it feels, moves through phases like these:

![The phases of a round](../media/diagrams/round-phases.png)

Not every game uses every phase. Quiz Night has no voting, and Hunters has night and day phases instead.
The engine treats phases as data, so each game declares its own.

---

## The tricky bits

Things that sound simple until real people play:

- **"Everyone answered" vs "time's up".** Whichever comes first ends the phase, and both paths have to produce
  exactly the same result.
- **Someone leaves mid-round.** The game shouldn't wait forever for an answer that will never come, and that
  player should be able to come back.
- **Someone joins late.** They watch as a spectator and join properly at the next game.
- **The TV refreshes.** It should pick up exactly where the room is, mid-timer included.
- **Two people tap at the same moment.** The server handles events one at a time per room, so there's no
  race where both "win".
- **Hidden information.** In Hunters and Voyagers, roles are secret. Each phone only ever receives its own.

---

## Testing with robots

To test a full room without 13 friends on call, there's a bot runner: one fake Host and up to 12 fake
players that join a real room and play like people do (with random delays, wrong answers, late joins and
dropped connections). The same idea, scaled up, drives the load tests.
