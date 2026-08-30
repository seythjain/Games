# Games Collection

A collection of classic browser-based games built with HTML, CSS, and JavaScript. Play a variety of games directly in your web browser with a central hub interface.

## Overview

This repository contains a curated collection of games ranging from puzzle games to action games. All games are implemented using vanilla HTML, CSS, and JavaScript with no external game libraries required.

## Game Hub

**Entry Point**: `games.html`

The main hub page provides:
- Central navigation to all available games
- Search functionality to filter games by name
- Responsive button-based interface
- Stylized UI with dark theme and smooth transitions

## Available Games

### Completed Games

#### **2048**
- **Files**: `2048/index.html`, `2048/script.js`, `2048/style.css`
- **Description**: Number puzzle game where you slide tiles to combine them and reach the 2048 tile
- **Mechanics**: 
  - 4x4 grid of tiles
  - Move tiles up, down, left, or right (arrow keys or WASD)
  - Tiles with matching values merge when moved together
  - Score increases with each merge
- **Objective**: Combine tiles to create the 2048 tile

#### **Hangman**
- **Files**: `Hangman/hangman.html`
- **Description**: Classic word-guessing game
- **Mechanics**:
  - Random word selection from a word list
  - Guess letters one at a time
  - Reveal correctly guessed letters
  - Win by guessing all letters before running out of guesses
- **Word List**: 100+ common English words

#### **Tic Tac Toe**
- **Files**: `ticTacToe/index.html`
- **Description**: Two-player strategy game
- **Features**:
  - 3x3 grid gameplay
  - Two-player alternating turns (X and O)
  - Win detection for rows, columns, and diagonals
  - Tie detection
  - Persistent score tracking using browser cookies
  - Score reset button
- **Objective**: Get three in a row to win

#### **Wordle**
- **Files**: `Wordle/wordle.html`, `Wordle/wordle-La.js`, `Wordle/wordle-Ta.js`
- **Description**: Word-guessing game inspired by the popular Wordle
- **Mechanics**:
  - Guess a 5-letter word in 6 attempts
  - Color feedback:
    - 🟩 Green: Correct letter in correct position
    - 🟨 Yellow: Correct letter in wrong position
    - ⬜ Gray: Letter not in word
  - Support for multiple languages (Latin and Tamil word lists)
  - Immediate feedback on valid words
- **Objective**: Guess the hidden word within 6 tries

#### **Snake (Simple)**
- **Files**: `snake/index.html`, `snake/script.js`, `snake/style.css`
- **Description**: Classic snake game on a canvas
- **Mechanics**:
  - Navigate snake with arrow keys or WASD
  - Eat apples to grow longer and increase score
  - Wrap-around edges (exit one side, enter opposite)
  - Game over when snake collides with itself
- **Objective**: Eat as many apples as possible without hitting yourself

#### **Snake (Hard)**
- **Files**: `hardSnake/game.html`, `hardSnake/script.js`, `hardSnake/helper.js`, `hardSnake/style.css`
- **Description**: Enhanced version of snake with added challenge
- **Difference from Simple Snake**: Increased difficulty mechanics (faster speeds, smaller grid, or additional obstacles)

#### **Pokemon Battle**
- **Files**: `PokemonGame/homeScreen.html`, `PokemonGame/script.js`, `PokemonGame/attScript.js`, `PokemonGame/style.css`
- **Assets**: Multiple GIF animations for Pokémon attacks and battle sprites
- **Description**: Turn-based Pokémon battle simulator
- **Features**:
  - Choose your starter Pokémon (Pikachu, Charmander, Squirtle, Bulbasaur)
  - Select battle difficulty (Easy, Medium, Hard, X-treme, Random, Tournament)
  - Turn-based combat system
  - Move selection with PP (Power Points) tracking
  - HP bars for both player and opponent
  - Animated attack sprites
  - Item system (Potions)
  - Text commentary on battle events
- **Objective**: Defeat opponent Pokémon while managing your HP and PP

#### **Find The Treasure**
- **Files**: `mapGame/choose-your-map.html`, `mapGame/treasure.html`, `mapGame/treasure2.html`
- **Assets**: `mapGame/treasure-map.jpg`
- **Description**: Interactive treasure hunting game
- **Mechanics**: Click on map locations to find hidden treasure
- **Maps**: Multiple map variations to choose from

