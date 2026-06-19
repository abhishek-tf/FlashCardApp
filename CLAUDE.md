# CLAUDE.md — Flashcard Study App

> Project context for all team members and their Claude Code sessions.
> Read this before writing any code. Companion file: `rules.md` (coding rules).

## What we're building

A single-page **Flashcard Study App** — a 45-minute hackathon build, team of 3.
Single local user, no login, no backend. All data lives in `localStorage`.
**Prioritize a working app over polish.**

## Stack

- **Vite + React** (JavaScript, function components + hooks only)
- **Tailwind CSS v4** — via `@tailwindcss/vite` plugin + `@import "tailwindcss";` in `src/index.css`
  (no `tailwind.config.js`, no PostCSS file)
- **State:** React Context + `useReducer`, persisted to `localStorage` on every change
- **No router** — views switch via a `view` field in global state
- **No other dependencies** unless the whole team agrees (YAGNI)

## Data model (source of truth)

```js
deck     = { id, name, category, createdAt }
card     = { id, deckId, question, answer, difficulty /* 'easy'|'medium'|'hard' */,
             isFavorite, correctCount, incorrectCount, lastReviewed }
progress = { streakCount, lastStudyDate, totalReviewed }
state    = { decks:[], cards:[], progress:{}, view:'decks', activeDeckId:null }
```

Never invent new fields without telling the team — these shapes are a shared contract.

## Shared store API — `useApp()` from `src/store/AppContext.jsx`

Returns `state` plus these actions (Person 1 owns the implementation; everyone else only consumes):

- **Decks:** `addDeck(name, category)`, `updateDeck(id, fields)`, `deleteDeck(id)` *(cascade-deletes its cards)*
- **Cards:** `addCard(deckId, {question, answer, difficulty})`, `updateCard(id, fields)`, `deleteCard(id)`,
  `toggleFavorite(id)`, `setDifficulty(id, level)`, `recordReview(id, isCorrect)`
- **Nav:** `goTo(view, deckId?)`
- **Selectors:** `searchCards(keyword)`, `getDeckProgress(deckId)` → `{percent, mastered, weak}`,
  `getRevisionQueue(deckId)`, `registerStudyDay()`

Read your component data from `state`; never mutate it directly — always go through an action.

## File ownership (avoid merge conflicts — stay in your folder)

```
P1  src/main.jsx, App.jsx, index.css, store/AppContext.jsx, store/helpers.js,
    components/NavBar.jsx, components/decks/*
P2  components/cards/*, components/study/*
P3  components/quiz/*, components/search/*, components/favorites/*, components/progress/*
```

If you need a change in someone else's file (e.g. a new action), ping them — don't edit it yourself.

## Feature checklist (all in scope)

P0: deck CRUD · card CRUD with tag · study flip · shuffle · search across decks
P1: correct/incorrect counts · per-card difficulty · favorites + filtered view ·
revision queue (Hard/incorrect surface more) · progress % + mastered/weak · streak counter · quiz mode (MCQ + timer + score)

## Run it

```bash
npm install
npm run dev   # then open the Vite URL
```

## Out of scope (do NOT build)
User registration/login, multi-user accounts, sync, any backend/server.

> Note: a `CLAUDE.md` in the parent `Downloads/` folder describes an unrelated Java
> "CampusPay" project — **ignore it**. This file governs the Flashcard App.
