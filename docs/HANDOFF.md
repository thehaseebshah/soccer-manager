# Gaffer: handoff for the next coding agent

Written at the end of a long Claude Code session so another agent (ChatGPT Codex) can continue without the chat history. The human owner of this project is closing the chat, so **this file and the code are the only context you have**. Read it fully before changing anything. Where a fact was not verified, it says so.

- Repository: https://github.com/thehaseebshah/soccer-manager
- Working branch: `claude/magical-volta-414s0d` (all work is on it; no pull request has been opened; no other branch exists on the remote)
- State at handoff: working tree clean, local `HEAD` equals `origin/claude/magical-volta-414s0d` (commit `b037a3e`, 6 commits)
- Checks at handoff: `npx tsc --noEmit` clean, `npx expo lint` clean, `npx jest` 21 of 21 passing, `npx expo export --platform web` builds

Do not open a PR, merge, or push to another branch unless the user asks. Ask them which branch and pull-request flow they want before you start.

---

## 1. What this project is

**Gaffer** is a club-management app for soccer coaches and club owners, for iOS, Android and web from one Expo / React Native codebase.

The user's request, in their words: *"a unique app for coaches or owners of soccer clubs… features that are unique or a combination of features that is unique"*, mobile first for Android and iOS and also a web app, *"not a prototype, a full app"*. They later asked for an investor-style demo kit to present to their manager, who is **the CEO of the company this project is being created for**. The company's name, market and business model are not known to this session. Do not invent them.

The concept, chosen after market research, is the combination that no product found in the research covers: **fair playing time + wage budget and contracts + player development, on one shared squad dataset**.

### What the research found (limited, mostly vendor material)

Five web searches in this session. Treat as signals, not data.

| Segment | Examples found | Gap |
|---|---|---|
| Club admin | PlayMetrics, TeamSnap, SportsEngine, Spond, 360player, Byga | Little help with selection, fairness or development |
| Video and AI analysis | XbotGo Pro Soccer (Sept 2026), Veo, Hudl | Tied to a camera, separate from selection and budget |
| Load and wellness | Catapult, Kitman, Playermaker, AthleteMonitoring | Professional pricing, hardware, weak youth evidence |
| Squad and finance planning | Only an academic paper | No product found for non-professional clubs |

One comparison site reported that Sports Connect merged with PlayMetrics in 2025 and that PlayMetrics acquired SportsEngine in May 2026. That came from a single comparison page and should be verified before it is quoted outside an internal meeting. Sources are listed in `demo/presentation-content.js` (`sources`).

---

## 2. Open requests you should know about

1. **DojoraX (unresolved).** The user asked: *"Look for the app DojoraX and include its features."* Four web searches (plain name, with soccer terms, spelling variants, app stores) found nothing. The previous agent told the user and asked for a link, a feature list, screenshots, or the developer, plus whether it is their company's own app, a competitor, or a possible merge target. **No answer was received before the chat closed.** Nothing about DojoraX is in the code, the presentation script or the PDF. Do not guess its features. When the user supplies details:
   - competitor: add a row to the landscape table and a Q&A entry in `demo/presentation-content.js`;
   - the company's own app: add an integration or "what we reuse" section;
   - possible merge: add a feature-overlap table.
   Then regenerate the artifacts (section 8).
2. **Nothing else was pending** when the chat closed. The last deliverable (the feature-guide PDF) was delivered and committed.

---

## 3. Stack and conventions

| Item | Value |
|---|---|
| Framework | Expo SDK `~58.0.23`, React Native `0.88.1`, React `19.3.0`, `react-native-web ^0.21.4` |
| Routing | Expo Router `~58.0.30`, routes in `src/app/`, typed routes on |
| Language | TypeScript `~6.0.3`, strict |
| State | `zustand ^5` with `persist` middleware on AsyncStorage (localStorage on web) |
| Charts | hand-written with `react-native-svg` |
| Tests | Jest 30 with `jest-expo`, one file: `__tests__/domain.test.ts` |
| Path alias | `@/*` maps to `src/*` (no `baseUrl`; TS 6 deprecates it) |

**Read `AGENTS.md` first.** It says Expo changes between SDKs and that you must fetch the versioned docs (`https://docs.expo.dev/versions/v58.0.0/`, `https://docs.expo.dev/llms.txt`) before writing Expo, EAS or React Native API code. Use `npx expo install <pkg>` to add packages, never plain `npm install <pkg>`. Run lint and typecheck before declaring a task done.

Commands:

