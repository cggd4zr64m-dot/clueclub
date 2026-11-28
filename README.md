# Clue Club

A complete web game you can open and edit in **Visual Studio Code**.

## Start the game

1. Install **Node.js 22.13 or newer** (Node.js 24 was used for testing).
2. Extract the ZIP file.
3. Open the `Clue_Club` folder in Visual Studio Code.
4. Choose **Terminal → New Terminal**.
5. Run these commands, one at a time:

```sh
npm ci
npm run setup
npm run dev
```

Open the address printed in the terminal, normally **http://localhost:5173**.
Keep the terminal running while you play. Press **Ctrl+C** to stop the server.

The first command downloads the dependencies. Setup builds the app and creates
the local multiplayer database. It needs no paid account or API key.

**Do not double-click an HTML file or use VS Code Live Server.** This game has a
multiplayer server. Start it with `npm run dev`.

## Included

- Home page: Multiplayer, Single player, How to play and Customise.
- Random eight-character multiplayer room codes, up to eight players, ready states
  and shared clues/scores. The host can add practice bots.
- Single player against Cluebot: easy, normal and hard difficulty.
- Six illustrated characters with skin, hair and outfit colours.
- Light and dark themes in **Your character → Set the mood**, saved for your next visit.
- Single-word clues, AI match meter and the AI's current guess and alternatives.
- Hidden group guesses, simultaneous reveals, point animations, scores and activity.
- Eight full rounds, results, rematches and browser-saved game history/win rate.
- Keyboard focus returns to the clue box after sending. The input remains editable
  while an action is processed.

## Rules

1. The clue giver chooses **one of five random secret words**, with a mix of familiar and trickier picks.
2. They give **one related word per clue**. For Dinosaur, examples include
   `old`, `extinct` and `fossils`. Nouns, adjectives and verbs are allowed.
3. The AI combines the clues. Under **95%**, keep giving clues.
4. At **95% or more**, everyone else locks in one guess. Answers stay hidden until
   everyone submits or the guess timer runs out.
5. Every correct player earns **+2** on the first group attempt, or **+1** on later attempts. Wrong or missing answers earn **+0**.
6. If nobody is right, add a fresh clue for another group guess attempt.
7. Each secret has a maximum of **three group attempts** and **12 clues**.
   At the limit, reveal the word and move to the next player.
8. Saying the secret or an accepted answer alias in a clue is blocked and costs **−1**.
9. Round 1 covers player 1's secret, then player 2's, and so on. Then round 2 begins.
   The game ends after **eight complete rounds**. Highest score wins; ties share the win.

Timers prevent abandoned turns: 45 seconds to choose a word, 120 seconds per
clue phase and 60 seconds per group guess attempt. The clue giver can skip a secret
while choosing a word or giving clues; skipping does not require 95% AI confidence.
Leaving an active multiplayer game lets a bot take your place.

The clue giver sees AI guesses **after every clue**, including below 95%.
Other players cannot see those suggestions, so they still have to find the answer.

Win rate is `wins ÷ completed games × 100`. Unfinished games do not count.
Profile, theme and stats are saved on the same browser, without cross-device account sync.

## Multiplayer on your computer

Start one server, then open two separate browser tabs. Create a room in one and
join with its code in the other. Each tab has its own player session.

For other devices on the same trusted Wi-Fi, run:

```sh
npm run dev -- --hostname 0.0.0.0
```

They open your computer's local network address with port 5173, then enter the
room code. All players must connect to the **same server**. Separate installations
have separate databases. For internet play, deploy the server-backed app and give
players access. A room code does not grant access to a privately hosted app.

Rooms expire after 24 hours without activity. Timers and bots advance while at least
one player has the room open. Reloading the same tab restores its room session.

## The AI

The game includes an **offline word-association model**, not a cloud language model.
It uses TF–IDF evidence and a softmax classifier over 96 secret words, with definitions,
synonyms and broad associations for every word. No API key or AI usage charges are needed.

The percentage is a game confidence score over the included vocabulary, not a
scientifically calibrated probability. Broad clues suggest several answers; specific
clues narrow them down. Repeats add no new evidence. Unknown clues request another clue
instead of displaying an arbitrary 1% guess.

To add a secret, update **both** `lib/game/words.ts` and `lib/game/associations.ts`.
The tests check that every secret has associations and usable single-word clues.

## Where to edit

| File | Purpose |
| --- | --- |
| `app/page.tsx` | Navigation, sessions, themes, sound and saving |
| `app/screens.tsx` | Home, rules, difficulty and customisation |
| `app/game-screen.tsx` | Game board, AI guesses, input and scores |
| `app/multiplayer.tsx` | Create/join screens and lobby |
| `app/globals.css` | Styles, both themes, hover effects and animations |
| `lib/game/portrait.tsx` | Character illustrations |
| `lib/game/engine.ts` | Rules, scoring, rounds, limits and timers |
| `lib/game/ai.ts` | Word inference |
| `lib/game/words.ts` | Secrets and suggested clues |
| `lib/game/associations.ts` | Related words and synonyms |
| `app/api/rooms/` | Multiplayer endpoints |
| `db/schema.ts` and `drizzle/` | Database and migrations |

## Check or build

```sh
npm test
npm run typecheck
npm run build
```

Tests cover hidden answers, simultaneous scoring, single-word clues, Dinosaur/old,
attempt/clue limits, eight-round rotation, bots, aliases, win rates and rematches.

Built with React, TypeScript, Vinext/Vite and Cloudflare D1, emulated locally by
Wrangler. Dependency folders and local databases are excluded from the download;
installation and setup create them.
