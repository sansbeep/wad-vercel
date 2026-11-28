# WAD

A single static page (`index.html`). No build step, no server code. Fonts and art are embedded, so it also works offline except for online play.

## Deploy to Vercel

**Easiest (no tools):** go to https://vercel.com/new, drag this whole `wad-vercel` folder onto the page and press Deploy. You get a live URL like `https://wad-xxxx.vercel.app`.

**With the CLI:**
```
cd wad-vercel
npx vercel        # first deploy (preview)
npx vercel --prod # production URL
```

**Or via GitHub:** push the folder to a repo, import it in Vercel, leave all build settings empty (framework "Other", no build command, output directory = root).

## What is in the site
- Home, Play, Bots, Learn, History, Rules, Profile, Settings
- Learn has four tabs: Basics (guided tutorial), Openings (15 named openings with diagrams, plans, risks and counters), Strategy (principles and Wad-placement ideas) and Puzzles (8 deduction puzzles, each with exactly one solution)
- 5 bots with ratings, a Elo-style player rating, win/loss history, badges
- Game room with a checkered board that faces each player, turn counters, move list, secret sheet, action buttons
- Game review with Coach Maren: every action of a saved game is graded and explained. "What they could know" (Fair) judges each move against the odds the player actually had, not against where the enemy pieces really were, and the enemy Wad and Nub stay hidden on the board (Peek shows them). "With hindsight" shows both secret sheets. You get a Coach's letter (accuracy, the turning points, the habits to fix, links to the matching Learn lessons), a comment on every move, an HP chart, and Best / Wad odds / Nub odds overlays. Grades: Masterstroke, Sharp, Bullseye, Solid, Playbook, Slip, Fumble, Overlooked, Howler
- Play with a Coach: play a bot with Coach Maren beside you. She comments on each of your moves as you make them (using only what you could know), and Ask Coach gives a nudge or a stronger hint. Coach games are unrated practice and do not count as a bot win
- Pass-and-play on one device, and online play with a five-letter room code (peer-to-peer, needs internet for the first handshake)
- Light and dark mode, four board themes, coordinates toggle, sound and speed settings

Ratings, history, puzzle progress and settings are stored in the browser (localStorage) on each device.
