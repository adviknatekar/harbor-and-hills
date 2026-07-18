# Catan Recreation — Codex Handoff Spec

Personal-use, local hotseat recreation of the Catan base game. Not for publication or distribution — do not include Catan branding/logos/official artwork; use original visuals.

## Deliverable

**One self-contained file: `catan-recreation.html`.**

- Opens by double-clicking in any modern browser (Chrome/Edge). No server, no build step, no network requests, no external CDNs, no installs.
- All CSS and JavaScript inline in the file. All graphics drawn with SVG/CSS (no image files, no base64 photo assets).
- Vanilla JS (or a single inlined micro-framework if you must — but vanilla preferred for zero dependencies). ES2020+ is fine.
- Must work fully offline.

## Game scope — FULL base game (3–4 players)

Implement complete official Catan base rules (1995 base game, 3–4 players). Checklist — every item is required:

### Board & setup
- 19 hexes: 4 wood (forest), 4 sheep (pasture), 4 wheat (fields), 3 brick (hills), 3 ore (mountains), 1 desert.
- Number tokens 2–12 (no 7), correct distribution: one each of 2 and 12; two each of 3,4,5,6,8,9,10,11. Desert gets no token.
- Randomized board each game: shuffle hex placement and token placement, with the official constraint that **6 and 8 tokens may never be adjacent to each other**. (Implement a reshuffle-until-valid or constrained placement.)
- 9 ports on the coast in the official layout positions: four generic 3:1, five resource-specific 2:1 (one per resource). Port positions fixed to standard frame layout; which specific port sits where may be randomized.
- Robber starts on the desert.
- Setup phase: snake draft. Player order randomized. Each player places 1 settlement + 1 adjacent road in turn order, then a 2nd settlement + adjacent road in **reverse** order. Second settlement grants starting resources: one of each resource from its adjacent hexes.

### Turn structure
1. **Roll phase**: current player rolls 2d6 (animated dice). 
   - Non-7: every settlement adjacent to a hex with that number produces 1 resource for its owner (city = 2). Robbed hex produces nothing.
   - **7**: (a) every player with >7 cards discards half, rounding down — UI must walk each affected player through choosing discards (with the privacy handoff, see Hotseat); (b) current player moves the robber to any other hex; (c) steals 1 random card from one player with a building adjacent to the new robber hex (if any).
   - Bank supply is finite: 19 of each resource. If production would exceed supply for a resource and **more than one player** would receive it, nobody receives that resource this roll; if only one player is affected they take what remains. Bank returns cards spent on builds/trades.
2. **Action phase** (any order, repeatable):
   - **Build road** (1 wood + 1 brick). Must connect to own road/settlement/city. 15 road stock per player.
   - **Build settlement** (1 wood + 1 brick + 1 sheep + 1 wheat). Must touch own road; **distance rule**: no settlement/city on an adjacent intersection. 5 settlement stock.
   - **Upgrade to city** (2 wheat + 3 ore). Replaces own settlement, returns it to stock. 4 city stock.
   - **Buy dev card** (1 sheep + 1 wheat + 1 ore) from a shuffled deck of 25: 14 Knights, 5 Victory Point, 2 Road Building, 2 Year of Plenty, 2 Monopoly.
   - **Play dev card**: max 1 per turn (VP cards exempt — they stay hidden and auto-count); cannot play a card bought this turn (VP exempt). Knight: move robber + steal (does NOT trigger discards). Road Building: place 2 free roads. Year of Plenty: take any 2 resources from bank. Monopoly: name a resource, take all of it from all other players. Knight may be played **before rolling**.
   - **Trade with bank**: 4:1 always; 3:1 with a generic port settlement; 2:1 for the specific resource with that port.
   - **Trade with players**: current player proposes an offer (give X for Y) to a chosen opponent or to all; the target(s) accept/decline on a lightweight handoff prompt. Counteroffers optional (nice-to-have). Only the current player may initiate. No trading of dev cards. No zero-sided trades.
3. **End turn** button passes to next player (with privacy handoff screen).

### Scoring & win
- Settlements 1 VP, cities 2 VP, each VP dev card 1 VP.
- **Longest Road** (2 VP): first player to reach a continuous road of 5+; passes only when strictly exceeded. Correct graph computation of longest path including branching; roads broken by an opponent's settlement mid-chain must be handled (recompute; award can be lost/transferred, and if the previous holder is broken below others' equal lengths, follow official rules: ties leave it unawarded/with prior holder per official ruling — implement official 5th-edition ruling: if broken and tie, card is set aside until someone uniquely exceeds).
- **Largest Army** (2 VP): first to 3+ played knights; passes only when strictly exceeded.
- **Win at 10 VP, only on your own turn.** Immediate win detection (including hidden VP cards) with a victory screen showing final scores, VP breakdown per player, and a "play again" button.

