# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file Tic Tac Toe web app — all HTML, CSS, and JavaScript live in `tictactoe.html`. There is no build step, no dependencies, and no package manager.

## Running the App

Open `tictactoe.html` directly in a browser:

```
start tictactoe.html
```

## Architecture

Everything is in one file (`tictactoe.html`):

- **CSS** (inline `<style>`) — dark navy theme, 3×3 CSS grid board, cell animations
- **Game state** — `board` (9-element array), `current` (active player), `over` (game ended flag), `scores` object
- **`WINS`** — the 8 winning index combinations, used by both `checkWin()` and `bestMove()`
- **`bestMove()`** — greedy AI: win if possible → block X → prefer center/corners/edges. Not a full minimax implementation, so it is beatable.
- **`render()`** — rebuilds the board DOM from scratch on every state change

## GitHub

- Remote: `https://github.com/SlippinJimmy-2025/tictactoe`
- Default branch: `main`
