# 28 · Topological Sort — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | T1 · Kahn's algorithm by hand | Easy | In-degree queue | [↓](#t1--kahns-algorithm-by-hand) | ⬜ | | |
| 2 | 207 · Course Schedule | Medium | Kahn's / cycle check | [LeetCode](https://leetcode.com/problems/course-schedule/) | ⬜ | | ⭐ Classic |
| 3 | 210 · Course Schedule II | Medium | Return the order | [LeetCode](https://leetcode.com/problems/course-schedule-ii/) | ⬜ | | ⭐ Classic |
| 4 | 2192 · All Ancestors of a Node in a DAG | Medium | Propagate sets in topo order | [LeetCode](https://leetcode.com/problems/all-ancestors-of-a-node-in-a-directed-acyclic-graph/) | ⬜ | | |
| 5 | 1462 · Course Schedule IV | Medium | Prerequisite queries | [LeetCode](https://leetcode.com/problems/course-schedule-iv/) | ⬜ | | Revisit with Floyd-Warshall (topic 33) |
| 6 | 802 · Find Eventual Safe States | Medium | Reverse graph + Kahn's | [LeetCode](https://leetcode.com/problems/find-eventual-safe-states/) | ⬜ | | |
| 7 | 851 · Loud and Rich | Medium | Propagate best along edges | [LeetCode](https://leetcode.com/problems/loud-and-rich/) | ⬜ | | |
| 8 | 2115 · Find All Possible Recipes from Given Supplies | Medium | Ingredients → recipes | [LeetCode](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/) | ⬜ | | |
| 9 | 310 · Minimum Height Trees | Medium | Peel leaves layer by layer | [LeetCode](https://leetcode.com/problems/minimum-height-trees/) | ⬜ | | |
| 10 | 2050 · Parallel Courses III | Hard | DP on a DAG | [LeetCode](https://leetcode.com/problems/parallel-courses-iii/) | ⬜ | | |
| 11 | 1203 · Sort Items by Groups Respecting Dependencies | Hard | Two-level topo sort | [LeetCode](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### T1 · Kahn's algorithm by hand

Tasks and dependencies (`x → y` means x before y):
`A → C, B → C, B → D, C → E, D → E, E → F`

1. Write the initial in-degree of every task.
2. Run Kahn's algorithm. When several tasks are ready, pick them alphabetically. Write the order.
3. How many "rounds" (layers) are needed if every ready task can run in parallel? List the layers.
4. Add the edge `F → B`. What happens, and why?

<details><summary>Answer</summary>

1. In-degree: A 0, B 0, C 2, D 1, E 2, F 1.
2. Queue [A, B] → pop A (C: 2→1) → pop B (C: 1→0, D: 1→0) → queue [C, D] → pop C (E: 2→1) → pop D (E: 1→0) → pop E (F: 1→0) → pop F.
   Order: **A, B, C, D, E, F**
3. **4 layers:** {A, B} → {C, D} → {E} → {F}.
4. Now there's the cycle **B → D → E → F → B**. B's in-degree is 1, so the queue starts as [A] only. Popping A lowers C to 1, but C still waits on B, which is stuck on the cycle. Kahn's outputs only **[A]**. Its length (1) is less than 6, so a cycle is reported and no valid order exists. Note that C is stuck even though it's not *on* the cycle: it depends on something that is.
</details>

---

## Hints (open only when stuck)

<details><summary>2 · Course Schedule</summary>

`[a, b]` means b → a. Run Kahn's algorithm and return `count == numCourses`. Equivalent: DFS with 3 colours, and a grey node means a cycle.
</details>

<details><summary>3 · Course Schedule II</summary>

Same as 207, but return the Kahn's order. If its length is less than n, return `[]`.
</details>

<details><summary>4 · All Ancestors of a Node in a DAG</summary>

Process nodes in topo order. For each edge u → v: `anc[v] |= anc[u] | {u}`. Sort each set at the end. (Or: DFS from every node and add that node to everything it reaches.)
</details>

<details><summary>5 · Course Schedule IV</summary>

n ≤ 100, so build a full `reach[u][v]` table. Either propagate ancestor sets in topo order (like #4), or use Floyd-Warshall-style transitive closure: `reach[i][j] |= reach[i][k] and reach[k][j]`.
</details>

<details><summary>6 · Find Eventual Safe States</summary>

Terminal nodes (out-degree 0) are safe. Reverse every edge and run Kahn's starting from the terminal nodes, using **out-degree** as the counter. Everything that gets popped is safe. Return it sorted.
</details>

<details><summary>7 · Loud and Rich</summary>

Edge richer → poorer. Start with `answer[i] = i`. In topo order, for each u → v: if `quiet[answer[u]] < quiet[answer[v]]`, set `answer[v] = answer[u]`. (Or DFS + memo on "the quietest person at least as rich as me".)
</details>

<details><summary>8 · Find All Possible Recipes</summary>

Edge ingredient → recipe. A recipe's in-degree is its number of ingredients. Start the queue with the supplies. When a recipe's in-degree hits 0, it can be made, and it becomes an ingredient itself.
</details>

<details><summary>9 · Minimum Height Trees</summary>

The answer is the centre of the tree's longest path: 1 or 2 nodes. Peel all leaves (degree 1) layer by layer, like Kahn's, until at most 2 nodes remain.
</details>

<details><summary>10 · Parallel Courses III</summary>

`finish[v] = time[v] + max(finish[u] for all prerequisites u)`. Compute it in topo order. The answer is `max(finish)`.
</details>

<details><summary>11 · Sort Items by Groups</summary>

Give every ungrouped item its own new group. Build two graphs: items (all dependencies) and groups (dependencies that cross groups). Topo-sort both. Then output the groups in order, and inside each group its items in item-topo order. Either sort failing → `[]`.
</details>