#### **Tag**
- **Files**: `Tag/index.html`
- **Assets**: `Tag/bckground.png`
- **Description**: Tag-based interactive game
- **Mechanics**: Avoid being tagged or catch others (depending on game mode)

#### **Shooter Game**
- **Files**: `shooterGame/index.html`
- **Assets**: `shooterGame/bckground.png`
- **Description**: Action-based shooting game
- **Status**: Basic implementation (mechanics vary)

### Unfinished Games

Games marked as "UNFINISHED" in the hub:
- **Shooter Game** - Basic framework in place, awaiting completion

## Technical Stack

- **HTML5**: Game structure and markup
- **CSS3**: Styling and animations
- **JavaScript (Vanilla)**: Game logic and interactivity
- **Canvas API**: Used in Snake games for graphics rendering
- **Browser Storage**: Cookies used for persistent score tracking (Tic Tac Toe)

## File Structure

```
Games/
├── games.html                 # Main hub/navigation page
├── 2048/                      # 2048 puzzle game
│   ├── index.html
│   ├── script.js
│   └── style.css
├── Hangman/                   # Hangman word game
│   └── hangman.html
├── PokemonGame/               # Pokémon battle simulator
│   ├── homeScreen.html
│   ├── battleScreenPika.html
│   ├── script.js
│   ├── attScript.js
│   ├── style.css
│   └── [GIF assets for animations]
├── snake/                     # Simple snake game
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   ├── helper.js
│   └── apple.png
├── hardSnake/                 # Challenging snake variant
│   ├── game.html
│   ├── script.js
│   ├── helper.js
│   ├── style.css
│   └── apple.png
├── ticTacToe/                 # Tic Tac Toe game
│   ├── index.html
│   ├── x.jpg
│   └── o.jpg
├── Wordle/                    # Wordle-inspired game
│   ├── wordle.html
│   ├── wordle-La.js          # Latin word list
│   └── wordle-Ta.js          # Tamil word list
├── mapGame/                   # Treasure hunt game
│   ├── choose-your-map.html
│   ├── treasure.html
│   ├── treasure2.html
│   └── treasure-map.jpg
├── Tag/                       # Tag game
│   ├── index.html
│   └── bckground.png
└── shooterGame/               # Shooter (unfinished)
    ├── index.html
    └── bckground.png
```

## How to Play

### Running Locally

1. **Direct Browser Access**: Open any game's HTML file directly in your web browser
   ```
   File > Open File > Select [game]/index.html
   ```

2. **From Game Hub**: 
   - Open `games.html` in your browser
   - Use the search bar to find a game
   - Click the game button to launch

3. **Local Server** (Recommended for full functionality):
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Then navigate to http://localhost:8000/games.html
   ```

### Game Controls

Each game uses standard keyboard controls:
- **2048**: Arrow keys or WASD to move tiles
- **Snake**: Arrow keys or WASD to move
- **Tic Tac Toe**: Mouse clicks to place marks
- **Wordle**: Type letters and press Enter
- **Hangman**: Follow browser prompts for letter guesses
- **Pokemon Battle**: Mouse clicks for move/item selection

## Features

- **No External Dependencies**: All games use vanilla JavaScript
- **Browser-Based**: Play directly in any modern web browser
- **Persistent Scoring**: Some games (Tic Tac Toe) store scores in browser cookies
- **Responsive Design**: Games adapt to different screen sizes
- **Animated Assets**: Pokemon game includes detailed GIF animations
- **Multi-Language Support**: Wordle supports multiple language word lists

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Any modern browser with HTML5, CSS3, and JavaScript ES6+ support

## Future Enhancements

- **High Score Leaderboard**: Implement for all games
- **Mobile Touch Controls**: Add swipe/tap support
- **Difficulty Settings**: Expand for all games
- **Sound Effects**: Add audio feedback
- **Multiplayer Support**: Online multiplayer for compatible games
- **Game Analytics**: Track player statistics and preferences
- **Complete Unfinished Games**: Finish the Shooter Game

## Notes

- Local file paths in `games.html` may need updating for web deployment
- Some games use browser features (cookies, canvas) that work best with a local server
- High scores are stored locally in browser storage (not synced across devices)

## Contributing

Feel free to:
- Add new games to the collection
- Improve existing game mechanics
- Fix bugs and issues
- Enhance UI/UX design
- Optimize performance

## License

This project is open source and available for personal and educational use.
