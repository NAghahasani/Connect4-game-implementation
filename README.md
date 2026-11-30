
![Connect4 Screenshot](https://media.licdn.com/dms/image/v2/D4D12AQG6AJxOQyUtzA/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1669930067210?e=2147483647&v=beta&t=tD1jGhLGeDSvSYYC5yiljfmnk6VB5tzTcA3b_p_GGxE)

# 🎮 Connect Four AI

A Python implementation of the **Connect Four** game featuring a Pygame graphical interface and adversarial search agents (**Minimax**, **Alpha-Beta Pruning**, and **Expectimax**).

## ✨ Features
- **Search Algorithms:** Implements Minimax, Alpha-Beta Pruning, and Expectimax for intelligent decision-making.
- **Multiple Game Modes:** Supports Player vs. Player, Player vs. AI, and AI vs. AI matches.
- **Dynamic Board Sizes:** Switch between `6x6` and `9x9` grids directly from the start menu.
- **Heuristic Evaluation:** Evaluates 4-cell windows across rows, columns, and diagonals while prioritizing center columns.

## 📂 Project Structure
```text
Connect4-game-implementation/
├── main.py           # Main entry point and game loops
├── engine.py         # Minimax, Alpha-Beta Pruning, and Expectimax algorithms
├── game.py           # Game rules, win/draw detection, and board state
├── gui.py            # Pygame UI, menus, and board rendering
├── utils.py          # Board heuristic evaluation functions
├── MachineGunk.ttf   # Custom font used in the interface
└── requirements.txt  # Project dependencies
```

## 🛠 Tech Stack
- **Python**
- **Pygame** (for GUI and event handling)
- **NumPy** (for board representation and operations)

## 📊 Observations
- **Alpha-Beta Pruning** reaches the same optimal decisions as **Minimax** while significantly reducing the number of explored game-tree nodes.
- **Expectimax** models the opponent probabilistically, making it well-suited against non-optimal or randomized moves.
- A search depth of `4` provides a solid balance between decision quality and response time on both `6x6` and `9x9` boards.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/NAghahasani/Connect4-game-implementation.git](https://github.com/NAghahasani/Connect4-game-implementation.git)
   cd Connect4-game-implementation
   ```
2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Start the game:
   ```bash
   python main.py
   ```
