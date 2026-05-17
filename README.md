<div align="center">
<img src="assets/banner.svg" width="100%" alt="AI LAB 06"/>
</div>

---

<div align="center"><sub>— TABLE OF CONTENTS —</sub></div>

&nbsp;[Overview](#overview) &nbsp;·&nbsp; [What Was Built](#what-was-built) &nbsp;·&nbsp; [Setup](#setup) &nbsp;·&nbsp; [How to Run](#how-to-run)

---

## Overview

**Lab 06** implements local search algorithms — approaches that don't track the path to a solution but instead iteratively improve a current state. Two problems are solved: the Travelling Salesperson Problem using Hill Climbing, and Tic-Tac-Toe with a local search move selector.

---

## What Was Built

**Task 1 — TSP via Hill Climbing**
Solves the Travelling Salesperson Problem on a set of cities. Generates a random initial tour, then iteratively swaps pairs of cities to find a neighbouring tour with lower total cost. If a better neighbour exists, it replaces the current tour. Continues until no improving neighbour is found (local optimum). Prints the initial tour, each improvement step, and the final minimum cost tour.

**Task 2 — Tic-Tac-Toe**
Full 3×3 Tic-Tac-Toe game. `is_winner` checks all rows, columns, and diagonals. `is_board_full` detects draws. Move selection uses a local search heuristic — evaluates available positions and picks the one that maximises immediate gain (wins if possible, blocks opponent if needed, otherwise picks best available). Prints the board state after each move.

---

## Setup

```bash
pip install jupyter
```

---

## How to Run

```bash
jupyter notebook i230062_A_LAB06.ipynb
```

No external data required.

---

<div align="center">

| | Name | Roll No. |
|--|------|----------|
| `>` | **Ruhan Kamran** | 23i-0062 |

**CS3105 — Artificial Intelligence · Spring 2026 · FAST NUCES Islamabad**

</div>

---

<div align="center"><sub>github.com/ruhank-dev</sub></div>
