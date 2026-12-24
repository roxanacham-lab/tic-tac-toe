# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Branch strategy

- `code` — code-first version of the game.
- `spec` — design-first version of the game.
- Both branches are built from the same underlying product brief; they represent two different approaches to arriving at the same product, not two different products.

## Conventions and decisions

- Prototype direction chosen from `problem-brief.html`'s recommendations was **#1, straight build**: everything lives in one self-contained `index.html`, no separate modules/build step. Carried through from prototype to finished v1.
- Win-line draw, cell highlight, and confetti on a win were added deliberately during playtesting and kept in the finished v1, even though the original brief listed "animation" as out of scope. Playtest feedback said a win "felt fake" without them — see `problem-brief.html` §8 for the full round-1 feedback this responded to.

## Build / test / run

No build step — `index.html` is a single self-contained file (inline CSS/JS, no dependencies).

- Run it: open `index.html` directly in a browser (double-click, or `open index.html` on macOS).
- If a local server is ever needed (e.g. to avoid `file://` quirks): `python3 -m http.server`, no install required.
- No test suite exists.

## Architecture

Single-file, straight-build architecture (`index.html`):

- Game state is a handful of top-level variables: `board` (array of 9 cells, `"X"`/`"O"`/`null`), `gameOver`, `winningLine`, `awaitingComputer` (true while the computer's delayed move is pending), and `computerTimeoutId` (so a reset can cancel a pending computer move).
- `render()` does a full rebuild of the board's DOM from `board` on every state change — no partial updates, no virtual DOM.
- Player is always `X` and moves via click; computer is always `O` and moves automatically (random empty cell, ~300-500ms delay) via `computerMove()`/`setTimeout`.
- Win/tie detection (`checkWinner()`, `isTie()`) and the win-line/confetti effects are plain functions, no framework.

## Family face-off (`family-faceoff.html`)

A separate two-family survey game, also one self-contained file (its only outside request is Google Fonts, with fallbacks). Not linked from `index.html`.

- `S` holds all game state; `S.phase` moves through `setup → buzz → face → choose → play → steal → over → final`, then the optional final round `xpick → xready → xrun → xshow` (`xready` to `xshow` once per player) `→ xend`, with its state in `S.fast`. `mark()` snapshots `S` for Undo before each change, then `draw()` re-renders.
- Questions are the `Q` text block, one per line: `question|answer:points:other,accepted,wordings;…`, highest points first, at most 100 points a question.
- Final round questions are a separate block, `FQ`, in the same format. Keep top answers at 40 or below and the five highest under 200 combined, so the first player can never win alone.
- `match()` judges typed answers (ignores filler words, endings and small typos).