```bash
npm install
npm run web          # browser
npm run ios          # needs macOS or Expo Go
npm run android      # needs emulator or Expo Go
npm test             # domain tests
npm run typecheck
npm run lint
npm run build:web    # static export to dist/
```

On first launch the app shows a welcome screen. **Tap "Load demo club"** for a populated semi-pro club (19 players, a season of results, contracts, observations, training attendance).

---

## 4. Architecture

```
src/
  domain/        pure TypeScript, no React. The product logic lives here.
    types.ts       data model (Player, Fixture, Club, LiveState, ...)
    lineup.ts      formations, quota logic, Hungarian assignment, rotation planner
    live.ts        match clock and substitution accounting (pure functions)
    fairness.ts    season stats, fairness index, under-minimum flags, parent explainer text
    budget.ts      wage budget, 24-month projection, retention risk, scenario engine
    ratings.ts     skill weights, overall rating, age-curve projection, focus progress
    report.ts      player progress report text
    seed.ts        deterministic demo club generator
    util.ts        dates (local-time strings), money formatting, ids
  store/
    useClub.ts     the single zustand store + all actions, persisted
    derived.ts     useDerived(): memoised selectors shared by screens
  ui/
    kit.tsx        design kit (Screen, Card, Btn, Chip, Segmented, Field, Stepper, Bar, confirmAction, notify, ...)
    charts.tsx     Sparkline, BudgetChart
    Pitch.tsx      pitch with positioned player nodes
    theme.ts       light and dark tokens, useTheme()
  app/             Expo Router screens
    _layout.tsx      root stack, hydration gate, redirects to /welcome when there is no club
    welcome.tsx      club setup with presets, demo loader
    settings.tsx     club rules, backup/restore, erase
    scenario.tsx     scenario lab
    (tabs)/          index (Home), squad, matchday, finance, develop
    player/          [id] profile, edit, observe
    fixture/         [id] plan + fairness preview, edit, live
    training/        [id]
demo/              presentation tooling (section 8). Not part of the shipped app.
docs/              presentation kit, feature guide PDF, this file
```

Design rule that has held so far: **screens stay thin, logic stays in `src/domain` and is unit tested.** Keep it that way.

### Data model essentials

- Dates are strings, parsed as **local time**: `YYYY-MM-DD` and `YYYY-MM-DDTHH:mm`. See `util.ts`.
- `Player` has `ratings` (8 skills, 1 to 10, half-point steps), `contract?` (annual wage, start, end), `focus` (up to 3 skills) and `focusTargets`. History is stored as `Observation` snapshots (full ratings each time); `player.ratings` is always the latest.
- `Fixture` holds `availability`, an optional `plan` (`periods[windowIndex][slotIndex] = playerId`), `live` state, `minutes`, `starters`, `result`, `events`.
- Persistence key `gaffer-data-v1`, persist `version: 1`, **no migrations are defined yet.** If you change the data shape, add a `migrate` function.
- Export is JSON (`exportData`), restore is paste-in (`importData`); both live in the store.

---

## 5. The core logic, and the decisions behind it

### Rotation planner (`lineup.ts`)

- A match is split into `periods` rotation windows (default 6 for 90 minutes).
- `computeQuotas` decides how many windows each player gets. **Keepers and outfield players are separate pools.** Keepers share the goal slot; outfield players share everything else. If no keeper is available, everyone is pooled and the best fit goes in goal (with a warning).
- The guaranteed minimum is `ceil(minPct/100 * periods)` windows. If that is infeasible, the best feasible minimum is used and a warning is returned. Extra windows are distributed by a score mixing season-minutes deficit and rating, controlled by `balance` (0 Develop, 0.5 Balanced, 1 Compete).
- `planRotation` assigns each window with the **Hungarian algorithm** (`hungarian`), cost based on position fit, remaining quota urgency, rating (scaled by `balance`) and a small continuity bonus (keeps players in the same slot). A player whose remaining quota equals the remaining windows is forced on (+100). Keepers placed outside goal and outfield players placed in goal get -100 whenever a keeper exists.
- History: an early version let both keepers play outfield to satisfy the quota. That was found in a screenshot and fixed; there is a test.

### Live match (`live.ts`)

Pure functions over a `LiveState` (clock, who is on, `enteredAt`, `accruedMs`). `start`, `pause`, `applyLineup`, `substitute`, `finish`. The screen (`fixture/live.tsx`) ticks every 500 ms and persists state through the store, so a refresh does not lose the match. `finish` rounds minutes to one decimal.

