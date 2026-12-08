# 27 · Depth-First Search (DFS) — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | D1 · Pre-order and post-order by hand | Easy | Recursive DFS | [↓](#d1--pre-order-and-post-order-by-hand) | ⬜ | | |
| 2 | 733 · Flood Fill | Easy | Flood fill | [LeetCode](https://leetcode.com/problems/flood-fill/) | ⬜ | | |
| 3 | 200 · Number of Islands | Medium | Count components | [LeetCode](https://leetcode.com/problems/number-of-islands/) | ⬜ | | ⭐ Classic |
| 4 | 695 · Max Area of Island | Medium | DFS returns size | [LeetCode](https://leetcode.com/problems/max-area-of-island/) | ⬜ | | |
| 5 | 841 · Keys and Rooms | Medium | Reachability | [LeetCode](https://leetcode.com/problems/keys-and-rooms/) | ⬜ | | |
| 6 | 797 · All Paths From Source to Target | Medium | Backtracking on a DAG | [LeetCode](https://leetcode.com/problems/all-paths-from-source-to-target/) | ⬜ | | |
| 7 | 133 · Clone Graph | Medium | DFS + old → new map | [LeetCode](https://leetcode.com/problems/clone-graph/) | ⬜ | | |
| 8 | 1020 · Number of Enclaves | Medium | Border-connected | [LeetCode](https://leetcode.com/problems/number-of-enclaves/) | ⬜ | | |
| 9 | 1254 · Number of Closed Islands | Medium | Border-connected | [LeetCode](https://leetcode.com/problems/number-of-closed-islands/) | ⬜ | | |
| 10 | 130 · Surrounded Regions | Medium | Border-connected | [LeetCode](https://leetcode.com/problems/surrounded-regions/) | ⬜ | | |
| 11 | 417 · Pacific Atlantic Water Flow | Medium | Reverse DFS from both oceans | [LeetCode](https://leetcode.com/problems/pacific-atlantic-water-flow/) | ⬜ | | |
| 12 | 1905 · Count Sub Islands | Medium | DFS over two grids | [LeetCode](https://leetcode.com/problems/count-sub-islands/) | ⬜ | | |
| 13 | 2101 · Detonate the Maximum Bombs | Medium | Build a directed graph + DFS from each | [LeetCode](https://leetcode.com/problems/detonate-the-maximum-bombs/) | ⬜ | | |
| 14 | 79 · Word Search | Medium | Grid backtracking | [LeetCode](https://leetcode.com/problems/word-search/) | ⬜ | | |
| 15 | 329 · Longest Increasing Path in a Matrix | Hard | DFS + memo | [LeetCode](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### D1 · Pre-order and post-order by hand

Directed graph: `1 → 2, 1 → 3, 2 → 4, 3 → 4, 4 → 5, 3 → 6`. Neighbours are visited in increasing order. Run recursive DFS from 1.

1. Write the pre-order (when each node is first entered).
2. Write the post-order (when each node finishes).
3. Reverse the post-order. Check that every edge `u → v` has u before v. What is this ordering called?
4. Would BFS from 1 give the same visiting order?

<details><summary>Answer</summary>

Call sequence: `dfs(1) → dfs(2) → dfs(4) → dfs(5)`. 5 finishes, then 4, then 2. Back in 1: `dfs(3)`. Its neighbour 4 is already visited, so → `dfs(6)`. 6 finishes, then 3, then 1.

1. Pre-order: **1, 2, 4, 5, 3, 6**
2. Post-order: **5, 4, 2, 6, 3, 1**
3. Reversed: **1, 3, 6, 2, 4, 5**. Check: 1→2 ✓, 1→3 ✓, 2→4 ✓, 3→4 ✓ (3 is before 4), 4→5 ✓, 3→6 ✓. This is a **topological order** (topic 28).
4. No. BFS gives **1, 2, 3, 4, 6, 5** (level by level: {1}, {2, 3}, {4, 6}, {5}).
</details>

---

## Hints (open only when stuck)

<details><summary>2 · Flood Fill</summary>

If the new colour equals the starting colour, return immediately. Otherwise you'd loop forever, because recoloured cells still "match".
</details>

<details><summary>3 · Number of Islands</summary>

Loop over every cell. When you find an unvisited `"1"`, count one island and DFS to sink the whole thing (set it to `"0"` or add it to `seen`).
</details>

<details><summary>5 · Keys and Rooms</summary>

Rooms are nodes and keys are edges. DFS from room 0, then check `len(visited) == len(rooms)`.
</details>

<details><summary>6 · All Paths From Source to Target</summary>

It's a DAG, so no visited set is needed (no cycles). Keep a `path` list: append before recursing, pop after. Append `path[:]` to the results at the target.
</details>

<details><summary>7 · Clone Graph</summary>

Keep a dict `old → new`. Create the copy and put it in the dict **before** recursing into neighbours, otherwise cycles cause infinite recursion.
</details>

<details><summary>8 · Number of Enclaves</summary>

DFS from every land cell on the border and sink it. All land that's left can't reach the border, so count it.
</details>

<details><summary>9 · Number of Closed Islands</summary>

Here 0 is land. Sink every island touching the border first. Then count the remaining islands as in #3.
</details>

<details><summary>10 · Surrounded Regions</summary>

Reverse the thinking: find the `O`s that are **safe** (connected to the border) with DFS from the border. Every other `O` becomes `X`, and safe cells go back to `O`.
</details>

<details><summary>11 · Pacific Atlantic Water Flow</summary>

Don't simulate water flowing down from each cell. Instead, DFS **uphill** from the Pacific border cells (next cell height ≥ current), and separately from the Atlantic border cells. The answer is the cells in both sets.
</details>

<details><summary>12 · Count Sub Islands</summary>

DFS each island in `grid2`. While exploring, track whether every cell is also land in `grid1`. Don't stop early: finish sinking the whole island even after finding a mismatch.
</details>

<details><summary>13 · Detonate the Maximum Bombs</summary>

Bomb i → bomb j if `dist(i, j)² ≤ rᵢ²`. The edge is **directed**, because radii differ. DFS from every bomb and count what it reaches. n ≤ 100, so O(n³) is fine.
</details>

<details><summary>14 · Word Search</summary>

Backtracking: mark the cell (for example `board[r][c] = "#"`), recurse on 4 neighbours for the next letter, then restore the cell. Prune as soon as a letter doesn't match.
</details>

<details><summary>15 · Longest Increasing Path</summary>

`best(r, c) = 1 + max(best(neighbour))` over strictly larger neighbours. Strictly increasing values mean no cycles, so memoisation (`@cache`) is safe. That's O(R · C).
</details>
