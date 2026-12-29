# Dojo Sequence

A training curriculum for learning Tekken 8 characters: ordered lessons and drills first, then a searchable reference for frame data, punishers, combos and matchups.

**Live: [dojo-sequence.vercel.app](https://dojo-sequence.vercel.app)**

![Next.js 16](https://img.shields.io/badge/Next.js-16-black)
![React 19](https://img.shields.io/badge/React-19-149eca)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8)
![PWA](https://img.shields.io/badge/PWA-works_offline-5a0fc8)

![Character select screen titled Choose Your Fighter: eleven playable characters marked ready, ten more shown as locked, and Kazuya selected with 0 of 45 items learned](docs/screenshots/home.png)

## What it does

The characters here have between 56 and 168 tracked moves each, with no obvious place to start. Dojo Sequence teaches the important ones in a fixed order, then stays useful as a reference.

**Learn**

- Curricula for **eleven characters**: Kazuya, Lars, Bryan, Jin, King, Dragunov, Steve, Hwoarang, Yoshimitsu, Devil Jin and Victor.
- Stages and items unlock in order. Locked content stays visible, so the road ahead is always on screen.
- Session mode queues your next items plus the learned ones you have left longest.
- Two quizzes: an untimed one generated from the frame tables, and a timed punish-reaction drill.
- Execution tips written for leverless controllers.

**Look things up**

- **Movelist**: 1,198 moves, searchable by notation, name or property, with filters for height, speed and traits.
- **Punishers**: what to hit at a given disadvantage, by situation.
- **Combos**: 537 routes grouped by launcher.
- **Matchups**: the opponent's fast lows and punishable moves, paired with the answer your character has.

It installs to a home screen, works offline apart from video clips, and saves progress in the browser with JSON export and import.

## How it is built

Next.js App Router, React, TypeScript, Tailwind CSS and Motion. Every page is prerendered and there is **no backend**: no accounts, no database, no API of its own.

```mermaid
flowchart LR
  W[(Wavu Wiki<br/>public API)] -->|fetch scripts| D[Baked JSON<br/>frames, punishers, combos]
  V[verify scripts] -->|diff| D
  W --> V
  D --> S[Static build]
  S --> B[Browser]
  W -->|daily check, sanitised| B
  B <--> L[(localStorage)]
```

### Decisions worth reading

**The data can be checked against its source.** Frame numbers live in one JSON table per character, stamped with game version and verification date. [`verify-frame-data.mjs`](scripts/verify-frame-data.mjs) diffs the tables against Wavu Wiki's live database and exits non-zero on drift. The few values it cannot compare strictly are printed as warnings. Separate scripts check punishers, combos, quiz answers, and even whether the [written notes](scripts/verify-claims.mjs) contradict the numbers they describe.

**Live data is treated as untrusted.** While the app is open it checks a character's table against the wiki at most once a day and highlights anything a patch changed. Anyone can edit a wiki, so [`live-frames.ts`](src/lib/live-frames.ts) only accepts values matching a strict pattern. A vandalised cell is discarded, not rendered.

**The quiz would rather skip than guess.** [`quiz-generator.ts`](src/lib/quiz-generator.ts) builds questions from the frame tables and drops any move whose data is ambiguous. It also guards against a wrong option that is accidentally correct, and against one that gives itself away by formatting.

**Offline without stale shells.** [`sw.js`](public/sw.js) serves hashed build assets cache-first and everything else network-first. Caching HTML first would leave someone on an old page that asks for files that no longer exist.

**Stored data is validated on the way in.** [`store.ts`](src/lib/store.ts) and [`export.ts`](src/lib/export.ts) check everything read from `localStorage` or an imported file, dropping malformed entries instead of crashing.

The Content Security Policy in [`next.config.ts`](next.config.ts) limits outgoing connections to the site itself, Wavu Wiki and the feedback form service.

## Run it locally

Use Node 24. The tests rely on its built-in TypeScript support.

```bash
git clone https://github.com/UmaisNisar/dojo-sequence.git
cd dojo-sequence
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
```

No environment variables are required. One is optional:

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_WEB3FORMS_KEY` | [Web3Forms](https://web3forms.com) access key for the `/feedback` form. Without it the form is disabled and says so. |

The key is public by design: it identifies the destination inbox and cannot read anything back.

## Tests and data checks

```bash
npm test         # unit tests on node:test, no framework
npm run lint
```

The unit tests cover unlock rules, retention, persistence, import validation, the sanitiser for wiki values, the parsers that turn wiki strings into filterable numbers, and the joins between data tables.

| Data check | What it compares |
| --- | --- |
| `npm run verify:frames` | Frame values, levels and damage against Wavu's API |
| `npm run verify:punishers` | Punish sheets against Wavu's punisher pages |
| `npm run verify:combos` | Combo routes against Wavu's combo pages |
| `npm run verify:quiz` | Generated questions against the tables |
| `npm run verify:claims` | Written notes against the values they describe |
| `npm run verify:videos` | Every clip URL still resolves |

### After a game patch

Run `npm run verify:frames`, update the values it reports, re-check any prose that cites them, bump `gameVersion` and `verifiedAt`, and re-run until it passes.

### Adding a character

1. Build the frame table: `node scripts/add-moves.mjs <name> key=Wavu-Id ...`
2. Write the curriculum in `src/data/characters/<name>.ts`.
3. Register it in `src/data/characters/index.ts`, `frames.ts`, `punishers.ts` and `combos.ts`.
4. Run `npm run fetch:videos`, `fetch:punishers` and `fetch:combos`.
5. Run the verify scripts above.

The UI, routing and progression code do not special-case characters, so the new pages appear once the data is registered.

## Project layout

```
src/app/         routes, all prerendered
src/components/  UI components and one view per screen
src/data/        curricula plus baked frame, punisher and combo tables
src/hooks/       progress state, live frame checks, swipe
src/lib/         progression rules, move parsing, quiz, storage, import/export
scripts/         fetch and verify tools
tests/           unit tests
```

Unlock and retention rules live only in [`progression.ts`](src/lib/progression.ts), and move parsing only in [`move-traits.ts`](src/lib/move-traits.ts). Components do not re-implement either.

## Privacy

Training progress never leaves the browser. The live site uses Vercel Web Analytics for aggregate traffic. Feedback goes straight from the browser to Web3Forms with your message, browser string and window size, plus an email address only if you give one.

## Status and limitations

- The bundled tables were verified in August 2026 against game version 3.02.01. The app warns when a table is more than 120 days old and no live check has succeeded.
- Ten more characters are listed as locked. They have no content yet.
- Marking an item learned is your own call. The app does not read controller input.
- Progress lives in one browser. Moving devices means exporting and importing a file.
- The data checks are run by hand; there is no CI workflow in the repository.

Dojo Sequence is a fan-made training tool and is not affiliated with Bandai Namco.
