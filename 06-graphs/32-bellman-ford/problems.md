# 32 · Bellman-Ford — Practice Problems

> **Stage:** 06 Graphs · **Importance:** 🟢 Low
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

LeetCode has few problems that *need* Bellman-Ford, so this list leans on hand exercises. The idea that matters most for interviews is **"rounds = number of edges"** (problem 4).

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | B1 · Trace Bellman-Ford by hand | Easy | Rounds of relaxation | [↓](#b1--trace-bellman-ford-by-hand) | ⬜ | | |
| 2 | B2 · Spot the negative cycle | Easy | Extra round | [↓](#b2--spot-the-negative-cycle) | ⬜ | | |
| 3 | B3 · Currency arbitrage | Medium | −log(rate) + negative cycle | [↓](#b3--currency-arbitrage) | ⬜ | | |
| 4 | 787 · Cheapest Flights Within K Stops | Medium | k + 1 rounds with a copy | [LeetCode](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | ⬜ | | ⭐ Classic |
| 5 | 743 · Network Delay Time | Medium | Plain Bellman-Ford | [LeetCode](https://leetcode.com/problems/network-delay-time/) | ⬜ | | Redo from topic 31, compare speed |
| 6 | 1928 · Minimum Cost to Reach Destination in Time | Hard | DP over time, relax every edge per time step | [LeetCode](https://leetcode.com/problems/minimum-cost-to-reach-destination-in-time/) | ⬜ | | Stretch |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### B1 · Trace Bellman-Ford by hand

Directed edges, processed in this order: `A→B 6, A→C 5, A→D 5, C→B -2, D→C -2, B→E -1, C→E 1, D→F -1, E→G 3, F→G 3`. Source A.

1. Run rounds until nothing changes. Write all distances after each round.
2. How many rounds did it take (counting the final "nothing changed" round)? What's the upper limit for this graph?
3. Would processing the edges in a different order change the final answer? The number of rounds?

<details><summary>Answer</summary>

| Round | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| init | 0 | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | 0 | 6 → **3** | 5 → **3** | 5 | 2 | 4 | 5 |
| 2 | 0 | **1** | 3 | 5 | **0** | 4 | **3** |
| 3 | 0 | 1 | 3 | 5 | 0 | 4 | 3 |

Round 1, step by step: B = 6, C = 5, D = 5, then C→B gives B = 3, D→C gives C = 3, B→E gives E = 2, C→E gives 4 (not better), D→F gives F = 4, E→G gives G = 5, F→G gives 7 (not better).
Round 2: C→B gives 3 − 2 = 1, B→E gives 0, E→G gives 3.

2. **3 rounds** (the third confirms nothing changes). The upper limit is V − 1 = **6** rounds, plus one for the negative-cycle check.
3. The **final distances never change**. The **number of rounds** can. A "good" order (like a topological order) finishes in 1 round, and a bad order can need all V − 1.
</details>

### B2 · Spot the negative cycle

Edges: `0→1 4, 1→2 -1, 2→3 -2, 3→1 1, 3→4 5`. Source 0.

1. Is there a negative cycle? Which nodes form it, and what's its weight?
2. After V − 1 = 4 rounds, which edge still relaxes in the check round?
3. Change `3→1` to weight **4**. Is there still a negative cycle?

<details><summary>Answer</summary>

1. **Yes:** 1 → 2 → 3 → 1 with weight −1 − 2 + 1 = **−2**.
2. Every edge on (or after) the cycle keeps improving. For example, `1→2` keeps relaxing because dist[1] drops by 2 every lap. Nodes 1, 2, 3 and 4 all have distance −∞.
3. The cycle weight becomes −1 − 2 + 4 = **+1**, so **no** negative cycle. The distances are 0, 4, 3, 1, 6.
</details>

### B3 · Currency arbitrage

Rates: 1 USD = 0.9 EUR, 1 EUR = 0.8 GBP, 1 GBP = 1.5 USD.

1. Start with 100 USD and go USD → EUR → GBP → USD. How much do you end up with?
2. Turn each rate into an edge weight `-log(rate)`. Why does "profit" become a "negative cycle"?
3. Which algorithm detects it, and how do you start it so that a cycle anywhere is found?

<details><summary>Answer</summary>

1. 100 × 0.9 = 90 EUR → 90 × 0.8 = 72 GBP → 72 × 1.5 = **108 USD**. That's an 8% profit loop.
2. Profit means `r₁ × r₂ × r₃ > 1`. Take logs: `log r₁ + log r₂ + log r₃ > 0`, which is the same as `-log r₁ - log r₂ - log r₃ < 0`. With weights `-log(rate)`, the loop's total weight is **negative**.
3. **Bellman-Ford.** Start with `dist = [0] * n` (as if a virtual source connects to every currency with weight 0). Run V − 1 rounds, then check whether any edge still relaxes. Use a small epsilon because of floating point.
</details>

---

## Hints (open only when stuck)

<details><summary>4 · Cheapest Flights Within K Stops</summary>

k stops = k + 1 flights. Run exactly k + 1 rounds. In each round, copy `dist`, read from the old array and write to the copy, so one round adds at most one flight. Plain Dijkstra on cost alone is wrong here, because it can discard a pricier route with fewer stops.
</details>

<details><summary>5 · Network Delay Time</summary>

`dist[k] = 0`, then n − 1 rounds over `times`, with early exit. The answer is `max(dist[1..n])`, or -1 if any is ∞. O(n · E): fine for these limits, but notice how much slower it is than Dijkstra on big inputs.
</details>

<details><summary>6 · Minimum Cost to Reach Destination in Time</summary>

`cost[t][v]` = the cheapest fee to be at v at exactly time t. For each t from 0 to maxTime, relax every edge `(u, v, time)` into `t + time`. The answer is `min(cost[t][n-1])` over all t. It's Bellman-Ford's idea, with "rounds" replaced by "time".
</details>
