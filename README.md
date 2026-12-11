# 牆棋2 · Wall Go II

A browser version of **Wall Go II (牆棋2)**, the wall-building territory board game. Two or three players take turns moving pieces on a 7×7 board and building walls to enclose the most squares. Play pass-and-play with friends on one screen, or alone against the computer.

![Wall Go II: a 3-player game in progress](docs/screenshot.png)

The look is a dark underground game room: concrete walls covered in chalk formulas, a cold teal light, a walnut board with wooden wall blocks, lacquered red, blue and yellow pieces, and a hooded **Host** with a glowing mask who comments on the game.

All the game's code, styles and markup are in one file, [`index.html`](index.html), with no build step and no dependencies.

## Play

Open `index.html` in any modern browser. On your own computer you can double-click it, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

Fonts (Noto Serif TC, IBM Plex Sans) load from Google Fonts. Offline, the game still works with fallback fonts.

## Rules

### Goal

Wall off areas of the board. An area holding only your pieces is your territory. When every area belongs to one player, the game ends and the player with the most squares wins. On a tie, the largest single area wins. If that is also tied, the win is shared.

### Your turn

1. **Move** one of your pieces. You must move.
   - **□ Square:** 1 or 2 squares in a straight line.
   - **○ Round:** 1 square, then it may turn 90° for 1 more.
   - No piece can pass through walls, other pieces or the board edge.
2. **Build** a wall on any open side of the piece you moved.

### Modes

- **1:1 (2 players):** each player has 2 □ and 2 ○. Round pieces start on B2/F6 (Red) and F2/B6 (Blue). Square pieces are placed in the order Red, Blue, Blue, Red.
- **3 players:** each player has 1 □ and 1 ○, placed in snake order. Each player has **one wall break**: their piece may pass through one wall on its path, and that wall is removed.
- If you can't move, your turn is skipped. If no one can move, any area shared by more than one player scores 0.

## Play against the computer

Under **Play alone against the computer**, choose a level and your colour, then press **New game vs AI**. Red moves first.

| Level | How it plays |
|---|---|
| Easy | Looks one move ahead and often makes loose or careless moves. |
| Medium | Checks your best reply to each of its moves. |
| Hard | Searches several turns ahead for up to 1.5 seconds per move. |

The AI is plain JavaScript inside `index.html`, so no AI service, account or internet connection is needed. It's a classic game search (negamax with alpha-beta pruning). It scores each position by the territory each side has already secured, then by which player can reach each open square first, then by how freely the pieces can still move. It runs in a background Web Worker so the page stays responsive while it thinks.

The computer plays 1:1 games only, not 3-player games.

## Features

- Single-player mode against the computer at three levels
- Live territory counts for each player
- **Reset move** (or press Esc): cancel your current move before the wall is built. It puts a moved piece back, restores a wall break if you used one, and lets you pick any piece again
- Optional 90-second turn timer
- The Host's commentary: reacts when someone seals off territory and announces the winner
- Responsive layout: the board sits beside the control panel on wide screens and above it on narrow ones

## Origin

This game was first built as a Claude artifact and copied into this repository.
