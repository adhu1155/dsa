# 32 · Bellman-Ford

> **Stage:** 06 Graphs · **Importance:** 🟢 Low · **Prerequisites:** Dijkstra
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Bellman-Ford** finds single-source shortest paths like Dijkstra, but it **works with negative edge weights** and can **detect negative cycles**. It's slower (O(V · E)) and much simpler: no heap, just repeated passes over every edge.

```
Repeat V − 1 times:
    for every edge (u, v, w):
        if dist[u] + w < dist[v]:  dist[v] = dist[u] + w      ← "relax"
One more pass: if ANY edge can still be relaxed → negative cycle
```

**Why V − 1 rounds?** A shortest path without cycles uses at most V − 1 edges. After round *i*, every shortest path that uses ≤ *i* edges is correct. So V − 1 rounds cover every simple path.

**A negative cycle** is a loop whose total weight is below zero. Going around it again and again lowers the cost forever, so "shortest path" stops making sense. Bellman-Ford spots it: if a V-th round still improves something, a negative cycle is reachable.

## 2. Real-life example (daily things)

**Cashback offers on a travel route.** Most legs of a trip cost money (positive weights). But some come with **cashback**: book the Pune → Goa bus through an app and get ₹300 back, more than the ticket. That leg has a **negative** weight. Dijkstra would lock in "the cheapest way to Goa" too early and miss that a pricier route through Pune ends up cheaper. Bellman-Ford keeps re-checking every road, round after round, so cashback anywhere eventually shows up in every distance.

**Currency arbitrage (negative cycle).** Exchange ₹ → $ → € → ₹. If you end up with more rupees than you started with, you've found a money loop. Take `-log(rate)` as each edge weight: a profitable loop becomes a **negative cycle**. Banks run cycle detection to spot (and shut down) these loops.

**Cheapest flight with at most k stops.** "What's the cheapest flight from Delhi to Kochi with **at most 2 stops**?" Round 1 finds the best direct flights. Round 2 finds the best with ≤ 1 stop. Round 3 finds ≤ 2 stops. Bellman-Ford's rounds map exactly onto "number of edges used", which is why it's the go-to for "at most k stops" (LeetCode 787).

## 3. How it works (internals)

**Trace** on edges `S→A 4, S→B 5, A→C 3, B→A -2, C→D 2` (V = 5, so up to 4 rounds). Edges are processed in that order.

| Round | S | A | B | C | D | What changed |
|---|---|---|---|---|---|---|
| init | 0 | ∞ | ∞ | ∞ | ∞ | |
| 1 | 0 | 4 → **3** | 5 | 7 | 9 | S→A sets A = 4, S→B sets B = 5, A→C sets C = 7, B→A improves A to 3, C→D sets D = 9 |
| 2 | 0 | 3 | 5 | **6** | **8** | A→C: 3 + 3 = 6, C→D: 8 |
| 3 | 0 | 3 | 5 | 6 | 8 | nothing changed → **stop early** |

Within one round, an update can feed into a later edge in the same round (as A → C did in round 1). That's fine for plain shortest paths: it only speeds things up.

**Early stop.** If a whole round changes nothing, all distances are final. Often that happens long before V − 1 rounds.

**The k-edges variant (LC 787).** "At most k stops" = at most k + 1 edges. You must stop updates from chaining within one round, otherwise one round could use several edges. Fix: relax using a **copy** of the previous round's distances.

```
for round in range(k + 1):
    new = dist[:]                                  ← copy
    for u, v, w in edges:
        if dist[u] + w < new[v]:  new[v] = dist[u] + w   ← read OLD, write NEW
    dist = new
```

**Negative cycle check.** After V − 1 rounds, do one more. Any improvement means a negative cycle reachable from the source. To find the nodes affected, run V more rounds and mark every node that still improves as `-∞`.

**SPFA (Shortest Path Faster Algorithm).** A queue-based Bellman-Ford that only re-relaxes edges out of nodes whose distance just changed. It's often fast in practice, with the same O(V · E) worst case.

## 4. Operations & Complexity

