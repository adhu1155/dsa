# 31 · Dijkstra's Algorithm — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | K1 · Trace Dijkstra by hand | Easy | Heap + relaxation | [↓](#k1--trace-dijkstra-by-hand) | ⬜ | | |
| 2 | K2 · Break Dijkstra with a negative edge | Easy | Why weights must be ≥ 0 | [↓](#k2--break-dijkstra-with-a-negative-edge) | ⬜ | | |
| 3 | 743 · Network Delay Time | Medium | Classic single-source | [LeetCode](https://leetcode.com/problems/network-delay-time/) | ⬜ | | ⭐ Classic |
| 4 | 1514 · Path with Maximum Probability | Medium | Max-heap, multiply | [LeetCode](https://leetcode.com/problems/path-with-maximum-probability/) | ⬜ | | |
| 5 | 1631 · Path With Minimum Effort | Medium | Minimax on a grid | [LeetCode](https://leetcode.com/problems/path-with-minimum-effort/) | ⬜ | | ⭐ Classic |
| 6 | 1976 · Number of Ways to Arrive at Destination | Medium | Count shortest paths | [LeetCode](https://leetcode.com/problems/number-of-ways-to-arrive-at-destination/) | ⬜ | | |
| 7 | 1786 · Number of Restricted Paths From First to Last Node | Medium | Dijkstra + DP | [LeetCode](https://leetcode.com/problems/number-of-restricted-paths-from-first-to-last-node/) | ⬜ | | |
| 8 | 2642 · Design Graph With Shortest Path Calculator | Hard | Dijkstra per query | [LeetCode](https://leetcode.com/problems/design-graph-with-shortest-path-calculator/) | ⬜ | | |
| 9 | 778 · Swim in Rising Water | Hard | Minimax on a grid | [LeetCode](https://leetcode.com/problems/swim-in-rising-water/) | ⬜ | | |
| 10 | 1368 · Minimum Cost to Make at Least One Valid Path in a Grid | Hard | 0-1 weights | [LeetCode](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/) | ⬜ | | 0-1 BFS also works |
| 11 | 2812 · Find the Safest Path in a Grid | Medium | Multi-source BFS + maximin Dijkstra | [LeetCode](https://leetcode.com/problems/find-the-safest-path-in-a-grid/) | ⬜ | | |
| 12 | 882 · Reachable Nodes In Subdivided Graph | Hard | Dijkstra + partial edges | [LeetCode](https://leetcode.com/problems/reachable-nodes-in-subdivided-graph/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### K1 · Trace Dijkstra by hand

Directed graph, source S:
`S→A 2, S→B 6, A→B 3, A→C 7, B→C 1, B→D 5, C→D 2`

1. Fill in a table: popped node, the relaxations it makes, and the heap contents after.
2. Give the final distances and the shortest path to D.
3. How many stale entries were popped and skipped?

<details><summary>Answer</summary>

| Pop | Relaxations | Heap after |
|---|---|---|
| (0, S) | A: ∞→2, B: ∞→6 | (2,A) (6,B) |
| (2, A) | B: 6→**5**, C: ∞→9 | (5,B) (6,B) (9,C) |
| (5, B) | C: 9→**6**, D: ∞→10 | (6,B) (6,C) (9,C) (10,D) |
| (6, B) | **stale** (6 > dist[B] = 5), skip | (6,C) (9,C) (10,D) |
| (6, C) | D: 10→**8** | (8,D) (9,C) (10,D) |
| (8, D) | – | (9,C) (10,D) |
| (9, C) | stale, skip | (10,D) |
| (10, D) | stale, skip | empty |

2. S 0, A 2, B 5, C 6, D 8. Path to D: **S → A → B → C → D** (2 + 3 + 1 + 2 = 8).
3. **3** stale pops: (6, B), (9, C), (10, D).
</details>

### K2 · Break Dijkstra with a negative edge

Directed graph, source S: `S→A 1, S→B 5, B→A -10`.

1. Run Dijkstra (no re-processing of finished nodes). What distance does it report for A?
2. What's the true shortest distance to A?
3. Explain in one sentence why the greedy rule failed.

<details><summary>Answer</summary>

1. Pop S → A = 1, B = 5. Pop A (dist 1, **final**). Pop B → relax B→A: 5 − 10 = −5 < 1, but A is already finalised. The reported answer is **1**. (The lazy template in the notes would update A to −5 and process it again, which happens to give the right answer here. With negative edges, though, that re-processing can take exponential time in bad cases, and "popped = final" is no longer true, so early exit gives wrong answers.)
2. True distance: **−5** (S → B → A).
3. Dijkstra assumes that a longer prefix can never become shorter later. A negative edge breaks that, so "smallest popped = final" stops being true.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · Network Delay Time</summary>

Dijkstra from k. The answer is the largest distance. If fewer than n nodes are reachable, return -1. Nodes are 1-indexed.
</details>

<details><summary>4 · Path with Maximum Probability</summary>

Push `(-prob, node)` into a min-heap so the highest probability pops first. Relax with `p × w > best[v]`. Return as soon as `end` is popped.
</details>

<details><summary>5 · Path With Minimum Effort</summary>

The cost of a path is its **largest** step, so relax with `max(effort, |Δheight|)` instead of a sum. The greedy argument still holds because max never decreases along a path. (Binary search + BFS, or Kruskal with union-find, also work.)
</details>

<details><summary>6 · Number of Ways to Arrive</summary>

Keep `ways[v]`. On a strictly better distance, `ways[v] = ways[u]`. On an equal distance, `ways[v] += ways[u]`. Use modulo 10⁹ + 7. Distances can be large, so avoid floats for comparisons.
</details>

<details><summary>7 · Restricted Paths</summary>

Run Dijkstra from node **n**. A restricted path must strictly decrease `dist` at every step, which forms a DAG. Count paths from 1 to n with DP, processing nodes in increasing `dist` order.
</details>

<details><summary>8 · Design Graph With Shortest Path Calculator</summary>

Store an adjacency list. `addEdge` appends. `shortestPath` runs a fresh Dijkstra with an early exit when node2 is popped. Return -1 if it's unreachable.
</details>

<details><summary>9 · Swim in Rising Water</summary>

The time to reach a cell is the max height along the path, so it's minimax Dijkstra exactly like #5, with the cost `max(t, grid[nr][nc])`.
</details>

<details><summary>10 · Minimum Cost Valid Path</summary>

Following the arrow in a cell costs 0, any other direction costs 1. With 0/1 weights, use a deque: `appendleft` for 0, `append` for 1. Dijkstra also works.
</details>

<details><summary>11 · Find the Safest Path</summary>

Step 1: multi-source BFS from all thieves gives each cell its safeness. Step 2: maximise the minimum safeness along a path. Use a max-heap Dijkstra with `min(safe, cell)` (or binary search + BFS).
</details>

<details><summary>12 · Reachable Nodes In Subdivided Graph</summary>

Dijkstra on the original nodes, where an edge with `cnt` new nodes has weight `cnt + 1`. Count original nodes with `dist ≤ maxMoves`. For each edge (u, v, cnt), add `min(cnt, left_u + left_v)` where `left_x = max(0, maxMoves - dist[x])`.
</details>