### Fairness (`fairness.ts`)

- `share` = minutes played / total length of matches the player was available for (availability `yes`, or minutes > 0).
- Flags need `status === 'fit'`, at least 2 available matches and `share < minMinutesPct`.
- Fairness index = `1 - sd/mean` of shares, scaled 0 to 100, needs at least 3 players with 2+ available matches.
- The per-match "under the minimum" red bar has **one minute of tolerance** (a late substitution should not look like a breach). That was added deliberately.

### Budget (`budget.ts`)

`monthlyProjection` evaluates each month at the 15th. `retentionRisks` considers contracts with at most 270 days left. `runScenario` supports release (payoff % of remaining wages), renew and sign; it warns on fewer than 2 keepers, position gaps below ideal by more than 1, budget over 100% or within 5%, squads smaller than format + 3, and a projected over-budget month. Ideal squad shape per format is in `SQUAD_NEEDS` (11-a-side: 2 / 6 / 6 / 4).

### Ratings (`ratings.ts`)

`overall` is a position-weighted mean of the skills on a 0 to 100 scale. `expectedYearlyGrowth` and `projectOverall` are a **simple age curve, labelled as a heuristic in the UI.** Do not present them as predictions.

### Demo data (`seed.ts`)

Deterministic (`rng(20260)`), dates relative to "now". The past season is simulated by a "traditional coach" who favours the best XI, **on purpose**, so fairness alerts appear on first launch. The next fixture is generated with enough confirmed players for a full rotation (a test guards this).

---

## 6. Gotchas learned the hard way

- **Expo Router tab screens stay mounted.** The DOM contains the hidden tabs' text too, so text locators match twice. In automation scope them, for example `getByText(/^\d+\. Jordan Blake$/)` for the squad list entry, or use `.filter({ visible: true })`.
- **Hooks must run before any early return** (a `useMemo` after `if (!f) return` once broke `fixture/[id].tsx`).
- The `react-hooks/purity` lint rule forbids `Date.now()` in render. Use a lazy initialiser: `useState(() => Date.now())`.
- On web, `confirmAction` and `notify` (in `ui/kit.tsx`) use `window.confirm` and `window.alert`; on native they use `Alert`. Playwright must accept dialogs (`page.on('dialog', d => d.accept())`).
- TypeScript 6 reports `baseUrl` as deprecated; `tsconfig.json` uses `paths` only and `"types": ["jest"]`.
- `Txt` accepts `onPress` and renders it as a link; used on the Develop tab for player names.
- The "count the maybes as available" switch on the fixture screen is local state, not persisted.
- Changing a fixture's format, formation or number of windows clears its plan (by design).

---

## 7. What is and is not verified

Verified in this session:
- Typecheck, lint, 21 unit tests, production web export.
- Scripted Playwright walkthroughs of the web build at phone size (390 px wide) and at desktop width, with zero console errors: demo load, planning, live match with an accelerated clock, minutes and parent explainer, add player, scenario lab, finance, develop, observation, progress report.

**Not verified:**
- Running on real iOS or Android devices or simulators. No EAS build or dev build was made. Expect to find native-only issues (safe areas, keyboard handling, the share sheet, Android back behaviour).
- Accessibility audit, performance with large squads, dark mode on real devices (tokens exist for both themes; only light was screenshotted).
- The market research (see section 1).

Not built:
- Accounts, cloud sync, backend (data is local to the device).
- Notifications, parent or player replies to availability requests, any parent-facing app.
- Registration and payments, multiple teams, spreadsheet import, video or GPS integration, localisation.
- `eas.json`, CI, any deployment of the web app, real app icon and splash (template assets, splash background set to the brand green), real bundle identifiers (`app.gaffer.club` is a placeholder).
- UI tests in the repository. The Playwright scripts in `demo/` are demo tooling, not a test suite.

---

## 8. The presentation kit (secondary deliverable)

The user will present this project to their CEO. Everything is in `docs/presentation/` and is reproducible from `demo/`.