### Rules enforcement
Everything above is **enforced by the engine** — illegal placements/plays are simply not offered or are visibly disabled with a short tooltip explaining why (e.g. "Too close to another settlement"). No honor-system anywhere.

## Hotseat & hidden information

- Start screen: choose 3 or 4 players, enter names, pick colors (from 4 preset accessible colors: e.g. red, blue, orange, white/cream — distinguishable, plus icons so colorblind-safe).
- All input via one keyboard/mouse, players pass the device.
- **Privacy handoff screen** between turns: full-screen "Pass to <name> — click when ready" so the next player's hand/dev cards aren't visible during the swap. Also used for 7-roll discards and trade accept/decline so opponents' hands stay hidden.
- Current player's hand, dev cards, and available actions visible only during their turn.
- Public info always visible for all players: VP (public portion), resource card **counts**, played knights, road lengths, longest road/largest army holders.

## Visual design — clean modern flat

Priority: **pretty, uncluttered, aesthetic**. This is a first-class requirement, not polish-later.

- Flat design: soft muted palette, rounded corners, subtle soft shadows, generous whitespace. Think BoardGameArena/Polytopia clarity, not skeuomorphic clutter.
- Board: crisp SVG hexes with flat resource colors + a simple inline SVG icon per resource (tree, sheep, wheat, brick, mountain). Number tokens as clean circles; 6 and 8 in red; probability dots under numbers.
- Distinct, readable pieces: roads as thick rounded segments, settlements as small house shapes, cities as larger two-tier shapes — all SVG.
- Legal-move highlighting: when building, valid spots glow/pulse; click to place. Hover previews.
- One coherent layout: board center-stage; slim top bar (turn indicator, dice, bank counts); current player's hand as a card tray along the bottom; opponents as compact side panels (name, color, VP, card counts, knights). No modal soup — small inline panels/toasts for events.
- Smooth, restrained animations: dice roll, resource cards flying to hand, robber move. ~200ms, ease-out, nothing bouncy or slow.
- Event log (collapsible, small): "Advik rolled 8", "Maya built a settlement", etc.
- Typography: one clean sans (system stack fine), clear hierarchy. No emoji as game art.
- Responsive enough for a laptop screen (min 1280×720); no horizontal scroll.

## Rules / How-to-play guide (in the UI)

- "How to Play" button always available (start screen + in-game menu).
- Opens a clean overlay with tabbed/scrollable sections: **Goal (10 VP)** · **Setup** · **Your Turn** (roll → trade → build) · **Building costs** (visual cost table) · **Dev cards** (each explained) · **Robber & the 7** · **Trading & Ports** · **Longest Road / Largest Army** · **Winning**.
- Written original-language plain English (do not copy official rulebook text). Use small inline SVG diagrams for the cost table and distance rule.
- Also: a compact always-visible **build-cost reference card** in the corner of the game UI.

## Quality bar / acceptance tests

Codex should self-verify before calling it done:

1. Full 4-player game playable start-to-finish with only mouse clicks; a 3-player game too.
2. Board generation: run 20 generations — token distribution always correct, 6/8 never adjacent, desert robber start.
3. Distance rule, road connectivity, and setup snake order all enforced (try illegal moves — must be blocked).
4. 7-roll: discard-half flow triggers correctly at 8+ cards; robber steal is random and hidden.
5. Longest Road: verify branch cases and the road-broken-by-settlement case.
6. Bank depletion rule works (multi-recipient shortage = nobody paid).
7. Dev card timing rules (no same-turn play, 1/turn, knight-before-roll) enforced.
8. Win triggers only on active player's turn at 10 VP including hidden VP cards.
9. No console errors; file works when opened via `file://` with network disabled.
10. Refresh mid-game: nice-to-have, persist state to `localStorage` with a "resume game?" prompt.

## Non-goals

- No expansions (Seafarers, Cities & Knights), no 5–6 player extension.
- No AI opponents, no online/network play, no sound required (optional subtle SFX toggle is fine).
- No official Catan trademarks, artwork, or rulebook text.
