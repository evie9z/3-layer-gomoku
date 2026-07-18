# 3-Layer Gomoku — Rules

*(三层五子棋 / 3층 오목 — from the Korean reality show "The Devil's Plan")*

A two-player gomoku variant where stones can be **stacked up to three layers high**. Winning rewards memory and strategic planning, not just making a line.

---

## Components

- **Board:** a triangular grid arranged in a hexagonal shape. Stones sit on the grid points; each point connects to its neighbors along the grid lines (six directions in the triangular lattice). "Lines" for five-in-a-row run along the three axes of the triangle grid.
- **Stones:** 2 players, **25 stones each** (one color/side per player). Stones can be stacked on top of one another.

---

## Setup — "Basic Placement" (기본 배치 / 基础布局)

Players seed the board before free play begins:

1. The **first player places 1 stone.**
2. Then players alternate in chunks of **2 – 2 – 1**, so each player ends the setup with **3 stones on the board** (6 total):
   - P1: 1 → P2: 2 → P1: 2 → P2: 1

**Restrictions during Basic Placement only:**

- You **cannot** place a stone on the **exact center cell** of the board.
- You **cannot** place a stone **adjacent to your own** already-placed stones (your setup stones must stay spread out).

---

## Turns — pick ONE action per turn

After setup, the first player starts and turns alternate. On your turn you do **one** of the following:

### 1. Place a stone (돌 놓기)
Take a new stone from your reserve and place it on **any empty cell** on the board.

### 2. Move a stone (돌 이동)
Move **one of your stones already on the board** to an **adjacent cell**.

- You may **stack** it on top of another stone (yours *or* the opponent's) sitting in that adjacent cell.
- **Stacks can be at most 3 layers high.**
- **Height rule:** you may only move a stone onto a cell whose stack is **not higher** than the cell the stone is leaving. (Destination height ≤ source height.) You can't climb from a lower cell straight onto a taller stack.

---

## Winning — three ways (승리 조건)

The board is judged **from a top-down view**, so only the **top stone of each stack** counts as occupying that cell.

### 1. Five in a row (오목 완성)
Connect **exactly five** of your stones (top view) in a straight line along the grid.
- **Overline rule:** a line of **six or more** does **not** count. It must be exactly five.

### 2. Five stones on the 3rd layer (돌 5개 3층 완성)
Have **five of your stones sitting on the top (3rd) layer** of 3-high stacks — **anywhere** on the board, not necessarily connected.

### 3. Three adjacent stones on the 3rd layer (인접한 돌 3개 3층 완성)
Have **three of your 3rd-layer stones mutually adjacent** (a connected cluster of three on the top layer).

---

## Tie-break

If **both players** satisfy a win condition **at the same time** (as a result of one move), the player **who just made that move** wins.
