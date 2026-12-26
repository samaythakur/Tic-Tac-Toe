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

**1. Why I made it**<br>
To learn how a desktop app reacts when someone clicks.

**2. How it works**<br>
Two players take turns. When a square is clicked, the program checks that it is empty, saves the move and draws it.

**3. How it finds a winner**<br>
After every move it checks the 8 winning lines: three rows, three columns and two diagonals. It checks for a win before a draw, because the last move can do both.

**4. The main choice**<br>
I kept the board’s data separate from the buttons on screen, so the rules are easy to check.

**5. What I would add**<br>
A computer opponent, a score, and automatic tests for wins and draws.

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

<details>
<summary><b>Questions you might have</b></summary>

**Why store the board separately from the buttons?**<br>
The rules only need the data. Keeping it separate makes win and draw checks simple.

**Why check for a win before a draw?**<br>
The last move can fill the board and win at the same time. Checking the win first gives the right result.

**How would you add a computer player?**<br>
Start with random legal moves, then use minimax, which looks ahead at every possible move.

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
