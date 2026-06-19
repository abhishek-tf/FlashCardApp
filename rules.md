# rules.md — Team Coding Rules

Shared rules for everyone building the Flashcard Study App. Keep it simple, ship a working app.
See `CLAUDE.md` for project context and the shared store API.

## Principles
- **KISS** — simplest thing that works. No clever one-liners.
- **DRY** — shared logic (id gen, selectors, streak/revision math) lives in `store/helpers.js`. Don't copy it.
- **YAGNI** — build only the listed features. No extra libs, no abstractions "for later".
- **Working > polished** — get it functional first, style after.

## React conventions
- Function components + hooks only. One component per file; filename matches component (`DeckList.jsx`).
- Read data from `useApp()` state; change data only via store actions. **Never mutate state directly.**
- Always use a stable `key` (the entity `id`) when mapping lists.
- Keep components focused — if one grows past ~120 lines, split it.
- Lift nothing into global state that's purely local UI (e.g. "is this card flipped", form inputs) — use `useState`.

## State & data rules
- `localStorage` is the single store; Person 1's `AppContext` handles persistence — no other component touches `localStorage`.
- IDs come from `helpers.uid()` — never hand-roll IDs.
- Money/counts are plain numbers; timestamps are ISO strings or `YYYY-MM-DD` for dates.
- `deleteDeck` must cascade-delete its cards. Every review must update the card's counts + `lastReviewed`.

## Naming
- Components: `PascalCase`. Functions/vars: `camelCase`. Constants: `UPPER_SNAKE`.
- Be descriptive: `deckId`, `cardCount`, `handleFlip` — never `x`, `tmp`, `data`, `obj`.
- Event handlers: `handleX` (e.g. `handleSubmit`, `handleDelete`).

## Styling
- Tailwind utility classes inline. No separate CSS files beyond `index.css`.
- Reuse the same spacing/color patterns across views so it looks consistent. Pick a primary color and stick to it.

## Git / collaboration
- **Stay in your assigned folder** (see ownership in `CLAUDE.md`). This is how we avoid merge conflicts.
- Person 1 pushes the scaffold + working `useApp()` first; everyone pulls before building.
- Commit small and often with clear messages (`feat: add CardForm`, `fix: shuffle order`).
- Pull from main frequently. If you need an API that doesn't exist yet, ask Person 1 — don't edit their files.

## Quality bar (hackathon-level, but don't skip)
- No `console.log` left in committed code.
- Handle the empty states: no decks, no cards, no search results, deck with <4 cards in quiz.
- App must not crash on a fresh `localStorage` (first-run) — seed/defaults must cover it.
- Test your feature end-to-end in the browser, then refresh the page to confirm it persists.

## Definition of done (per feature)
1. It works in the browser. 2. State persists across refresh. 3. Empty/edge cases don't crash.
4. Code is in your folder and uses `useApp()`. 5. Pushed and pulls cleanly into main.
