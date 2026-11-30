
![Connect4 Screenshot](https://media.licdn.com/dms/image/v2/D4D12AQG6AJxOQyUtzA/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1669930067210?e=2147483647&v=beta&t=tD1jGhLGeDSvSYYC5yiljfmnk6VB5tzTcA3b_p_GGxE)

# Connect Four AI

A Python implementation of the Connect Four game with a Pygame interface and adversarial search agents (**Minimax**, **Alpha-Beta Pruning**, and **Expectimax**).

## Features
- **Game Modes:** Player vs. Player, Player vs. AI, and AI vs. AI.
- **Board Sizes:** Switchable between `6x6` and `9x9` grids directly from the menu.
- **Search Algorithms:** Minimax, Alpha-Beta Pruning, and Expectimax implemented in `engine.py`.
- **Heuristic Evaluation:** Position scoring based on 4-cell windows (horizontal, vertical, and diagonal) with extra weight on center columns.

## Project Structure
```text
Connect4-game-implementation/
├── main.py           # Main entry point and game loops
├── engine.py         # Minimax, Alpha-Beta Pruning, and Expectimax
├── game.py           # Board state and game rules
├── gui.py            # Pygame UI, menus, and rendering
├── utils.py          # Board evaluation heuristics
├── MachineGunk.ttf   # Custom font used in the UI
└── requirements.txt  # Python dependencies
```

## Setup and Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/NAghahasani/Connect4-game-implementation.git](https://github.com/NAghahasani/Connect4-game-implementation.git)
   cd Connect4-game-implementation
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the game:
   ```bash
   python main.py
   ```
