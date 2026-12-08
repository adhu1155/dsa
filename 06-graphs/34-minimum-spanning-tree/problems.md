# 34 · Minimum Spanning Tree (Kruskal, Prim) — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | M1 · Kruskal vs Prim by hand | Easy | Both algorithms | [↓](#m1--kruskal-vs-prim-by-hand) | ⬜ | | |
| 2 | M2 · Wells and pipes (virtual node) | Medium | Extra source node | [↓](#m2--wells-and-pipes-virtual-node) | ⬜ | | |
| 3 | 1584 · Min Cost to Connect All Points | Medium | Dense Prim O(n²) / Kruskal | [LeetCode](https://leetcode.com/problems/min-cost-to-connect-all-points/) | ⬜ | | ⭐ Classic |
| 4 | 1631 · Path With Minimum Effort | Medium | Minimax via Kruskal + DSU | [LeetCode](https://leetcode.com/problems/path-with-minimum-effort/) | ⬜ | | Redo from topic 31 the Kruskal way |
| 5 | 778 · Swim in Rising Water | Hard | Minimax via Kruskal + DSU | [LeetCode](https://leetcode.com/problems/swim-in-rising-water/) | ⬜ | | Redo from topic 31 |
| 6 | 1697 · Checking Existence of Edge Length Limited Paths | Hard | Offline queries sorted by limit | [LeetCode](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/) | ⬜ | | |
| 7 | 1579 · Remove Max Number of Edges to Keep Graph Fully Traversable | Hard | Kruskal-style with two DSUs | [LeetCode](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/) | ⬜ | | Redo from topic 30 |
| 8 | 1489 · Find Critical and Pseudo-Critical Edges in MST | Hard | Re-run Kruskal excluding/forcing each edge | [LeetCode](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### M1 · Kruskal vs Prim by hand

Undirected graph on 7 nodes, A–G:
`A–B 7, A–D 5, B–C 8, B–D 9, B–E 7, C–E 5, D–E 15, D–F 6, E–F 8, E–G 9, F–G 11`

1. Run **Kruskal**: list the edges in sorted order and mark each taken ✅ or skipped ❌ (cycle).
2. Run **Prim** from A: list the edges in the order they're added.
3. What's the MST's total weight? Do both algorithms pick the same edges?
4. Is A–B–E–… the shortest path from A to E? Compare the MST path with the direct shortest path.

<details><summary>Answer</summary>

1. Sorted: A–D 5 ✅, C–E 5 ✅, D–F 6 ✅, A–B 7 ✅, B–E 7 ✅ (joins {A, B, D, F} with {C, E}), B–C 8 ❌, E–F 8 ❌, B–D 9 ❌, E–G 9 ✅. That's 6 edges = V − 1, so stop.
2. Prim from A: A–D 5 → D–F 6 → A–B 7 → B–E 7 → E–C 5 → E–G 9.
3. Total = 5 + 5 + 6 + 7 + 7 + 9 = **39**. Same edge set here (Kruskal picks globally cheapest first, Prim grows locally, and they agree). With ties, they could pick different but equally cheap trees.
4. MST path A → E is A–B–E = 7 + 7 = **14**. The shortest path is also 14 here (A–D–E would be 5 + 15 = 20). That's luck: in general, MST paths are not shortest paths. They only minimise the **largest** edge used (here the max is 7).
</details>

### M2 · Wells and pipes (virtual node)

3 houses. Digging a well costs `[1, 2, 2]` for houses 1, 2, 3. Pipes: `1–2 cost 1`, `2–3 cost 1`. Every house needs water, either from its own well or through pipes from a house that has water.

1. Why isn't this a plain MST problem on the 3 houses?
2. Add a virtual node 0. What edges does it get?
3. Find the minimum total cost.

<details><summary>Answer</summary>

1. A house can get water **without** being connected to any other house (by digging a well). A plain MST would force all houses into one connected network.
2. Node 0 is "the ground water". Add an edge `0–i` with weight `wells[i]` for every house: `0–1 1`, `0–2 2`, `0–3 2`. Digging a well = connecting to node 0.
3. Kruskal on 4 nodes: 0–1 1 ✅, 1–2 1 ✅, 2–3 1 ✅. That's 3 edges = V − 1. Total = **3**: dig one well at house 1 and pipe water to 2 and 3.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · Min Cost to Connect All Points</summary>

It's a complete graph with Manhattan distances. With n ≤ 1000, the O(n²) array Prim (no heap, no edge list) is the cleanest. Kruskal works too, but sorting ~500 000 edges is slower.
</details>

<details><summary>4 · Path With Minimum Effort (Kruskal way)</summary>

Make an edge between neighbouring cells with weight `|h1 - h2|`. Sort the edges and union them in order. The first time the top-left and bottom-right cells are connected, the current edge weight is the answer.
</details>

<details><summary>5 · Swim in Rising Water (Kruskal way)</summary>

Process cells in increasing height (that's the time they become swimmable). Union each one with any already-swimmable neighbours. When (0, 0) and (n-1, n-1) connect, the current height is the answer.
</details>

<details><summary>6 · Edge Length Limited Paths</summary>

Offline: sort the queries by limit and the edges by length. For each query, union every edge with length **strictly less** than the limit, then check `find(p) == find(q)`. Remember each query's original index.
</details>

<details><summary>7 · Remove Max Edges (Kruskal view)</summary>

Every edge has the same "cost", so the trick is the order: type-3 edges first (they help both people), then type 1 and type 2 into separate DSUs. Keep only the edges that actually merge something.
</details>

<details><summary>8 · Critical and Pseudo-Critical Edges</summary>

Compute the MST weight W. For each edge e: if the MST **without** e is heavier than W (or disconnected), e is **critical**. Otherwise, if the MST **forced to include** e (union it first, add its weight) still weighs W, e is **pseudo-critical**. n ≤ 100 and E ≤ 200, so O(E² α) is fine.
</details>
