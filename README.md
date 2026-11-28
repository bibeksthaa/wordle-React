# Wordle Clone – React

A functional clone of the Wordle word game built with React 18 and Vite.

**Author:** Bibek Shrestha

## Features
- 6 × 5 game board (6 guesses, 5 letters each)
- Physical keyboard (`keydown`) **and** clickable on-screen keyboard
- A–Z only, max 5 letters per row, Backspace and Enter support
- Green / yellow / gray tile feedback with correct duplicate-letter handling
- On-screen keyboard keys synced to the same colours
- Win state (input halts) and loss modal that reveals the hidden word
- "Play Again" to start a new random game

## Getting started
```bash
npm install
npm run dev        # open the printed URL, e.g. http://localhost:5173
```
Production build: `npm run build` then `npm run preview`.

**Demo tip:** add `?word=CRANE` to the URL to fix the hidden word (useful for recording a walkthrough).

## Project structure
```
src/
├── App.jsx                  # centralized state + input handling
├── main.jsx                 # React entry point
├── components/
│   ├── GameBoard.jsx        # builds the 6 rows
│   ├── Row.jsx              # 5 tiles per row
│   ├── Tile.jsx             # single letter tile with status class
│   ├── Keyboard.jsx         # on-screen keyboard
│   ├── GameOverModal.jsx    # win / loss dialog
│   └── Toast.jsx            # "Not enough letters" message
├── data/words.js            # hidden word list
├── utils/gameLogic.js       # evaluateGuess + keyboard status logic
└── styles/App.css           # grid layout + conditional colour classes
```
