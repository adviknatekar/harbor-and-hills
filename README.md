# Harbor & Hills

A free, single-file recreation of the classic settle-and-trade board game for 3–4 friends. No accounts, no installs, no servers to run.

**Play:** open `index.html` in any modern browser — or the hosted copy on GitHub Pages.

## Three ways to play

- **Play with phones** — one screen (laptop/TV) hosts the board; every player joins with a 5-letter room code from their own phone and plays entirely from there. Cards stay private, no device passing. Uses a free public MQTT relay over WebSocket for sync (internet required; peer traffic is casual-grade, not encrypted).
- **Join a game** — enter a room code (or open `…/index.html#CODE`).
- **Pass & play** — classic hotseat on one device with privacy hand-off screens. Works fully offline from `file://`.

## Features

- Full base-game rules, engine-enforced: snake-draft setup, distance rule, robber/7s with private discards, dev cards with timing rules, harbors (4:1 / 3:1 / 2:1), finite bank with shortage rule, Longest Route & Largest Force with break/tie handling, win at 10 VP on your own turn.
- First-game coach: optional contextual tips walk new players through setup and their first couple of turns.
- Tabbed, plain-English "How to play" guide with a visual cost table.
- Zero dependencies: one HTML file, hand-rolled MQTT 3.1.1 client, all art inline SVG.

Personal project; no affiliation with the original game's publisher, no official assets used.
