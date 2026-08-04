# Tic Tac Toe

<!-- github-readme-standard: compact -->

Tic Tac Toe is a React learning project that implements a playable 3×3 board, winner detection, and move-history navigation.

## What it demonstrates

The game keeps immutable board snapshots in component state. A player can jump back to any recorded move, while `calculateWinner` evaluates the eight winning lines.

## Run locally

Requirements: Node.js and npm.

```sh
npm install
npm start
```

Open the URL reported by Create React App.

## Status and limitations

- This is a tutorial-scale project, not a maintained game product.
- It has local single-browser play only: no network play, persistence, authentication, or AI opponent.
- The configured React test command currently finds no test files and exits non-zero in CI mode.
- The repository has no detected top-level license, so reuse terms are not currently granted.

## Verify

```sh
npm run build
```

## License

No license is currently granted.
