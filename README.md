# 🧩 Basic Sudoku Solver (Python)

Hi! 👋  
This is my beginner-level **Sudoku Solver** project written in Python.  
It solves a standard 9x9 Sudoku puzzle using a simple backtracking algorithm.

---

## 📌 About the Project

This project was created to practice:

- Python basics
- 2D lists
- Recursion
- Backtracking algorithm
- Problem-solving skills

The solver takes an unfinished Sudoku board (with 0 representing empty cells) and fills it with valid numbers according to Sudoku rules.

---

## ✅ How It Works

The program:

1. Searches for an empty cell (represented by `0`)
2. Tries numbers from 1 to 9
3. Checks if the number is valid:
   - Not already in the same row
   - Not already in the same column
   - Not already in the same 3x3 grid
4. Uses **backtracking** if a number doesn't work
5. Prints the solved board

---

## 🛠️ Requirements

- Python 3.x  
(No external libraries required)

---

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/sudoku-solver.git
```

2. Go into the project folder:

```bash
cd sudoku-solver
```

3. Run the Python file:

```bash
python sudoku_solver.py
```

---

## 🧠 Example Board Format

Example of how the Sudoku board is written in the code:

```python
board = [
    [5, 3, 0, 0, 7, 0, 0, 0, 0],
    [6, 0, 0, 1, 9, 5, 0, 0, 0],
    [0, 9, 8, 0, 0, 0, 0, 6, 0],
    [8, 0, 0, 0, 6, 0, 0, 0, 3],
    [4, 0, 0, 8, 0, 3, 0, 0, 1],
    [7, 0, 0, 0, 2, 0, 0, 0, 6],
    [0, 6, 0, 0, 0, 0, 2, 8, 0],
    [0, 0, 0, 4, 1, 9, 0, 0, 5],
    [0, 0, 0, 0, 8, 0, 0, 7, 9]
]
```

---

## 📚 What I Learned

- How recursion works
- How backtracking solves constraint problems
- How to structure Python functions
- Debugging logical errors

---

## 🚀 Future Improvements

- Add user input support
- Add GUI (maybe using Tkinter or Pygame)
- Improve solving speed
- Add support for different board sizes

---

## 📄 License

This project is open-source and free to use for learning purposes.

---
Suggestions and improvements are always welcome.