| Version | Time | Space |
|---|---|---|
| Bellman-Ford | **O(V · E)** | O(V) |
| With early stop | O(V · E) worst, often much less | O(V) |
| k-edge-limited (copy per round) | O(k · E) | O(V) |
| SPFA (queue) | O(V · E) worst, often ~O(E) | O(V) |
| Negative cycle detection | +1 round: O(E) | |

| | Dijkstra | Bellman-Ford |
|---|---|---|
| Negative edges | ❌ | ✅ |
| Detects negative cycles | ❌ | ✅ |
| Limit on number of edges | Awkward | ✅ Natural (rounds = edges) |
| Time | O((V + E) log V) | O(V · E) |
| Data structure | Heap | Just the edge list |

## 5. When to use / When not to

✅ **Use Bellman-Ford when:**
- Some edge weights are **negative** (refunds, cashback, energy gained).
- You must **detect negative cycles** (arbitrage, inconsistent constraints).
- There's a **limit on the number of edges / stops** (787 Cheapest Flights Within K Stops).
- The graph is small, and you want the simplest possible correct code: one loop over an edge list.
- **Difference constraints** (`x_j - x_i ≤ c` systems), which reduce to shortest paths with negative edges.

❌ **Don't use it when:**
- All weights are non-negative and the graph is big: Dijkstra is much faster.
- Weights are equal: BFS. Weights 0/1: 0-1 BFS.
- You need **all-pairs** distances on a small dense graph: Floyd-Warshall (topic 33) handles negatives too.
- The graph is a **DAG**: relax edges in topological order once, O(V + E), negatives allowed.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **At most k stops** | k + 1 rounds, relax from a copy | 787 Cheapest Flights Within K Stops |
| **Single source, any weights** | V − 1 rounds + early stop | 743 (works too, just slower) |
| **Negative cycle detection** | One extra round | Exercise B2 |
| **Arbitrage** | Weights `-log(rate)`, negative cycle = profit | Exercise B3 |
| **Difference constraints** | Edge i → j weight c for `x_j - x_i ≤ c`, a virtual source to all | Scheduling puzzles |
| **SPFA** | Queue of changed nodes | Faster in practice on random graphs |

## 7. Code template (Python)

