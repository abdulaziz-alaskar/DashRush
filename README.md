# DashRush

DashRush is a simple Pygame-based arcade runner where the player dodges obstacles while trying to survive as long as possible. The game saves your high score and remembers difficulty settings between sessions.

## Features

- Lane-based player movement with jump mechanics
- Random obstacles and a chasing enemy
- Difficulty scaling based on player performance
- Persistent high score tracking in `highscore.txt`
- Persistent difficulty setting in `difficulty.txt`

## Requirements

- Python 3.x
- `pygame`

## Installation

1. Install Python 3 if it is not already installed.
2. Install Pygame:

```bash
python3 -m pip install pygame
```

## Running the Game

From the project directory, run:

```bash
python3 DashRush.py
```

The game opens in a window. Use the menu to start the game and try to beat your high score.

## Files

- `DashRush.py` - main game script
- `highscore.txt` - stores the best score across sessions
- `difficulty.txt` - stores the last difficulty setting

## Notes

- If `highscore.txt` or `difficulty.txt` does not exist, the game creates them automatically with default values.
- The difficulty adapts during gameplay based on recent performance.
