![The Altar table: the altar and deck in the middle, the CPU hand at the top, the player hand at the bottom, a score panel and End Turn button](docs/media/table.jpg)

# Altar

A one-player card game against a computer opponent, played in the browser. You and the CPU take turns throwing cards onto an altar at the centre of the table. The first to empty their hand wins.

## Features

- Standard 52-card deck, dealt with shuffle, draw and throw animations
- Turn-based play against a CPU opponent that plays a matching card when it has one and draws when it does not
- Hand limit of 10 cards, with on-screen hints for the current turn
- Altar with stacked cards, win and game-over sequences, explosion particle effects and a play-again button
- Player score kept between rounds
- Sound effects and two soundtrack files
- Window resizing handled by the Phaser scale manager

## How to play

1. Press PLAY.
2. On your turn, throw a card from your hand onto the altar. It must match the suit or the rank of the card already there.
3. If you have no valid card, draw from the deck, then press End Turn.
4. The CPU plays the same way. Whoever runs out of cards first wins.

## Stack

- Phaser 3 for rendering, tweens, input and audio
- React 18 to host the game canvas
- Vite 5 for development and bundling
- ESLint

## How it's built

`src/game/main.js` creates the Phaser game with a `Start` scene and a `Game` scene. `Game` is a thin coordinator. The rules live in small classes under `src/game/components/`:

- `gameCards`: deck, shuffling and dealing
- `gamePlayer` and `gameCPU`: the two hands and their turn logic
- `gameAltar`: the pile in the middle and the card-throw animation
- `gameUI` and `gameHints`: buttons, score and on-screen messages
- `scenes/GameOver.js`: win and game-over sequences

`src/game/EventBus.js` lets the Phaser scenes tell the React shell when a scene is ready.

## Run locally

Requires Node.js.

```bash
npm install
npm run dev-nolog     # development server
npm run build-nolog   # production build in dist/
```

`npm run dev` and `npm run build` do the same but first run `log.js`, which sends one request to a usage counter from the original Phaser template. The `-nolog` scripts skip it.

## Licence

The project started from the Phaser React template, whose MIT licence is in `LICENSE`.