```python
import math

INF = float("inf")


# ---------- 1. Bellman-Ford with early stop + negative cycle check ----------
def bellman_ford(n, edges, src):
    """edges: (u, v, w), directed. Returns (dist, has_negative_cycle)."""
    dist = [INF] * n
    dist[src] = 0
    for _ in range(n - 1):
        changed = False
        for u, v, w in edges:
            if dist[u] != INF and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                changed = True
        if not changed:
            break                            # all distances final
    negative_cycle = any(dist[u] != INF and dist[u] + w < dist[v] for u, v, w in edges)
    return dist, negative_cycle


# ---------- 2. Mark nodes affected by a negative cycle as -inf ----------
def bellman_ford_full(n, edges, src):
    dist, _ = bellman_ford(n, edges, src)
    for _ in range(n):                       # spread -inf through everything reachable
        for u, v, w in edges:
            if dist[u] != INF and dist[u] + w < dist[v]:
                dist[v] = -INF
    return dist


# ---------- 3. At most k stops (LC 787): relax from a COPY ----------
def find_cheapest_price(n, flights, src, dst, k):
    dist = [INF] * n
    dist[src] = 0
    for _ in range(k + 1):                   # k stops = k + 1 edges
        new = dist[:]
        for u, v, w in flights:
            if dist[u] != INF and dist[u] + w < new[v]:
                new[v] = dist[u] + w         # read from the OLD round only
        dist = new
    return -1 if dist[dst] == INF else dist[dst]


# ---------- 4. Arbitrage detection with -log(rate) ----------
def has_arbitrage(rates):
    """rates[i][j] = units of currency j for 1 unit of currency i."""
    n = len(rates)
    edges = [(i, j, -math.log(rates[i][j]))
             for i in range(n) for j in range(n) if i != j and rates[i][j] > 0]
    dist = [0.0] * n                         # virtual source: start everywhere at 0
    for _ in range(n - 1):
        for u, v, w in edges:
            if dist[u] + w < dist[v] - 1e-12:
                dist[v] = dist[u] + w
    return any(dist[u] + w < dist[v] - 1e-12 for u, v, w in edges)


# ---------- 5. SPFA: queue-based Bellman-Ford ----------
def spfa(n, edges, src):
    from collections import deque
    graph = [[] for _ in range(n)]
    for u, v, w in edges:
        graph[u].append((v, w))
    dist = [INF] * n
    dist[src] = 0
    in_queue = [False] * n
    relax_count = [0] * n
    queue = deque([src])
    in_queue[src] = True
    while queue:
        u = queue.popleft()
        in_queue[u] = False
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                relax_count[v] += 1
                if relax_count[v] >= n:
                    return None              # negative cycle
                if not in_queue[v]:
                    queue.append(v)
                    in_queue[v] = True
    return dist


if __name__ == "__main__":
    edges = [(0, 1, 4), (0, 2, 5), (1, 3, 3), (2, 1, -2), (3, 4, 2)]   # S=0 A=1 B=2 C=3 D=4
    dist, neg = bellman_ford(5, edges, 0)
    assert dist == [0, 3, 5, 6, 8] and neg is False
    assert spfa(5, edges, 0) == [0, 3, 5, 6, 8]

    cyc = [(0, 1, 1), (1, 2, -1), (2, 1, -1), (2, 3, 2)]
    assert bellman_ford(4, cyc, 0)[1] is True
    assert bellman_ford_full(4, cyc, 0) == [0, -INF, -INF, -INF]
    assert spfa(4, cyc, 0) is None

    flights = [[0, 1, 100], [1, 2, 100], [2, 0, 100], [1, 3, 600], [2, 3, 200]]
    assert find_cheapest_price(4, flights, 0, 3, 1) == 700   # 0→1→2→3 = 400 needs 2 stops
    assert find_cheapest_price(4, flights, 0, 3, 2) == 400
    assert find_cheapest_price(3, [[0, 1, 100], [1, 2, 100], [0, 2, 500]], 0, 2, 1) == 200
    assert find_cheapest_price(3, [[0, 1, 100], [1, 2, 100], [0, 2, 500]], 0, 2, 0) == 500

    assert has_arbitrage([[1, 0.9, 0.8], [1.2, 1, 0.9], [1.4, 1.1, 1]]) is True
    assert has_arbitrage([[1, 0.5], [1.9, 1]]) is False
    print("all Bellman-Ford examples passed")
```

## 8. Pitfalls & edge cases

- **Relaxing from ∞.** `INF + (-5)` is still `inf` in Python, but in languages with integer "infinity" it overflows. Always guard with `dist[u] != INF`.
- **k-stops without a copy.** If you update `dist` in place, one round can chain several edges and use more stops than allowed. Read from the previous round and write to a new array.
- **Off-by-one on stops.** k stops = **k + 1 edges** = k + 1 rounds.
- **A negative cycle that's unreachable** from the source doesn't affect its distances, and the source-based check won't report it. To find *any* negative cycle, start with `dist = [0] * n` (a virtual source connected to everything).
- **Undirected graphs with a negative edge.** An undirected negative edge is a negative cycle by itself (u → v → u). Bellman-Ford on undirected graphs only makes sense with non-negative weights.
- **Float comparisons** in arbitrage (`-log`). Use a small epsilon, or rounding noise can create fake cycles.
- **Expecting Dijkstra speed.** O(V · E) with V = 10⁴ and E = 10⁵ is 10⁹ operations, far too slow. Check the constraints.

## 9. Quick revision (cheat sheet)

```
Bellman-Ford: single source, NEGATIVE weights OK, detects negative cycles
Repeat V-1 times: for (u,v,w) in edges: dist[v] = min(dist[v], dist[u] + w)
Round i ⇒ all shortest paths with ≤ i edges are correct
Extra round still improves ⇒ negative cycle
No change in a round ⇒ stop early
Time O(V·E) · space O(V) · just an edge list

At most k stops: k+1 rounds, new = dist[:], read dist, write new
Arbitrage: w = -log(rate), negative cycle = profit
Any negative cycle anywhere: start dist = [0]*n
Non-negative weights → Dijkstra · DAG → topo order relax O(V+E)
```
