# Learning notes: dummy-robot

A small C lab from 2020: a robot on a random square grid, driven from the keyboard, with a pathfinding "maze escape" that was started but never finished.
It is a good place to practise C memory rules (who owns what, what lives on the stack), grid graphs, and the first steps of BFS/A*.
After reading this you should be able to explain every line of the teleop loop and finish the escape planner yourself.

![Real run of teleop_robot on a 12×12 map: red walls, blue free cells, yellow robot](learning/teleop.png)

*Real output of `./teleop_robot` (map size 12, keys `d` then `s`), rendered from the terminal capture.*

## Concept map

```mermaid
flowchart LR
  A["Grid as int**<br/>0 free · 1 wall · -1 robot · 2 exit"] --> B["Random map<br/>generateMap"]
  B --> C["Place robot<br/>placeRobot"]
  C --> D["Teleop loop<br/>keys z q s d"]
  A --> E["Neighbours<br/>getChildren"]
  E --> F["Search<br/>BFS or A*, not written yet"]
  F --> G["Escape path<br/>shortestPath stub"]
```

- **Grid as a graph.** Each cell is a node, the 4 neighbours are edges. Stored as an `int**` of rows: [`src/Map.c` L39-67](../src/Map.c#L39-L67).
- **Random map generation.** About 20% walls inside, the border is always a wall: [`src/Map.c` L45-64](../src/Map.c#L45-L64).
- **Teleoperation.** Read a key, move if the target is not a wall, redraw: [`src/Teleop.c` L84-114](../src/Teleop.c#L84-L114).
- **Heap vs stack, ownership.** `CreatePosition` / `DestroyPosition` and the array helpers: [`src/RobotPosition.c`](../src/RobotPosition.c), [`include/ArrayHelpers.h`](../include/ArrayHelpers.h).
- **Neighbour expansion for search.** `getChildren`, the first piece of A*: [`src/MazeEscape.c` L18-55](../src/MazeEscape.c#L18-L55).
- **Build system.** One shared library plus one executable: [`CMakeLists.txt`](../CMakeLists.txt). Note that `MazeEscape.c` is not in it, so it is never compiled.

## Flashcards

<details>
<summary><b>Q:</b> How is the map stored, and what does each value mean?</summary>

**A:** An `int**`: `size` row pointers, each pointing to `size` ints ([`src/Map.c` L41-43](../src/Map.c#L41-L43)).
`0` free, `1` wall, `-1` the robot, `2` the exit (see the `switch` in `printMap`).
Rows are separate allocations, so the grid is not one contiguous block.
</details>

<details>
<summary><b>Q:</b> Run it twice with the same size. Why is the map identical?</summary>

**A:** `rand()` is never seeded, so the sequence is the same on every run.
Add `srand(time(NULL))` once in `main` for a new map each time, or keep a fixed seed when you want reproducible tests.
</details>

<details>
<summary><b>Q:</b> Spot the bug: the exit cell (value 2) never appears on the map. Why?</summary>

**A:** In [`src/Map.c` L49-54](../src/Map.c#L49-L54) the "make it an exit" test `i2 == size-2 && j2 == size-2` sits inside the "is this a border cell?" branch.
Cell `(size-2, size-2)` is never on the border, so the branch is unreachable and the map has no exit.
</details>

<details>
<summary><b>Q:</b> <code>moveUp</code> reads <code>map[x-1][y]</code> before checking bounds. Why doesn't it crash?</summary>

**A:** The bounds test comes second in the `&&` ([`src/Teleop.c` L32](../src/Teleop.c#L32)), so it cannot protect the read.
It works only because every border cell is a wall, so the robot can never stand on row 0.
Put the bounds check first: `&&` short-circuits left to right.
</details>

<details>
<summary><b>Q:</b> What is wrong with returning <code>fixedChildren</code> from <code>getChildren</code>?</summary>

**A:** It is a local array (a VLA, [`src/MazeEscape.c` L48-53](../src/MazeEscape.c#L48-L53)). Its memory ends when the function returns, so the caller gets a dangling pointer.
Fix: let the caller pass an output buffer (`Position out[4]`) and return the count, or `malloc` and document who frees.
</details>

<details>
<summary><b>Q:</b> Spot the bugs in <code>getChildren</code>'s four neighbour blocks.</summary>

**A:** Every block writes `posX = x + 1; posY = y` ([L27, 32, 37, 42](../src/MazeEscape.c#L27)), so all children are the south cell.
It also builds `fixedChildren[i + 1]`, one more than it found. The count should be `i`.
A table of deltas `{{1,0},{0,1},{0,-1},{-1,0}}` in a loop removes this whole class of copy-paste bug.
</details>

<details>
<summary><b>Q:</b> Spot the bug in <code>findEscape</code>.</summary>

**A:** The inner loop tests `i < size` instead of `j < size` ([`src/MazeEscape.c` L6](../src/MazeEscape.c#L6)), so `j` runs past the row and reads out of bounds.
It also has no `return` when no exit is found, which is undefined behaviour in C for a non-void function.
</details>

<details>
<summary><b>Q:</b> <code>GenerateArrayOfPositions</code> allocates <code>N * sizeof(Position)</code> for an array of <code>Position*</code>. Is that wrong?</summary>

**A:** The element type is `Position*`, so it should be `N * sizeof(Position*)` ([`src/RobotPosition.c` L58](../src/RobotPosition.c#L58)).
On a 64-bit machine both are 8 bytes, so it happens to work. The idiom `malloc(N * sizeof *RobPosArray)` can't get this wrong.
`DestroyArrayOfPositions` also frees only the outer array, which leaks each `Position`.
</details>

<details>
<summary><b>Q:</b> Why does <code>include/ArrayHelpers.h</code> not compile as C, and why does nobody notice?</summary>

**A:** It uses `std::size_t`, which is C++ only, and it defines functions in a header, so two `.c` files including it would break the link.
Nothing includes it and `CMakeLists.txt` never builds `MazeEscape.c`, so the compiler never sees it.
CI that only builds what CMake lists can be green while half the code is dead.
</details>

<details>
<summary><b>Q:</b> CI went red in 2026 with no code change: <code>implicit declaration of function 'printMap'</code>. Why?</summary>

**A:** `Teleop.c` calls `printMap` but only includes `Teleop.h`, which does not declare it ([`src/Teleop.c` L85](../src/Teleop.c#L85)).
Old compilers guessed `int printMap()` and warned. GCC 14 and recent clang make it an error, because a wrong guess silently breaks the call.
Real fix: `#include "Map.h"` in `Teleop.c`. The CI workflow passes `-Wno-error=implicit-function-declaration` only to keep this docs PR code-free.
</details>

<details>
<summary><b>Q:</b> BFS or A* for the escape? The grid has unit step costs.</summary>

**A:** BFS already gives the shortest path when every step costs 1.
A* with the Manhattan distance (admissible on a 4-connected grid) returns the same length but usually expands fewer cells.
Use Euclidean or octile distance once diagonals are allowed.
</details>

<details>
<summary><b>Q:</b> Interview: "Shortest path in a binary matrix" (LeetCode 1091). How does this repo map onto it?</summary>

**A:** Same model: `0` free, `1` blocked, find the shortest path. 1091 allows 8 directions, this repo 4.
Standard answer: BFS from the start with a queue and a visited grid, `O(n²)` time and memory for an `n×n` grid.
Mark a cell visited when you push it, not when you pop it, or it gets queued many times.
</details>

<details>
<summary><b>Q:</b> Embedded interview: what does <code>getc(stdin)</code> return when the user types <code>d</code> then Enter, and how does the loop cope?</summary>

**A:** Two characters: `'d'` and then `'\n'`, because the terminal is line-buffered.
The loop skips newlines (`while(command == '\n')`, [`src/Teleop.c` L90](../src/Teleop.c#L90)). Any other key opens the "quit?" prompt.
For single-key control you would switch the terminal to raw mode (`termios`, turn off `ICANON`).
</details>

## Try it yourself

1. **Seed the map.** Add `srand` with an optional seed argument so a run can be repeated.
   <details><summary>Hint</summary>Read the seed from <code>argv[1]</code> if present, otherwise use <code>time(NULL)</code>.</details>
2. **Put the exit back.** Make one border cell a `2` and draw it.
   <details><summary>Hint</summary>Pick a random border cell after the loop and check that its inner neighbour is free.</details>
3. **Fix `getChildren`.** Loop over four deltas, write into a caller-owned buffer, return the count.
   <details><summary>Hint</summary><code>int getChildren(int **map, int n, Position p, Position out[4])</code>. Check bounds before reading the map.</details>
4. **Write BFS.** Fill `shortestPath` with a queue of `Position` and a `parent` grid, then walk the parents back from the exit.
   <details><summary>Hint</summary>A ring buffer of <code>size*size</code> entries is enough. Return the moves as a string such as <code>"ddsss"</code> so <code>robotEscape</code> can replay them.</details>
5. **Upgrade to A*.** Swap the queue for a binary heap keyed by `g + h`.
   <details><summary>Hint</summary>Manhattan distance for 4 neighbours. Keep a <code>g</code> grid and allow a cell to be improved if a cheaper path reaches it.</details>

## Go deeper

- Hart, Nilsson, Raphael, *A Formal Basis for the Heuristic Determination of Minimum Cost Paths*, IEEE Trans. SSC, 1968. The original A* paper.
- Russell & Norvig, *Artificial Intelligence: A Modern Approach*, chapter 3 (uninformed and informed search).
- Amit Patel, [Introduction to A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html) (Red Blob Games). The best visual walk-through of BFS, Dijkstra and A* on grids.
- Kernighan & Ritchie, *The C Programming Language*, 2nd ed., chapters 5 (pointers and arrays) and 7.8 (storage management).
- [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html), for adding `MazeEscape.c` and a test target.