| Artifact | Where | Notes |
|---|---|---|
| Speaker script (Markdown) | `docs/presentation/PRESENTATION_SCRIPT.md` | Generated. Do not hand-edit. |
| Second-screen media viewer | `docs/presentation/media.html` | Standalone page, deep links like `media.html#owner`, keys 0 to 4, space, arrows, F |
| Demo videos (silent MP4) | `docs/presentation/media/video/` | Four clips plus `gaffer-full-demo.mp4` (about 5 minutes) |
| Screenshots | `docs/presentation/media/screens/` (2x, clean) and `media/framed/` (phone-framed stills) | Simulated demo data |
| Feature guide PDF | `docs/presentation/Gaffer_Feature_Guide.pdf` | 17 pages, 37 numbered features |
| Published web version of the script | https://claude.ai/artifact/BpqQnCN5XMy9sdjhpRrgHd | **Private** to the user's Claude account, can only be updated with Claude's Artifact tool. The repo is the source of truth. |

**Single source of truth for the script text:** `demo/presentation-content.js`. Edit it, then regenerate. Timings are computed (about 150 words a minute, never shorter than the clip), never typed.

Tooling (needs Playwright with Chromium, ffmpeg with libx264, and the web build). In the Claude sandbox Playwright was installed globally, hence `NODE_PATH=$(npm root -g)`; your environment may differ. Playwright is **not** a project dependency.

```bash
npm run build:web
node demo/serve.js &                                   # dist/ plus the phone frame at /__frame, port 8081
NODE_PATH=$(npm root -g) node demo/record.js /tmp/gaffer-media [fairness|live|owner|develop]
demo/encode.sh /tmp/gaffer-media/raw /tmp/gaffer-media/video     # webm to mp4, builds the combined demo
NODE_PATH=$(npm root -g) node demo/screenshots.js /tmp/gaffer-media/screens
node demo/build-presentation.js --media docs/presentation/media \
     --html /tmp/index.html --md docs/presentation/PRESENTATION_SCRIPT.md \
     --media-html docs/presentation/media.html
NODE_PATH=$(npm root -g) node demo/build-features-pdf.js /tmp/pdfwork docs/presentation/Gaffer_Feature_Guide.pdf
```

Notes:
- `record.js` drives the app inside an iframe in `frame.html` (a 1280 x 800 page with captions and a tap cursor). `PACE` (default 1.7) scales all deliberate pauses. The live-match scene uses Playwright's `page.clock.install()` and `fastForward`, and the clip shows an on-screen note that the clock is fast-forwarded. Keep that disclosure if you re-record.
- After changing screens or demo data, the recorded videos and screenshots go stale. Re-record the affected scenes. The narration in `presentation-content.js` quotes real numbers from the demo club (fairness index 55, the second keeper at 2%, 88% of budget used, "45 of 90 minutes", rank 17 of 19). If demo data changes, re-check those against fresh screenshots.
- Media is about 30 MB in git. If it grows, consider Git LFS.

Things to keep honest in any presentation material:
- The demo uses simulated data. No real club, no user numbers, no traction, no market size or pricing has been established. Do not add them.
- The script positions business model, pilot clubs, privacy and "compete or integrate" as **decisions for the CEO**, not conclusions.
- Children's data (names, birth dates, guardians) needs a privacy and legal review before any real club enters data. This is flagged in the script and Q&A.

---

## 9. Suggested next steps (none of this is committed to; confirm priorities with the user)

1. **Get the DojoraX details from the user** and fold them in (section 2).
2. **Run it on real devices.** Create `eas.json`, build a development build (`eas build --profile development`), and fix whatever breaks on iOS and Android. Replace placeholder bundle IDs.
3. **Add a backend behind the store.** Accounts, cloud sync and shared access for coach and owner. The store actions in `src/store/useClub.ts` are the seam. Decide on hosting and privacy first (children's data). Add persist migrations before changing the shape.
4. **Availability replies and notifications** so parents and players can answer from their own phones. This is the biggest gap between the demo and real use.
5. **Test the live-match screen with a real coach.** It is designed for quick taps but has not been used on a touchline.
6. **Validate the research** with a handful of real coach and owner conversations, and pick the first segment (youth, amateur or semi-pro).
7. Engineering hygiene: CI running typecheck, lint and tests; a few component or end-to-end tests (the Playwright flows in `demo/` are a starting point); an accessibility pass; spreadsheet import for squads.

---

## 10. Working agreements from the conversation

- Work on branch `claude/magical-volta-414s0d`; commit with clear messages. Earlier commits end with a `Co-Authored-By` trailer for the Claude agent; follow whatever attribution convention the user wants for yours.
- Do not create a pull request unless the user asks.
- The user prefers being offered a copy of important conversations or documents saved to Google Drive. That was a preference stated to the previous assistant; it does not apply to you unless you have Drive access.
- The previous agent corrected itself several times when testing found problems (see `git log`). Keep verifying by running the app, not only by type checking.
