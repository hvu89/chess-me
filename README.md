# chess-me

A web app for reviewing and understanding your chess games — combining engine analysis from Stockfish with LLM-powered explanations to give you actionable, human-readable feedback on your moves.

## Vision

Most chess analysis tools give you a centipawn score and a best move, but don't explain *why* a move is good or bad in a way that helps you improve. chess-me bridges that gap:

1. **Engine analysis** — Stockfish evaluates positions, flags blunders, mistakes, and inaccuracies, and finds candidate moves.
2. **LLM commentary** — A language model takes the engine's raw output and explains the deeper ideas: tactical themes, strategic implications, and what you should have been thinking.
3. **Game review** — Step through your game move by move, see annotated feedback, and understand the turning points.

## Planned Features

- Import games via PGN (paste or file upload)
- Interactive board to step through moves
- Per-move evaluation bar and classification (blunder / mistake / inaccuracy / good / best)
- LLM-generated explanations for critical moments
- Opening identification and feedback
- Summary report with key stats and takeaways

## Tech Stack (planned)

| Layer | Technology |
|---|---|
| Frontend | TBD (React / Next.js / SvelteKit) |
| Chess engine | [Stockfish](https://stockfishchess.org/) (via WASM or server-side) |
| LLM | Claude API (Anthropic) |
| Chess logic | [chess.js](https://github.com/jhlywa/chess.js) / [chessground](https://github.com/lichess-org/chessground) |
| Backend | TBD |

## Getting Started

> Project is in early planning. Setup instructions will be added once the initial scaffolding is in place.

## Contributing

This is a personal project. Feedback and ideas are welcome via issues.
