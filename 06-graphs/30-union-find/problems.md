# 30 · Union-Find (Disjoint Set) — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | U1 · Trace union by size + path compression | Easy | DSU internals | [↓](#u1--trace-union-by-size--path-compression) | ⬜ | | |
| 2 | 1971 · Find if Path Exists in Graph | Easy | connected(src, dst) | [LeetCode](https://leetcode.com/problems/find-if-path-exists-in-graph/) | ⬜ | | Third way to solve it |
| 3 | 547 · Number of Provinces | Medium | Count components | [LeetCode](https://leetcode.com/problems/number-of-provinces/) | ⬜ | | Redo from topic 29 with DSU |
| 4 | 684 · Redundant Connection | Medium | First failed union | [LeetCode](https://leetcode.com/problems/redundant-connection/) | ⬜ | | ⭐ Classic |
| 5 | 990 · Satisfiability of Equality Equations | Medium | Union `==`, check `!=` | [LeetCode](https://leetcode.com/problems/satisfiability-of-equality-equations/) | ⬜ | | |
| 6 | 1061 · Lexicographically Smallest Equivalent String | Medium | Keep the smallest letter as root | [LeetCode](https://leetcode.com/problems/lexicographically-smallest-equivalent-string/) | ⬜ | | |
| 7 | 721 · Accounts Merge | Medium | Union by shared email | [LeetCode](https://leetcode.com/problems/accounts-merge/) | ⬜ | | ⭐ Classic |
| 8 | 1202 · Smallest String With Swaps | Medium | Sort within groups | [LeetCode](https://leetcode.com/problems/smallest-string-with-swaps/) | ⬜ | | |
| 9 | 947 · Most Stones Removed with Same Row or Column | Medium | Union rows with columns | [LeetCode](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) | ⬜ | | |
| 10 | 2492 · Minimum Score of a Path Between Two Cities | Medium | Component-wide minimum | [LeetCode](https://leetcode.com/problems/minimum-score-of-a-path-between-two-cities/) | ⬜ | | |
| 11 | 399 · Evaluate Division | Medium | Weighted DSU | [LeetCode](https://leetcode.com/problems/evaluate-division/) | ⬜ | | Also solvable with DFS/BFS |
| 12 | 839 · Similar String Groups | Hard | Union similar pairs | [LeetCode](https://leetcode.com/problems/similar-string-groups/) | ⬜ | | |
| 13 | 1579 · Remove Max Number of Edges to Keep Graph Fully Traversable | Hard | Two DSUs, shared edges first | [LeetCode](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/) | ⬜ | | |
| 14 | 685 · Redundant Connection II | Hard | Directed: two parents + cycle | [LeetCode](https://leetcode.com/problems/redundant-connection-ii/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### U1 · Trace union by size + path compression

Use the `DSU` class from the notes on n = 6 (nodes 0–5). When sizes are equal, the **first** argument's root stays as the root.

Operations: `union(0,1)`, `union(2,3)`, `union(4,5)`, `union(1,3)`, `union(5,3)`, `find(5)`, `union(0,4)`

1. Write `parent` and `size` after each union.
2. What does `find(5)` return, and how does `parent` change?
3. What does `union(0, 4)` return? What's `count` at the end?

<details><summary>Answer</summary>

| Operation | Roots | parent | size (at roots) | count |
|---|---|---|---|---|
| start | – | [0, 1, 2, 3, 4, 5] | all 1 | 6 |
| union(0,1) | 0, 1 → 1 joins 0 | [0, 0, 2, 3, 4, 5] | 0:2 | 5 |
| union(2,3) | 2, 3 → 3 joins 2 | [0, 0, 2, 2, 4, 5] | 2:2 | 4 |
| union(4,5) | 4, 5 → 5 joins 4 | [0, 0, 2, 2, 4, 4] | 4:2 | 3 |
| union(1,3) | roots 0 and 2, equal sizes → 2 joins 0 | [0, 0, 0, 2, 4, 4] | 0:4 | 2 |
| union(5,3) | roots 4 (size 2) and 0 (size 4) → **4 joins 0** (smaller under bigger) | [0, 0, 0, 0, 0, 4] | 0:6 | 1 |

Note: during `union(5,3)`, `find(3)` compressed the path 3 → 2 → 0, so `parent[3]` became 0.

2. `find(5)`: 5 → 4 → 0. It returns **0**. Path compression sets `parent[5] = 0`, so `parent = [0, 0, 0, 0, 0, 0]`.
3. `union(0, 4)` returns **False**: they're already in the same group (this edge would close a cycle). `count` stays **1**.
</details>

---

## Hints (open only when stuck)

<details><summary>4 · Redundant Connection</summary>

Process edges in order. The first edge whose endpoints are already connected is the answer (it's also the last such edge, since the input is a tree plus exactly one edge).
</details>

<details><summary>5 · Satisfiability of Equality Equations</summary>

Two passes: union every `a==b`, then for every `a!=b` check `find(a) != find(b)`.
</details>

<details><summary>6 · Lexicographically Smallest Equivalent String</summary>

26 letters. In `union`, always make the **smaller letter** the root (instead of union by size). Then map each character of `baseStr` to `find(ch)`.
</details>

<details><summary>7 · Accounts Merge</summary>

Map each email to the first account index that had it. If an email is seen again, union the two account indices. Then group the emails by `find(owner)`, sort them, and prepend the name.
</details>

<details><summary>8 · Smallest String With Swaps</summary>

Swaps are transitive: any indices in the same group can be arranged in any order. Group indices by root, sort the characters of each group, and put them back into the sorted indices.
</details>

<details><summary>9 · Most Stones Removed</summary>

Each group of connected stones can be reduced to 1 stone, so the answer is `stones - groups`. Trick: union **row r** with **column c** (offset the columns, e.g. `c + 10001`) for each stone, then count distinct roots among the used rows/columns.
</details>

<details><summary>10 · Minimum Score of a Path</summary>

You can revisit roads, so the answer is the smallest road weight in the component containing city 1 (and n). Union everything, then take the min weight over roads whose endpoint is in 1's group.
</details>

<details><summary>11 · Evaluate Division</summary>

Weighted DSU: `ratio[x] = x / parent[x]`. Combine ratios along the path in `find`. For a query a/b in the same group, the answer is `ratio[a] / ratio[b]`. Unknown variables → -1.
</details>

<details><summary>12 · Similar String Groups</summary>

All strings are anagrams. Two are similar if they're equal or differ in exactly 2 positions. Union every similar pair (O(n² · L)) and return the number of groups.
</details>

<details><summary>13 · Remove Max Edges</summary>

Greedy: add type-3 (shared) edges first to **both** Alice's and Bob's DSU. Then type-1 to Alice's only, type-2 to Bob's only. Count the useful edges. If either DSU isn't fully connected, return -1. Otherwise, the answer is `total edges - useful`.
</details>

<details><summary>14 · Redundant Connection II</summary>

Case 1: some node has two parents. Candidates are its two incoming edges. Skip the second one and check whether the rest forms a tree. If yes, it's the answer; if not, the first one is. Case 2: no node has two parents. Then the answer is the edge that closes the cycle (as in 684).
</details>
