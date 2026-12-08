# 33 · Floyd-Warshall — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🟢 Low
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Look for **small n** (≤ 100–400) and **many pair queries**. Those two clues together usually mean Floyd-Warshall.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | F1 · Fill the matrix by hand | Easy | The k-i-j loop | [↓](#f1--fill-the-matrix-by-hand) | ⬜ | | |
| 2 | F2 · Why k must be outermost | Medium | Understanding the DP | [↓](#f2--why-k-must-be-outermost) | ⬜ | | |
| 3 | 1334 · Find the City With the Smallest Number of Neighbors at a Threshold Distance | Medium | All pairs + count | [LeetCode](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) | ⬜ | | ⭐ Classic |
| 4 | 2976 · Minimum Cost to Convert String I | Medium | 26 × 26 matrix | [LeetCode](https://leetcode.com/problems/minimum-cost-to-convert-string-i/) | ⬜ | | |
| 5 | 1462 · Course Schedule IV | Medium | Transitive closure | [LeetCode](https://leetcode.com/problems/course-schedule-iv/) | ⬜ | | Redo from topic 28 |
| 6 | 399 · Evaluate Division | Medium | Ratios via k | [LeetCode](https://leetcode.com/problems/evaluate-division/) | ⬜ | | Redo from topic 30 |
| 7 | 2959 · Number of Possible Sets of Closing Branches | Hard | Floyd-Warshall per subset | [LeetCode](https://leetcode.com/problems/number-of-possible-sets-of-closing-branches/) | ⬜ | | Stretch |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### F1 · Fill the matrix by hand

Undirected graph with nodes 0–3: `0–1 4, 0–2 1, 2–1 2, 1–3 5, 2–3 8`.

1. Write the initial 4 × 4 matrix.
2. Write the matrix after k = 0, 1, 2, 3 and circle what changed each time.
3. What's the shortest path from 0 to 3, and its cost?

<details><summary>Answer</summary>

```
Initial          k=0              k=1              k=2              k=3
  0 1 2 3          0 1 2 3          0 1 2 3          0 1 2 3        (no change)
0[0 4 1 ∞]      0[0 4 1 ∞]       0[0 4 1 9]       0[0 3 1 8]
1[4 0 2 5]      1[4 0 2 5]       1[4 0 2 5]       1[3 0 2 5]
2[1 2 0 8]      2[1 2 0 8]       2[1 2 0 7]       2[1 2 0 7]
3[∞ 5 8 0]      3[∞ 5 8 0]       3[9 5 7 0]       3[8 5 7 0]
```
- k = 0: nothing improves (via 0: 1 → 2 = 4 + 1 = 5 > 2, and 0 has no edge to 3).
- k = 1: 0 → 3 = 4 + 5 = **9**, 2 → 3 = 2 + 5 = **7** (and the symmetric cells).
- k = 2: 0 → 1 = 1 + 2 = **3**, 0 → 3 = 1 + 7 = **8**.
- k = 3: nothing improves.

3. **0 → 2 → 1 → 3**, cost 1 + 2 + 5 = **8**.
</details>

### F2 · Why k must be outermost

Directed graph: `0→3 1, 3→2 1, 2→1 1` (a chain 0 → 3 → 2 → 1, total 3).

Someone writes the loops as `for i: for j: for k:`.

1. When they compute `dist[0][1]`, which of `dist[0][k] + dist[k][1]` values are available?
2. What wrong answer do they get for `dist[0][1]`?
3. What does the correct k-outer order give?

<details><summary>Answer</summary>

1. With i = 0 and j = 1, they try k = 0..3 right away: `dist[0][0]+dist[0][1]` = ∞, `dist[0][1]+dist[1][1]` = ∞, `dist[0][2]+dist[2][1]`: dist[0][2] is **still ∞** (it hasn't been computed yet, because j = 2 comes after j = 1), and `dist[0][3]+dist[3][1]`: dist[3][1] is **still ∞** too (row 3 comes later).
2. **∞**: they report that 1 is unreachable from 0.
3. **3**. With k outer: k = 2 sets `dist[3][1] = 2`, then k = 3 sets `dist[0][1] = dist[0][3] + dist[3][1] = 1 + 2 = 3`. Each round of k builds on fully finished earlier rounds.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · Find the City</summary>

Run Floyd-Warshall (undirected, so add both directions). For each city, count the others with `dist ≤ threshold`. Choose the smallest count, and on ties the **largest** index (`<=` while scanning upwards).
</details>

<details><summary>4 · Minimum Cost to Convert String I</summary>

The nodes are the 26 letters. Keep the cheapest of duplicate edges. Run Floyd-Warshall once, then sum `dist[s][t]` for every position, returning -1 if any is ∞. `s == t` costs 0.
</details>

<details><summary>5 · Course Schedule IV</summary>

`reach[a][b] = True` for each prerequisite, then closure: `reach[i][j] |= reach[i][k] and reach[k][j]` with k outermost. Each query is then O(1).
</details>

<details><summary>6 · Evaluate Division</summary>

Map variables to indices. `r[a][b] = val`, `r[b][a] = 1 / val`, `r[x][x] = 1`. With k outermost: if `r[i][k]` and `r[k][j]` are known, `r[i][j] = r[i][k] × r[k][j]`. Unknown pairs → -1.
</details>

<details><summary>7 · Closing Branches</summary>

n ≤ 10, so try every subset of branches to keep (2¹⁰ = 1 024). For each, run Floyd-Warshall on the kept nodes only, and check that every pair is within `maxDistance`. Keep the cheapest of parallel roads.
</details>
