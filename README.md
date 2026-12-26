# Tic-Tac-Toe

**A two-player game with a clickable board that spots wins and draws, then resets for the next round.**

[Source code](Software%20Implementation/Tic%20Tac%20Toe.py) | [Project page](https://samaythakur.vercel.app/#tic-tac-toe)

| Made for |
|---|
| Practice project |

## Contents

1. [At a glance](#at-a-glance)
2. [See it work](#see-it-work)
3. [Understand the project](#understand-the-project)
4. [How it works](#how-it-works)
5. [Limits and next steps](#limits-and-next-steps)
6. [Terms and takeaways](#terms-and-takeaways)
7. [Run it yourself](#run-it-yourself)
8. [What is in this repository](#what-is-in-this-repository)

**Short on time?** Read [At a glance](#at-a-glance). New words are explained in [Terms and takeaways](#terms-and-takeaways).

## At a glance

- **Goal:** Learn how desktop interfaces respond to clicks.
- **What I did:** Built a two-player game with win and draw detection in Python.
- **Result:** A working game in one short file.
- **Limit:** It has no computer opponent.
- **Tools:** Python, Tkinter

## See it work

![The Tic-Tac-Toe game](images/game.png)

*The game in progress.*

## Understand the project

### In simple words

This is the simple X and O game, made as a small desktop app. Two players take turns clicking squares.

After each move, the program checks if someone has won or if the board is full. Then it shows the result and starts again. I made it to learn how apps respond to clicks.

### Goal

To learn how desktop interfaces respond to clicks, and how to keep a game’s state separate from what is on screen.

## How it works

### One turn, step by step

```mermaid
flowchart TD
    S0["<b>Click</b><br/>A player picks a square"]
    S1["<b>Validate</b><br/>Filled squares are ignored"]
    S2["<b>Update</b><br/>The move is saved and drawn"]
    S3["<b>Check</b><br/>Rows, columns, diagonals, then a draw"]
    S4["<b>Continue</b><br/>Switch player, or show the result and reset"]
    S0 --> S1 --> S2 --> S3 --> S4
```

## Limits and next steps

It has no computer opponent.

### What I would add

- Add a computer opponent and score tracking.
- Add automatic tests for the win and draw checks.

## Terms and takeaways

### Words to know

| Term | Plain meaning |
|---|---|
| **Tkinter** | The tool for windows and buttons that comes with Python |
| **Event** | Something the program reacts to, such as a click |
| **State** | What the program remembers, such as the board and whose turn it is |
| **Minimax** | A method that looks ahead at every possible move |

### What I learned

- Keep the game’s data separate from what is on screen. It makes the rules easier to check.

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
