# Tic-Tac-Toe

This is a two-player desktop game built with Python and Tkinter. It detects wins and draws automatically and resets itself after every round.

[Source code](Software%20Implementation/Tic%20Tac%20Toe.py) | [Project page](https://samaythakur.vercel.app/#tic-tac-toe)

| When | Tools |
|---|---|
| April 2024 | Python, Tkinter |

## Demonstration

![The Tic-Tac-Toe game](images/game.png)

*The game in progress.*

## Introduction

I developed this game to learn how a desktop application responds to user actions, such as mouse clicks.

## Program design

The game has nine squares, and each one is empty, X or O. The program only needs to store these nine values and whose turn it is, and the screen shows them. I used Tkinter because it comes with Python and makes simple windows and buttons. The game data was kept separate from the screen, so that the rules are easy to check.

When a player selects a square, the program first checks whether it is empty. It then records the move, displays it, and checks the eight winning lines: three rows, three columns and two diagonals. A win is checked before a draw, because the final move can complete a line and fill the board at the same time.

## Limitations and future work

The game needs two players and does not keep a score between rounds. Planned extensions are a computer opponent, a score record, and automated tests for wins and draws.

The [project page](https://samaythakur.vercel.app/#tic-tac-toe) gives the complete explanation, with pictures and references.

## Technical details

Select a line to open it.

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
<summary><b>Terms</b></summary>

| Term | Definition |
|---|---|
| **Tkinter** | Tkinter is the tool for windows and buttons that comes with Python. |
| **Event** | An event is an action to which the program responds, such as a click. |
| **State** | The state is the information held by the program, which is the board and the current player. |
| **Minimax** | Minimax is a method that looks ahead at every possible move. It is useful for a computer opponent. |

</details>

## How to run it

You need only Python 3.

```
python "Software Implementation/Tic Tac Toe.py"
```

## Repository contents

| File | What it is |
|---|---|
| [Tic Tac Toe.py](Software%20Implementation/Tic%20Tac%20Toe.py) | The full game in one file |

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
