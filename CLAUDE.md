# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A browser tic tac toe game in a single self-contained file, `tic-tac-toe/index.html`, with inline CSS and JS. There is no build step, no dependencies and no test suite. GitHub repo: `davidchick/tic-tac-toe`. Run it by opening the file in a browser.

The look is an 80s 8-bit arcade/console game: Press Start 2P font (Google Fonts), a NES-like palette in `:root` CSS variables, scanlines, blinking text, pixel-art X/O sprites and chiptune sound effects.

## Deployment

A copy is live at https://davidchick.com/tictactoe/, linked from the projects page (repo `davidchick/projects`, local `../projects`, whose CLAUDE.md has the SSH and preview details). The server copy does **not** update itself. After changing the game, show the owner a local preview and get approval, then upload:

```
rsync -av tic-tac-toe/index.html davidchick:public_html/tictactoe/
```

## Architecture (the inline `<script>`)

- All game state lives in one object `S`: `{board, hist, mode:'cpu'|'2p', diff:'easy'|'hard', first, score, over}`. `board` is 9 cells of `'X'|'O'|''`. `hist` is the move stack used by undo.
- `play(i)`, `undo()` and `newRound()` change `S`, then call `render()`. `render()` rebuilds the whole board and all labels from `S`; there's no incremental DOM patching.
- Whose turn it is comes from the move count and `S.first`, so it is never stored. `newRound()` swaps who goes first after each played round.
- The human is always X and the CPU is always O. In CPU mode, `undo()` pops two moves so it returns to the human's turn. CPU moves are delayed with `queueCpu()`; clear `cpuTimer` on any state reset.
- AI: full minimax with depth scoring, so HARD never loses. EASY plays a random free square 70% of the time and the minimax move otherwise.
- The X/O sprites are drawn by `sprite()` from ASCII rows (`#` = pixel) into SVG rects, with a drop-shadow copy offset by one pixel.
- Sound uses the Web Audio API through `sfx()`/`SFX`. Mute is saved in `localStorage` under `ttt-mute`.
- The `window.claude?.hot` calls at the bottom keep state across hot reloads when the page runs as a Claude artifact. They do nothing in a normal browser; keep them.
- Keyboard: 1–9 picks a square, N starts a new game, U or Z undoes, M toggles sound.
