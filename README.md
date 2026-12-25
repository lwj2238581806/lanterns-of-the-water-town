# Lanterns of the Water Town 江南河灯

An open-world browser game built for the make.fun bounty "Make the best open world game".

On the eve of the Lantern Festival, fog-demons have stolen the twelve river lanterns of a
Jiangnan water town. Roam its canals, bridges, market, peach garden, old temple and lake
pavilion; recover every lantern, drive back the wraiths, and kindle the Great White Peony.

## Play
Open `game/index.html` in a desktop browser (or `node serve.ts`, then http://localhost:8080).
No build step, no network, no assets — everything is drawn and synthesized in code.

## Controls
- WASD / arrow keys — explore · Shift — sprint
- Space / J — sword · E — talk & interact
- P — pause · M — sound on/off · R — restart

## Structure
- `game/index.html` — the whole game (Canvas 2D + WebAudio, single file)
- `main.ts` — hands the entry in (copies game/ + screenshots/, writes dossier.json)
- `vendor/makefun-game.ts` — make.fun kit library, unchanged
- `screenshots/` — real renders of the game (first is the cover)

MIT licensed. Original art, code, names and music, generated procedurally at runtime.

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) [![rank](https://make.fun/badge/best-open-world-game-20261224-0000/lwj2238581806/lanterns-of-the-water-town/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) [![reward](https://make.fun/badge/best-open-world-game-20261224-0000/lwj2238581806/lanterns-of-the-water-town/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Entered in the make.fun bounty: https://make.fun/bounty/best-open-world-game-20261224-0000
