# 35 · Bipartite Check — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🟢 Low
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | P1 · Bipartite or not? | Easy | Odd-cycle spotting | [↓](#p1--bipartite-or-not) | ⬜ | | |
| 2 | P2 · Colour the two teams | Easy | BFS 2-colouring trace | [↓](#p2--colour-the-two-teams) | ⬜ | | |
| 3 | 785 · Is Graph Bipartite? | Medium | BFS/DFS colouring | [LeetCode](https://leetcode.com/problems/is-graph-bipartite/) | ⬜ | | ⭐ Classic. Also try the DSU version |
| 4 | 886 · Possible Bipartition | Medium | Build graph from dislikes | [LeetCode](https://leetcode.com/problems/possible-bipartition/) | ⬜ | | |
| 5 | 1042 · Flower Planting With No Adjacent | Medium | Greedy colouring (degree ≤ 3) | [LeetCode](https://leetcode.com/problems/flower-planting-with-no-adjacent/) | ⬜ | | Contrast: 4 colours, not 2 |
| 6 | 2493 · Divide Nodes Into the Maximum Number of Groups | Hard | Bipartite check + BFS depth per component | [LeetCode](https://leetcode.com/problems/divide-nodes-into-the-maximum-number-of-groups/) | ⬜ | | Stretch |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### P1 · Bipartite or not?

For each graph, say whether it's bipartite. If yes, give the two groups. If not, name an odd cycle.

1. A path `0–1–2–3–4`
2. A cycle of 5 nodes: `0–1–2–3–4–0`
3. A cycle of 6 nodes: `0–1–2–3–4–5–0`
4. A star: node 0 connected to 1, 2, 3, 4
5. A 2 × 3 grid of cells, connected up/down/left/right
6. The square `0–1–2–3–0` plus the diagonal `1–3`

<details><summary>Answer</summary>

1. **Yes.** {0, 2, 4} and {1, 3}. Every tree is bipartite.
2. **No.** The whole cycle has length 5 (odd).
3. **Yes.** {0, 2, 4} and {1, 3, 5}. Even cycles alternate perfectly.
4. **Yes.** {0} and {1, 2, 3, 4}.
5. **Yes.** Colour cell (r, c) by `(r + c) % 2`, like a chessboard.
6. **No.** The diagonal creates the triangles 1–2–3 and 0–1–3.
</details>

### P2 · Colour the two teams

Six friends, with rivalries (rivals must be on different teams):
`Asha–Ben, Ben–Chetan, Chetan–Divya, Divya–Asha, Esha–Farhan`

1. Run BFS colouring, starting with Asha = Red and visiting people in the order listed. Give each person's team.
2. The group adds a new rivalry, **Asha–Chetan**. What happens, and which cycle is responsible?
3. Instead, they add **Ben–Esha**. Still possible? Give the teams.

<details><summary>Answer</summary>

1. Asha **Red** → her rivals Ben and Divya are **Blue** → Chetan (rival of Ben and Divya) is **Red**. That component is done. Esha starts a new component: **Red**, so Farhan is **Blue**.
   Teams: Red = {Asha, Chetan, Esha}, Blue = {Ben, Divya, Farhan}.
2. Asha and Chetan are both Red, and now they're rivals: **impossible**. The cycle Asha–Ben–Chetan–Asha has length 3 (odd).
3. **Still possible.** Ben is Blue, so Esha must be Red (she already is) and Farhan stays Blue. Adding an edge between two components never creates a cycle, so you can always flip one whole component if needed.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · Is Graph Bipartite?</summary>

The input is already an adjacency list, and the graph may be disconnected. Loop over every node, and BFS-colour from each uncoloured one. If an edge has the same colour on both ends, return False.
</details>

<details><summary>4 · Possible Bipartition</summary>

Build an undirected graph with 1-indexed nodes, where every dislike is an edge, then run the same check as #3.
</details>

<details><summary>5 · Flower Planting With No Adjacent</summary>

Not a bipartite check: there are 4 colours, and every garden has at most 3 neighbours. Go through the gardens in order, and give each one the first flower type none of its neighbours uses. There's always one free.
</details>

<details><summary>6 · Divide Nodes Into the Maximum Number of Groups</summary>

If any component isn't bipartite, return -1. Otherwise, for each component, BFS from **every** node in it. The number of BFS levels is how many groups that component can make. Take the max per component, and sum over components. n ≤ 500, so O(n · (n + m)) is fine.
</details>
