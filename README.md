# 🎮 Tic-Tac-Toe (Python Console Game)

A simple command-line **Tic-Tac-Toe** game built in **Python**. This project allows two players to take turns placing their marks (`X` and `O`) on a 3×3 grid. The game automatically detects winners, invalid moves, and draw conditions.

---

## 📖 About the Project

This is a beginner-friendly Python project that demonstrates the use of:

- Lists
- Loops
- Functions
- Conditional statements
- Exception handling
- User input validation

The game is played entirely in the terminal, making it easy to run on any system with Python installed.

---

## ✨ Features

- 🎮 Two-player gameplay
- 🧠 Automatic winner detection
- 🤝 Draw detection
- ❌ Prevents overwriting occupied positions
- ✅ Validates user input
- 📋 Displays board positions before the game starts
- 💻 Runs directly in the command line

---

## 🛠️ Technologies Used

- Python 3.x

No external libraries are required.

---

## 📂 Project Structure

```
tic-tac-toe/
│
├── tic_tac_toe.py    # Main game source code
└── README.md         # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x installed on your computer.

### Clone the Repository

```bash
git clone https://github.com/your-username/tic-tac-toe.git
```

### Navigate to the Project

```bash
cd tic-tac-toe
```

### Run the Game

```bash
python tic_tac_toe.py
```

*(On some systems, use `python3 tic_tac_toe.py` instead.)*

---

## 🎮 How to Play

When the game starts, you'll see the board positions:

```
 1 | 2 | 3
---+---+---
 4 | 5 | 6
---+---+---
 7 | 8 | 9
```

- Player **X** starts first.
- Enter a number between **1 and 9** to place your mark.
- Players alternate turns until someone wins or the game ends in a draw.

Example:

```
Player X, enter position (1-9): 5
```

---

## 🧠 Game Rules

- The game is played on a **3×3** grid.
- Player **X** always plays first.
- Players take turns placing **X** and **O**.
- A player wins by placing three of their marks:
  - Horizontally
  - Vertically
  - Diagonally
- If all nine spaces are filled without a winner, the game ends in a **draw**.
- Players cannot choose an occupied position.
- Invalid inputs are handled gracefully.

---

## 📌 Example Gameplay

```
Welcome to Tic Tac Toe!

Board Positions:

 1 | 2 | 3
---+---+---
 4 | 5 | 6
---+---+---
 7 | 8 | 9

Player X, enter position (1-9): 5
Player O, enter position (1-9): 1
Player X, enter position (1-9): 9
...
```

---

## 🔧 Future Improvements

Some ideas to enhance this project:

- 🤖 Single-player mode with AI
- 🎯 Easy, Medium, and Hard difficulty levels
- 🔄 Play Again option
- 📊 Score tracking
- 🎨 Colored terminal output
- 🖥️ Graphical User Interface (Tkinter or Pygame)
- 🌐 Online multiplayer support

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push to GitHub.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 🐞 Known Limitations

- Two-player mode only.
- Console-based interface.
- No game history or score tracking.
- No restart option after the game ends.

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**pratham rana**

GitHub: https://github.com/your-username

---

## ⭐ Acknowledgements

This project was created as a beginner-friendly Python programming exercise to practice problem-solving, game logic, and user interaction.