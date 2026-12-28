# Tic-Tac-Toe

A two-player X and O game for the desktop, written in Python. I made it to learn how apps respond to clicks. It finds wins and draws and then starts again. There is no computer opponent.

[Source code](Software%20Implementation/Tic%20Tac%20Toe.py) | [Project page](https://samaythakur.vercel.app/#tic-tac-toe)

| Made for | When | Tools |
|---|---|---|
| Practice project | April 2024 | Python, Tkinter |

## See it work

![The Tic-Tac-Toe game](images/game.png)

*The game in progress.*

## Project walkthrough

### 1. Why I made it

I made this game to learn how a desktop application responds to clicks.

### 2. The basic idea

The game has only nine squares, and each one is empty, X or O. The program therefore needs to remember nine values and whose turn it is. The screen only displays them.

### 3. What I chose, and why

I used Python with Tkinter, because it comes with Python and can create simple windows and buttons. I kept the game data separate from the buttons, so that the rules are easy to check.

### 4. How it works

When a player clicks an empty square, the program saves the move, draws it, and checks the eight winning lines. It checks for a win before a draw, because the last move can fill the board and win at the same time.

### 5. What I would add

I would add a computer opponent, a score, and automatic tests for wins and draws.

## The steps at a glance

| Step | What happens |
|---|---|
| **1. Click** | A player picks a square |
| **2. Validate** | Filled squares are ignored |
| **3. Update** | The move is saved and drawn |
| **4. Check** | Rows, columns, diagonals, then a draw |
| **5. Continue** | Switch player, or show the result and reset |

## More details

Click a line to open it.

<details>
<summary><b>Step by step</b></summary>

| Step | What happens |
|---|---|
| **1. Start** | The program makes an empty 3 by 3 board and nine buttons. X plays first |
| **2. Click** | It checks if the square is empty. If it is filled, nothing happens |
| **3. Save and draw** | It saves X or O in the board data and shows it on the button |
| **4. Check for a win** | It looks at 3 rows, 3 columns and 2 diagonals |
| **5. Check for a draw** | If nobody has won and no square is empty, it is a draw |
| **6. Next** | It passes the turn to the other player, or shows the result and clears the board |

</details>

<details>
<summary><b>Limits</b></summary>

- There is no computer opponent, so it needs two people.
- It does not keep a score between games.
- X always plays first.
- The rules have no automatic tests yet.

</details>

<details>
<summary><b>Terms used</b></summary>

| Term | Plain meaning |
|---|---|
| **Tkinter** | The tool for windows and buttons that comes with Python |
| **Event** | Something the program reacts to, such as a click |
| **State** | What the program remembers: the board and whose turn it is |
| **Minimax** | A method that looks ahead at every possible move, useful for a computer opponent |

</details>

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
