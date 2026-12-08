# 26 · Breadth-First Search (BFS) — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | B1 · Trace BFS by hand | Easy | Queue + visited | [↓](#b1--trace-bfs-by-hand) | ⬜ | | |
| 2 | 1971 · Find if Path Exists in Graph | Easy | Plain BFS | [LeetCode](https://leetcode.com/problems/find-if-path-exists-in-graph/) | ⬜ | | Redo from topic 25 with BFS |
| 3 | 1091 · Shortest Path in Binary Matrix | Medium | Grid BFS, 8 directions | [LeetCode](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | ⬜ | | |
| 4 | 1926 · Nearest Exit from Entrance in Maze | Medium | Grid BFS, early stop | [LeetCode](https://leetcode.com/problems/nearest-exit-from-entrance-in-maze/) | ⬜ | | |
| 5 | 994 · Rotting Oranges | Medium | Multi-source + levels | [LeetCode](https://leetcode.com/problems/rotting-oranges/) | ⬜ | | ⭐ Classic |
| 6 | 542 · 01 Matrix | Medium | Multi-source from all 0s | [LeetCode](https://leetcode.com/problems/01-matrix/) | ⬜ | | |
| 7 | 1162 · As Far from Land as Possible | Medium | Multi-source from land | [LeetCode](https://leetcode.com/problems/as-far-from-land-as-possible/) | ⬜ | | |
| 8 | 752 · Open the Lock | Medium | State-space BFS | [LeetCode](https://leetcode.com/problems/open-the-lock/) | ⬜ | | |
| 9 | 433 · Minimum Genetic Mutation | Medium | State-space BFS | [LeetCode](https://leetcode.com/problems/minimum-genetic-mutation/) | ⬜ | | Warm-up for 127 |
| 10 | 909 · Snakes and Ladders | Medium | BFS on a board | [LeetCode](https://leetcode.com/problems/snakes-and-ladders/) | ⬜ | | |
| 11 | 863 · All Nodes Distance K in Binary Tree | Medium | Tree → graph, BFS | [LeetCode](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/) | ⬜ | | |
| 12 | 1129 · Shortest Path with Alternating Colors | Medium | BFS with extra state | [LeetCode](https://leetcode.com/problems/shortest-path-with-alternating-colors/) | ⬜ | | |
| 13 | 934 · Shortest Bridge | Medium | DFS one island + BFS outward | [LeetCode](https://leetcode.com/problems/shortest-bridge/) | ⬜ | | |
| 14 | 127 · Word Ladder | Hard | State BFS / bidirectional | [LeetCode](https://leetcode.com/problems/word-ladder/) | ⬜ | | ⭐ Classic |
| 15 | 1293 · Shortest Path in a Grid with Obstacles Elimination | Hard | BFS on (r, c, k) | [LeetCode](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) | ⬜ | | |
| 16 | 2290 · Minimum Obstacle Removal to Reach Corner | Hard | 0-1 BFS | [LeetCode](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### B1 · Trace BFS by hand

Undirected graph: `1–2, 1–3, 2–4, 3–4, 4–5, 5–6, 3–6`. Neighbours are stored in increasing order.

1. Write the BFS order starting at node 1, and the queue after every pop.
2. Give `dist[]` for every node.
3. Give the parent of each node, and the shortest path from 1 to 6.
4. Why does node 4 enter the queue only once, even though both 2 and 3 are its neighbours?

<details><summary>Answer</summary>

Adjacency: `1: 2, 3 · 2: 1, 4 · 3: 1, 4, 6 · 4: 2, 3, 5 · 5: 4, 6 · 6: 3, 5`

1. | Pop | Enqueue | Queue after |
   |---|---|---|
   | 1 | 2, 3 | [2, 3] |
   | 2 | 4 | [3, 4] |
   | 3 | 6 (4 already seen) | [4, 6] |
   | 4 | 5 | [6, 5] |
   | 6 | – (5 already seen) | [5] |
   | 5 | – | [] |

   Order: **1, 2, 3, 4, 6, 5**
2. `dist: 1→0, 2→1, 3→1, 4→2, 6→2, 5→3`
3. Parents: `2←1, 3←1, 4←2, 6←3, 5←4`. Path 1 → 6: **1, 3, 6** (2 edges).
4. Node 4 was marked visited the moment node 2 enqueued it. When node 3 looks at 4, it's already in `visited`, so it's skipped. That's the reason to mark on enqueue.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · Shortest Path in Binary Matrix</summary>

8 directions. If the start or end cell is 1, return -1 immediately. The answer counts **cells**, so the start has length 1. A 1 × 1 grid of `[[0]]` returns 1.
</details>

<details><summary>4 · Nearest Exit from Entrance in Maze</summary>

BFS from the entrance. The first border cell you **pop** (that isn't the entrance itself) is the nearest exit. Mark the entrance visited first.
</details>

<details><summary>5 · Rotting Oranges</summary>

Count the fresh oranges, and put every rotten one in the queue. Each round of `len(queue)` pops is one minute. Stop when there are no fresh oranges left. If some remain unreachable, return -1.
</details>

<details><summary>6 · 01 Matrix</summary>

Don't BFS from every 1 (that's slow). Reverse it: start from **all 0s at distance 0** and spread outward. Every 1 gets the distance to its nearest 0 the first time it's reached.
</details>

<details><summary>7 · As Far from Land as Possible</summary>

Multi-source BFS from all land cells. The answer is the level of the last water cell reached. If the grid is all land or all water, return -1.
</details>

<details><summary>8 · Open the Lock</summary>

A state is the 4-digit string. Each state has 8 neighbours (each wheel ±1, with wraparound via `% 10`). Treat dead ends as already visited. Check `"0000"` against the dead ends first.
</details>

<details><summary>9 · Minimum Genetic Mutation</summary>

Same as Open the Lock, but neighbours are strings in the bank that differ by exactly one character (try each position × A, C, G, T).
</details>

<details><summary>10 · Snakes and Ladders</summary>

The hard part is mapping a square number to (row, col): rows count from the bottom, and the direction alternates every row. From square s, try s+1 … s+6, follow a snake or ladder if there is one, and BFS on square numbers.
</details>

<details><summary>11 · All Nodes Distance K</summary>

Trees only have child links. Do one DFS to record each node's parent, then the tree is an undirected graph. BFS from the target for k levels.
</details>

<details><summary>12 · Shortest Path with Alternating Colors</summary>

A state is `(node, colour of the last edge used)`. From a red-edge arrival you may only take blue edges next, and vice versa. Start with both `(0, red)` and `(0, blue)` in the queue.
</details>

<details><summary>13 · Shortest Bridge</summary>

Find the first island with DFS and put all its cells in the queue. Then BFS across water. The first time you touch a cell of the other island, the current level is the number of flips.
</details>

<details><summary>14 · Word Ladder</summary>

A word's neighbours: change one letter (26 × length options), keep it if it's in the word set. Remove words from the set when you visit them. For speed, use bidirectional BFS and always expand the smaller frontier.
</details>

<details><summary>15 · Obstacles Elimination</summary>

The state is `(r, c, k_left)`. Visiting a cell with more eliminations left is a different (better) state. Shortcut: if `k ≥ rows + cols - 2`, the answer is just `rows + cols - 2`.
</details>

<details><summary>16 · Minimum Obstacle Removal</summary>

Moving into an empty cell costs 0, into an obstacle costs 1. That's a 0-1 weighted graph: use a deque, `appendleft` for cost 0 and `append` for cost 1.
</details>
