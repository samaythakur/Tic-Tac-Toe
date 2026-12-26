# Tic-Tac-Toe

A two-player X and O game for the desktop, written in Python. I made it to learn how apps respond to clicks. It finds wins and draws and then starts again. There is no computer opponent.

[Source code](Software%20Implementation/Tic%20Tac%20Toe.py) | [Project page](https://samaythakur.vercel.app/#tic-tac-toe)

| Made for | Tools |
|---|---|
| Practice project | Python, Tkinter |

## See it work

![The Tic-Tac-Toe game](images/game.png)

*The game in progress.*

## The project, start to end

**1. Why I made it**

- To learn how a desktop app reacts when someone clicks.

**2. The basic idea**

- The game is only nine squares, and each one is empty, X or O.
- So the program needs to remember nine values and whose turn it is. The screen only shows them.

**3. What I chose, and why**

- Python with Tkinter, because it comes with Python and makes simple windows and buttons.
- I kept the game data separate from the buttons, so the rules are easy to check.

**4. How it works**

- A player clicks a square. If it is already filled, the click is ignored.
- The program saves the move, draws it and checks 8 lines: 3 rows, 3 columns and 2 diagonals.
- It checks for a win before a draw, because the last move can fill the board and win at the same time.

**5. What I would add**

- A computer opponent, a score, and automatic tests for wins and draws.

## In one picture

```mermaid
flowchart TD
    S0["<b>Click</b><br/>A player picks a square"]
    S1["<b>Validate</b><br/>Filled squares are ignored"]
    S2["<b>Update</b><br/>The move is saved and drawn"]
    S3["<b>Check</b><br/>Rows, columns, diagonals, then a draw"]
    S4["<b>Continue</b><br/>Switch player, or show the result and reset"]
    S0 --> S1 --> S2 --> S3 --> S4
```

## More details

Click a line to open it.



## Run it yourself

You need only Python 3.

```
python "Software Implementation/Tic Tac Toe.py"
```

## What is in this repository

| File | What it is |
|---|---|
| [Tic Tac Toe.py](Software%20Implementation/Tic%20Tac%20Toe.py) | The full game in one file |

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
