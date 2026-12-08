# 25 · Graph Representation (Adjacency List / Matrix) — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

These problems are about **building and reading** a graph correctly: adjacency lists, degrees and grids. Traversal-heavy problems start in topic 26 (BFS) and 27 (DFS).

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | G1 · Convert between representations | Easy | Edge list ↔ adjacency list ↔ matrix | [↓](#g1--convert-between-representations) | ⬜ | | |
| 2 | 1791 · Find Center of Star Graph | Easy | Degree counting | [LeetCode](https://leetcode.com/problems/find-center-of-star-graph/) | ⬜ | | |
| 3 | 997 · Find the Town Judge | Easy | In/out-degree | [LeetCode](https://leetcode.com/problems/find-the-town-judge/) | ⬜ | | |
| 4 | 1436 · Destination City | Easy | Out-degree 0 | [LeetCode](https://leetcode.com/problems/destination-city/) | ⬜ | | |
| 5 | 463 · Island Perimeter | Easy | Grid as a graph | [LeetCode](https://leetcode.com/problems/island-perimeter/) | ⬜ | | |
| 6 | 1971 · Find if Path Exists in Graph | Easy | Build an adjacency list + any traversal | [LeetCode](https://leetcode.com/problems/find-if-path-exists-in-graph/) | ⬜ | | Revisit with BFS, DFS and union-find |
| 7 | 1557 · Minimum Number of Vertices to Reach All Nodes | Medium | In-degree 0 = source | [LeetCode](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/) | ⬜ | | |
| 8 | 1615 · Maximal Network Rank | Medium | Degree + adjacency set | [LeetCode](https://leetcode.com/problems/maximal-network-rank/) | ⬜ | | |
| 9 | 2285 · Maximum Total Importance of Roads | Medium | Greedy on degree | [LeetCode](https://leetcode.com/problems/maximum-total-importance-of-roads/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### G1 · Convert between representations

For this **directed, weighted** graph, given as an edge list:
`[(0, 1, 4), (0, 2, 1), (2, 1, 2), (1, 3, 1), (2, 3, 5)]`

1. Write the adjacency list (`{node: [(neighbour, weight), ...]}`).
2. Write the 4 × 4 adjacency matrix (use `∞` for no edge).
3. Give the in-degree and out-degree of every node.
4. Which representation answers "is there an edge 2 → 3?" fastest, and which lists all of node 0's neighbours fastest?

<details><summary>Answer</summary>

1. `{0: [(1, 4), (2, 1)], 1: [(3, 1)], 2: [(1, 2), (3, 5)], 3: []}`
2. ```
        0   1   2   3
   0 [  ∞,  4,  1,  ∞ ]
   1 [  ∞,  ∞,  ∞,  1 ]
   2 [  ∞,  2,  ∞,  5 ]
   3 [  ∞,  ∞,  ∞,  ∞ ]
   ```
3. Out-degrees: 0 → 2, 1 → 1, 2 → 2, 3 → 0. In-degrees: 0 → 0, 1 → 2, 2 → 1, 3 → 2.
4. Edge check: the **matrix** (O(1)). Listing neighbours: the **adjacency list** (O(degree)). The matrix needs an O(V) row scan.
</details>

---

## Hints (open only when stuck)

<details><summary>2 · Find Center of Star Graph</summary>

The centre appears in **every** edge, so it's whichever node the first two edges share. That's O(1).
</details>

<details><summary>3 · Find the Town Judge</summary>

Use `score[a] -= 1` for trusting someone and `score[b] += 1` for being trusted. The judge has a score of exactly `n - 1`.
</details>

<details><summary>5 · Island Perimeter</summary>

Each land cell contributes 4, minus 1 for every land neighbour. Equivalently: `4 × land - 2 × shared edges`.
</details>

<details><summary>7 · Minimum Vertices to Reach All Nodes</summary>

A node with in-degree 0 can't be reached from anywhere else, so it must be in the answer. Every other node is reachable from some source in a DAG. The answer is all nodes with in-degree 0.
</details>

<details><summary>8 · Maximal Network Rank</summary>

The rank of a pair is `deg[a] + deg[b]`, minus 1 if a and b are directly connected (that road is shared). Check every pair, with an adjacency set for O(1) edge checks.
</details>

<details><summary>9 · Maximum Total Importance of Roads</summary>

Each city's value is counted once per road it's on, so the total is `Σ value[c] × degree[c]`. Give the biggest values to the highest-degree cities: sort the degrees and assign 1..n.
</details>
