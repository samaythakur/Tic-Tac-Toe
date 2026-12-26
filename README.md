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

- To learn how a desktop app reacts to clicks.

**2. How it works**

- Two players take turns.
- The program checks that the square is empty, saves the move and draws it.

**3. How it finds a winner**

- After every move it checks 8 lines: 3 rows, 3 columns and 2 diagonals.
- It checks for a win before a draw.

**4. My main choice**

- Keep the board’s data separate from the buttons, so the rules are easy to check.

**5. What I would add**

- A computer opponent.
- A score.
- Automatic tests for wins and draws.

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

## Questions and answers

Click a line to open it.

<details>
<summary><b>What questions</b></summary>

**What did you use?**<br>
Python and Tkinter, the tool for windows and buttons that comes with Python.

</details>

<details>
<summary><b>Why questions</b></summary>

**Why keep the board separate from the buttons?**<br>
The rules only need the data, so win and draw checks stay simple.

**Why check for a win before a draw?**<br>
The last move can fill the board and win at the same time.

</details>

<details>
<summary><b>How questions</b></summary>

**How does it find a winner?**<br>
It checks 8 lines after every move: 3 rows, 3 columns and 2 diagonals.

</details>

<details>
<summary><b>What if questions</b></summary>

**What if a player clicks a filled square?**<br>
The click is ignored, and it is still the same player’s turn.

**What if you wanted a computer player?**<br>
Start with random moves, then use minimax, which looks ahead at every possible move.

</details>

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
