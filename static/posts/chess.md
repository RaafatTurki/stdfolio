---
name: "How a pawn moves"
date: "2026-09-15"
desc: "I made a chess web app so you don't have to"
---

I built [Chess](https://chess.raafat.io), a small chess web app with an optional [Stockfish](https://stockfishchess.org) bot opponent.

The source code is available [here](https://github.com/RaafatTurki/chessy).

Compared to [Vivid](/blog/vivid), this one is small: no networking, no server logic, just a board, a set of rules, and a WASM engine to play against. But writing the rules engine taught me a few things worth sharing.

---
## Generate first, filter later

My first instinct for move generation was to bake legality directly into each piece's move function: check for pins, check for checks, only ever return moves that are actually legal.

That turned out to be the wrong instinct. The app generates *pseudo-legal* moves first, ones that follow the piece's movement pattern and don't land on a friendly piece, and nothing more:

```ts
export function pseudoLegalMoves(board: Board, from: Square, piece: Piece, enPassantTarget: Square | null) {
  // knight/king/sliding moves, no idea yet whether they leave the king in check
}
```

Then legality is checked afterwards, by simulating the move and asking whether the king is left in check:

```ts
legalMovesFrom(from: Square) {
  const piece = this.board.get(from)
  if (piece == null) return []

  return pseudoLegalMoves(this.board, from, piece, this.enPassantTarget).filter((to) => {
    const simulated = this.board.clone()
    simulated.set(from, null)
    simulated.set(to, piece)
    const kingSquare = simulated.findKing(piece.color)
    if (kingSquare == null) return true
    return !isSquareAttacked(simulated, kingSquare, otherColor(piece.color))
  })
}
```

This is slower than tracking pins incrementally, but it's a lot harder to get wrong. Pins, discovered checks, en passant pins on the fifth rank, they all fall out of the same "would my king be attacked afterwards?" question instead of needing their own special case. For a board this small, the extra cloning is free.

---
## Check, checkmate, and stalemate are the same question

A common trap is treating checkmate as its own detection routine: is the king attacked, and can it not move, and can nothing block or capture the attacker. It never asks that question directly. Instead, after every move it asks one thing:

```ts
private hasAnyLegalMove(color: Color) {
  for (const [square, piece] of this.board.pieces()) {
    if (piece.color === color && this.legalMovesFrom(square).length > 0) return true
  }
  return false
}
```

If the side to move has no legal moves at all, the game is over. Whether that's checkmate or stalemate is just a matter of whether the king happens to be in check at that moment:

```ts
if (!this.hasAnyLegalMove(this.turn)) {
  this.result = { outcome: this.isInCheck(this.turn) ? 'checkmate' : 'stalemate', loser: this.turn }
}
```

Checkmate, stalemate, and "the game continues" all reduce to the same `legalMovesFrom` used for highlighting squares on the board. There's no separate rules path for "is this game over" versus "what can I click on."

---
## Notation is where the edge cases hide

Move generation felt more forgiving to get right than I expected. [SAN](https://en.wikipedia.org/wiki/Algebraic_notation_(chess)) notation turned out to be the fiddlier part, mostly because of disambiguation. `Nf3` is fine until two knights can both legally reach `f3`, at which point one of them needs to become `Ngf3` or `N1f3` or, in rare cases, the fully qualified `Ng1f3`:

```ts
const ambiguous: Square[] = []
for (const [square, other] of game.board.pieces()) {
  if (other === piece || other.type !== piece.type || other.color !== piece.color) continue
  if (game.legalMovesFrom(square).some((m) => sameSquare(m, to))) ambiguous.push(square)
}
if (ambiguous.length > 0) {
  const sameFile = ambiguous.some((s) => s.file === from.file)
  const sameRank = ambiguous.some((s) => s.rank === from.rank)
  if (!sameFile) san += fileLetter(from.file)
  else if (!sameRank) san += String(8 - from.rank)
  else san += algebraic(from)
}
```

Note that this reuses `legalMovesFrom` again rather than pseudo-legal moves. A piece that could *pseudo-legally* reach the square but is actually pinned doesn't count as ambiguous, since it was never a real candidate in the first place.

Getting SAN, [FEN](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation), and check/checkmate suffixes right up front paid off later: the move history panel, the Stockfish integration, and PGN export all just consume the same `history` array without needing to know anything about the board.

---
## Talking to Stockfish

The bot opponent is [Stockfish compiled to WASM](https://github.com/lichess-org/stockfish-wasm), running in a Web Worker and speaking [UCI](https://en.wikipedia.org/wiki/Universal_Chess_Interface), the same text protocol every chess engine speaks:

```ts
async findMove(fen: string, movetimeMs = 700): Promise<EngineMove> {
  await this.ready
  this.worker.postMessage(`position fen ${fen}`)
  return new Promise((resolve) => {
    this.pendingMove = resolve
    this.worker.postMessage(`go movetime ${movetimeMs}`)
  })
}
```

Give it a FEN string and a thinking budget, get back a line like `bestmove e7e5`. The app already had `toFEN()` and a UCI square parser from notation duty, so wiring in the bot was mostly just this wrapper.

The part that actually cost me time wasn't chess-related at all. Stockfish's WASM build uses `SharedArrayBuffer` for threading, and browsers only allow that on a [cross-origin isolated](https://web.dev/articles/cross-origin-isolation-guide) page, one that explicitly opts in with:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Miss those headers and nothing throws. The board still renders, pieces still move, the "Bot" toggle just silently never produces a move, because the worker's handshake never completes. It's the kind of failure that's invisible until you go looking for it, and it means the static `dist/` output isn't quite drop-in-anywhere: whatever serves it needs to send those two headers, which is why it ships with a small Caddy config to do exactly that.

---
## Closing

It didn't need a server, a protocol, or a network diagram. What it needed was a rules engine that didn't try to be clever, generate first, ask "does this leave the king in check" second, and let checkmate fall out of "no legal moves" rather than being its own algorithm.

The interesting bug wasn't in the chess logic at all. It was a couple of missing HTTP headers.

— **Raafat**
