# 29 · Cycle Detection & Connected Components — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | C1 · Cycle or not? | Easy | Parent check vs 3 colours | [↓](#c1--cycle-or-not) | ⬜ | | |
| 2 | 547 · Number of Provinces | Medium | Count components (matrix input) | [LeetCode](https://leetcode.com/problems/number-of-provinces/) | ⬜ | | ⭐ Classic. Redo with Union-Find in topic 30 |
| 3 | 1319 · Number of Operations to Make Network Connected | Medium | Components − 1 | [LeetCode](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) | ⬜ | | |
| 4 | 2316 · Count Unreachable Pairs of Nodes | Medium | Component sizes → pairs | [LeetCode](https://leetcode.com/problems/count-unreachable-pairs-of-nodes-in-an-undirected-graph/) | ⬜ | | |
| 5 | 2685 · Count the Number of Complete Components | Medium | Nodes + edges per component | [LeetCode](https://leetcode.com/problems/count-the-number-of-complete-components/) | ⬜ | | |
| 6 | 1466 · Reorder Routes to Make All Paths Lead to City Zero | Medium | DFS with edge directions | [LeetCode](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/) | ⬜ | | |
| 7 | 1559 · Detect Cycles in 2D Grid | Medium | Undirected cycle, parent cell | [LeetCode](https://leetcode.com/problems/detect-cycles-in-2d-grid/) | ⬜ | | |
| 8 | 802 · Find Eventual Safe States | Medium | Directed cycle, 3 colours | [LeetCode](https://leetcode.com/problems/find-eventual-safe-states/) | ⬜ | | Also in topic 28. Solve it here with colours |
| 9 | 2360 · Longest Cycle in a Graph | Hard | Out-degree ≤ 1, timestamps | [LeetCode](https://leetcode.com/problems/longest-cycle-in-a-graph/) | ⬜ | | |
| 10 | 1192 · Critical Connections in a Network | Hard | Bridges (Tarjan) | [LeetCode](https://leetcode.com/problems/critical-connections-in-a-network/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### C1 · Cycle or not?

For each graph, say whether it has a cycle and which method you'd use to check it. For the directed ones, trace the colours.

1. Undirected: `0–1, 1–2, 2–3, 3–1`
2. Undirected: `0–1, 0–2, 2–3, 4–5` (n = 6)
3. Directed: `0 → 1, 0 → 2, 1 → 3, 2 → 3`
4. Directed: `0 → 1, 1 → 2, 2 → 3, 3 → 1`
5. Graph 2 has 6 nodes and 4 edges. Is it a tree? How many components does it have?

<details><summary>Answer</summary>

1. **Cycle** (1–2–3–1). DFS with a parent: 0 → 1 → 2 → 3. From 3, neighbour 1 is visited and isn't 3's parent (2), so it's a cycle.
2. **No cycle.** It's a forest of two trees.
3. **No cycle.** DFS from 0: 0 grey → 1 grey → 3 grey, then 3 black, 1 black. Then 2 grey → 3 is **black**, not grey, so it's a cross edge, not a cycle. 2 black, 0 black. (A 2-colour "visited" check would wrongly report a cycle here.)
4. **Cycle.** 0 grey → 1 grey → 2 grey → 3 grey → 1 is **grey** → back edge → cycle 1 → 2 → 3 → 1.
5. **Not a tree.** A tree on 6 nodes needs 5 edges and must be connected. It has **2 components**: {0, 1, 2, 3} and {4, 5}.
</details>

---

## Hints (open only when stuck)

<details><summary>2 · Number of Provinces</summary>

The input is an adjacency matrix. Loop over cities; every unvisited city starts a new DFS and adds 1 to the count. Neighbours of i are the j where `isConnected[i][j] == 1`.
</details>

<details><summary>3 · Make Network Connected</summary>

If `len(connections) < n - 1`, there aren't enough cables: return -1. Otherwise you can always reuse spare cables, so the answer is `components - 1`.
</details>

<details><summary>4 · Count Unreachable Pairs</summary>

Find the component sizes. A node in a component of size s can't reach `n - s` nodes. Sum `s × (n - s)` over components and halve it, or use the running "remaining" trick from the notes to avoid double counting.
</details>

<details><summary>5 · Count Complete Components</summary>

For each component, count its nodes k and the sum of degrees of its nodes (= 2 × edges). It's complete iff that degree sum equals `k × (k - 1)`.
</details>

<details><summary>6 · Reorder Routes</summary>

Store each road both ways, tagged: original direction costs 1, reverse costs 0. DFS from city 0 outward; every original-direction edge you follow points *away* from 0 and must be flipped. Sum the costs.
</details>

<details><summary>7 · Detect Cycles in 2D Grid</summary>

It's undirected-cycle detection on cells with the same letter. DFS while remembering the cell you came from. Reaching an already-visited same-letter cell that isn't your parent means a cycle. (Its length is automatically ≥ 4 on a grid.)
</details>

<details><summary>8 · Find Eventual Safe States</summary>

A node is safe iff DFS from it never finds a cycle. With 3 colours, nodes that end BLACK are safe. Nodes that are GREY when a cycle is found stay grey (unsafe). Memoise colours across starts.
</details>

<details><summary>9 · Longest Cycle in a Graph</summary>

Every node has at most one outgoing edge, so each walk is a straight chain. Give each step a timestamp. If the walk hits a node visited **in this same walk**, the cycle length is `clock - time[node]`. Nodes from earlier walks end the walk without a new cycle.
</details>

<details><summary>10 · Critical Connections</summary>

Tarjan's bridges: `tin[u]` = discovery time, `low[u]` = min of tin over back edges from u's subtree. Tree edge (u, v) is critical iff `low[v] > tin[u]`. Skip the edge back to the parent.
</details>
