# 31 · Dijkstra's Algorithm

> **Stage:** 06 Graphs · **Importance:** 🟠 High · **Prerequisites:** Heaps, BFS
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Dijkstra's algorithm** finds the **shortest path from one source to every other node** in a graph whose edge weights are **non-negative**. Think of it as "BFS with a priority queue": instead of the oldest discovered node, it always expands the **closest unfinished node**.

```
        A
     4 / \ 1             Shortest distances from A:
      B   C              A: 0
     1 \ / 2             C: 1  (A → C)
        D                D: 3  (A → C → D), beats A → B → D = 5
        |5               B: 4  (A → B), ties with A → C → D → B = 4
        E                E: 8  (A → C → D → E)
```

Edges (undirected): A–B 4, A–C 1, B–D 1, C–D 2, D–E 5. Notice that the shortest route to D doesn't use the "obvious" first hop to B. Dijkstra finds it because it always expands the cheapest frontier node first.

**The greedy rule:** the unfinished node with the smallest tentative distance is **final**. Nothing can improve it later, because every other route goes through a node that's already at least as far away, and edges can't be negative.

## 2. Real-life example (daily things)

**Planning the quickest route to a wedding venue.** You know the travel time of every road between junctions. You start at home (0 minutes).
- Mark every junction directly reachable with its time: "Market 5 min, Temple 12 min."
- The closest one, Market at 5 min, is now **certain**: any other way to the Market goes through a junction that's already ≥ 5 min away.
- From the Market, update its neighbours: "Temple via Market is 5 + 4 = 9 min, better than 12."
- Repeat: always lock in the closest uncertain junction next.

When the venue gets locked in, you have the quickest route. Google Maps does a souped-up version of this.

**Why negative weights break it.** Imagine a road that *pays you back* time (a negative weight), like a magic shortcut. You'd have locked in the Temple at 9 minutes, then later discover a route that reaches it in 7 because of a −5 road. Dijkstra never revisits locked-in nodes, so it gives the wrong answer. That's what Bellman-Ford (topic 32) is for.

**A hospital emergency queue.** Patients aren't seen in arrival order (that's BFS) but by urgency: the min-heap always hands the doctor the most urgent case. Dijkstra's heap does the same thing with "closest node".

## 3. How it works (internals)

```
dist = {source: 0}, all others ∞
heap = [(0, source)]
while heap:
    d, u = heappop(heap)
    if d > dist[u]: continue          ← stale entry, skip ("lazy deletion")
    for (v, w) in graph[u]:
        if d + w < dist[v]:            ← "relax" the edge u → v
            dist[v] = d + w
            heappush(heap, (dist[v], v))
```

**Lazy deletion.** Python's `heapq` can't lower a key in place. Instead, push a **new** entry with the better distance and leave the old one in the heap. When the old one is popped later, `d > dist[u]` tells you it's outdated, so skip it. The heap can hold up to O(E) entries, which is still fine.

**Trace** on the graph above (from A):

| Pop | Final? | Relaxations | Heap after (dist, node) |
|---|---|---|---|
| (0, A) | A = 0 | B: ∞ → 4, C: ∞ → 1 | (1, C), (4, B) |
| (1, C) | C = 1 | D: ∞ → 3 | (3, D), (4, B) |
| (3, D) | D = 3 | B: 3 + 1 = 4, not < 4 · E: ∞ → 8 | (4, B), (8, E) |
| (4, B) | B = 4 | – | (8, E) |
| (8, E) | E = 8 | – | empty |

**Path reconstruction.** Record `parent[v] = u` whenever you relax `u → v`. Walk back from the target.

**Early exit.** If you only need one target, stop when the target is **popped** (not when it's first pushed: a better route may still be in the heap).

**Variants that reuse the same skeleton:**
- **Max probability** (1514): maximise the product. Use a max-heap (push `-prob`), relax with `p × w > best[v]`.
- **Minimax path** (1631, 778): the cost of a path is its **largest** edge. Relax with `max(d, w) < dist[v]`.
- **State Dijkstra:** the node is `(vertex, extra)`, for example `(city, stops used)` or `(cell, k)`.

## 4. Operations & Complexity

| Implementation | Time | Best for |
|---|---|---|
| Binary heap (`heapq`) + lazy deletion | **O((V + E) log V)** | Sparse graphs (almost always) |
| Array scan, no heap | O(V²) | Dense graphs, E ≈ V² |
| Fibonacci heap (theory) | O(E + V log V) | Interviews: just mention it |
| Space | O(V + E) | |

| Algorithm | Weights | Single / all sources | Time |
|---|---|---|---|
| BFS | All equal | Single | O(V + E) |
| 0-1 BFS | 0 or 1 | Single | O(V + E) |
| **Dijkstra** | **≥ 0** | Single | O((V + E) log V) |
| Bellman-Ford (32) | Any, detects negative cycles | Single | O(V · E) |
| Floyd-Warshall (33) | Any, no negative cycles | All pairs | O(V³) |

## 5. When to use / When not to

✅ **Use Dijkstra when:**
- Edges have **different non-negative weights** (time, distance, cost, effort) and you want the cheapest path.
- The path cost is built **monotonically**: sum of weights, max of weights (minimax), or product of probabilities ≤ 1.
- You need distances from **one source** to everything (or to one target, with an early exit).
- The state needs extra info (fuel, stops, keys): run Dijkstra on `(node, state)`.

❌ **Don't use it when:**
- Any edge weight is **negative**: use Bellman-Ford. Dijkstra can return wrong answers.
- All weights are **equal**: plain BFS is simpler and O(V + E).
- Weights are only **0/1**: 0-1 BFS is O(V + E).
- There's a **limit on the number of edges** (at most k stops). Plain Dijkstra keyed on cost alone can prune a path that's cheaper per-stop. Use Bellman-Ford with k rounds, or Dijkstra over `(node, stops)`.
- You need **all-pairs** distances on a small graph: Floyd-Warshall is simpler.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Single-source distances** | Classic Dijkstra, answer = max/specific dist | 743 Network Delay Time |
| **Max probability** | Max-heap, multiply | 1514 |
| **Minimax on a grid** | Path cost = max edge along it | 1631, 778 |
| **Count shortest paths** | `ways[v]` += when equal, reset when better | 1976 |
| **Grid with cost to change direction** | 0-1 weights → 0-1 BFS or Dijkstra | 1368 |
| **Multi-source then Dijkstra** | BFS for a safeness map, then maximin path | 2812 |
| **Dynamic graph** | Add edges, then re-run Dijkstra per query | 2642 |
| **Second shortest / k-th** | Keep up to k distances per node | 2045 (Hard) |
| **Reachable nodes with a budget** | Dijkstra + count partial edges | 882 |
| **Dijkstra + DP on distances** | Distances from the target define a DAG; count paths on it | 1786 |
| **State Dijkstra** | Node = (vertex, stops / fuel / keys) | 787 variant |

## 7. Code template (Python)

```python
import heapq
from collections import defaultdict


# ---------- 1. Classic Dijkstra with path reconstruction ----------
def dijkstra(graph, src):
    """graph: {u: [(v, w), ...]} with w >= 0. Returns (dist, parent)."""
    dist = {src: 0}
    parent = {src: None}
    heap = [(0, src)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue                        # stale entry
        for v, w in graph.get(u, []):
            nd = d + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd
                parent[v] = u
                heapq.heappush(heap, (nd, v))
    return dist, parent


def path_to(parent, target):
    if target not in parent:
        return []
    path = []
    while target is not None:
        path.append(target)
        target = parent[target]
    return path[::-1]


# ---------- 2. Network Delay Time (LC 743) ----------
def network_delay_time(times, n, k):
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))
    dist, _ = dijkstra(graph, k)
    return max(dist.values()) if len(dist) == n else -1


# ---------- 3. Max probability path (LC 1514): max-heap ----------
def max_probability(n, edges, succ_prob, start, end):
    graph = defaultdict(list)
    for (a, b), p in zip(edges, succ_prob):
        graph[a].append((b, p))
        graph[b].append((a, p))
    best = [0.0] * n
    best[start] = 1.0
    heap = [(-1.0, start)]                  # negate for a max-heap
    while heap:
        neg_p, u = heapq.heappop(heap)
        p = -neg_p
        if u == end:
            return p                        # popped = final
        if p < best[u]:
            continue
        for v, w in graph[u]:
            if p * w > best[v]:
                best[v] = p * w
                heapq.heappush(heap, (-best[v], v))
    return 0.0


# ---------- 4. Minimax on a grid (LC 1631 Path With Minimum Effort) ----------
def minimum_effort_path(heights):
    rows, cols = len(heights), len(heights[0])
    effort = [[float("inf")] * cols for _ in range(rows)]
    effort[0][0] = 0
    heap = [(0, 0, 0)]
    while heap:
        e, r, c = heapq.heappop(heap)
        if (r, c) == (rows - 1, cols - 1):
            return e
        if e > effort[r][c]:
            continue
        for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
            if 0 <= nr < rows and 0 <= nc < cols:
                ne = max(e, abs(heights[nr][nc] - heights[r][c]))   # max, not sum
                if ne < effort[nr][nc]:
                    effort[nr][nc] = ne
                    heapq.heappush(heap, (ne, nr, nc))
    return 0


# ---------- 5. Count the shortest paths (LC 1976) ----------
def count_paths(n, roads):
    MOD = 10**9 + 7
    graph = defaultdict(list)
    for u, v, t in roads:
        graph[u].append((v, t))
        graph[v].append((u, t))
    dist = [float("inf")] * n
    ways = [0] * n
    dist[0], ways[0] = 0, 1
    heap = [(0, 0)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue
        for v, t in graph[u]:
            nd = d + t
            if nd < dist[v]:                # strictly better: reset the count
                dist[v], ways[v] = nd, ways[u]
                heapq.heappush(heap, (nd, v))
            elif nd == dist[v]:             # another equally short route
                ways[v] = (ways[v] + ways[u]) % MOD
    return ways[n - 1]


# ---------- 6. Dense graph: O(V²) Dijkstra without a heap ----------
def dijkstra_dense(matrix, src):
    INF = float("inf")
    n = len(matrix)
    dist = [INF] * n
    dist[src] = 0
    done = [False] * n
    for _ in range(n):
        u = min((i for i in range(n) if not done[i]), key=lambda i: dist[i])
        if dist[u] == INF:
            break                            # the rest are unreachable
        done[u] = True
        for v in range(n):
            w = matrix[u][v]
            if w != INF and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    return dist


if __name__ == "__main__":
    g = {"A": [("B", 4), ("C", 1)], "B": [("A", 4), ("D", 1)],
         "C": [("A", 1), ("D", 2)], "D": [("B", 1), ("C", 2), ("E", 5)], "E": [("D", 5)]}
    dist, parent = dijkstra(g, "A")
    assert dist == {"A": 0, "B": 4, "C": 1, "D": 3, "E": 8}
    assert path_to(parent, "E") == ["A", "C", "D", "E"]
    assert path_to(parent, "Z") == []

    assert network_delay_time([[2, 1, 1], [2, 3, 1], [3, 4, 1]], 4, 2) == 2
    assert network_delay_time([[1, 2, 1]], 2, 2) == -1

    assert abs(max_probability(3, [[0, 1], [1, 2], [0, 2]], [0.5, 0.5, 0.2], 0, 2) - 0.25) < 1e-9
    assert max_probability(3, [[0, 1]], [0.5], 0, 2) == 0.0

    assert minimum_effort_path([[1, 2, 2], [3, 8, 2], [5, 3, 5]]) == 2
    assert minimum_effort_path([[1, 2, 1, 1, 1], [1, 2, 1, 2, 1], [1, 2, 1, 2, 1],
                                [1, 2, 1, 2, 1], [1, 1, 1, 2, 1]]) == 0

    roads = [[0, 6, 7], [0, 1, 2], [1, 2, 3], [1, 3, 3], [6, 3, 3], [3, 5, 1],
             [6, 5, 1], [2, 5, 1], [0, 4, 5], [4, 6, 2]]
    assert count_paths(7, roads) == 4

    INF = float("inf")
    m = [[0, 4, 1, INF], [4, 0, INF, 1], [1, INF, 0, 2], [INF, 1, 2, 0]]
    assert dijkstra_dense(m, 0) == [0, 4, 1, 3]
    print("all Dijkstra examples passed")
```

## 8. Pitfalls & edge cases

- **Negative edges.** Dijkstra can silently return wrong answers. (The lazy template above re-processes improved nodes, so it may survive small cases, but it can take exponential time and early exit becomes wrong.) Check the constraints. If weights can be negative, use Bellman-Ford.
- **Forgetting the stale check** (`if d > dist[u]: continue`). It stays correct but re-expands nodes many times, which can turn into TLE.
- **Early exit when the target is pushed** instead of popped. A cheaper route might still be waiting in the heap. Only a **pop** makes a distance final.
- **Pushing `(node, dist)` instead of `(dist, node)`.** The heap orders by the first tuple item. Put the distance first.
- **Comparing uncomparable items.** If two entries tie on distance, Python compares the next item. Nodes that are objects without `<` raise TypeError. Add a counter as a tie-breaker: `(dist, count, node)`.
- **Using a visited set marked on push** (BFS-style). That's wrong for Dijkstra: a node can be discovered first by an expensive route and improved later. Finalise on **pop**.
- **Unreachable nodes.** Their distance stays ∞. Network Delay Time must return -1 when some node is never reached.
- **1-indexed vs 0-indexed nodes** in the input. Size your arrays as `n + 1` when needed.
- **Max-probability with a min-heap.** Negate the probability when pushing, and un-negate when popping.
- **k-stops constraint (787).** Plain Dijkstra on cost alone prunes paths that are pricier but use fewer stops. Track stops in the state or use Bellman-Ford.

## 9. Quick revision (cheat sheet)

```
Dijkstra: single source, weights ≥ 0. Greedy: smallest popped dist is FINAL.

dist[src] = 0; heap = [(0, src)]
while heap:
    d, u = heappop(heap)
    if d > dist[u]: continue          # stale
    for v, w in g[u]:
        if d + w < dist[v]:
            dist[v] = d + w; parent[v] = u
            heappush(heap, (dist[v], v))

O((V + E) log V) with heapq · O(V²) dense version
Target only → return when the target is POPPED
Variants: max prob (negate, multiply) · minimax (max instead of +) · count ways (== adds, < resets)
Negative weights → Bellman-Ford · equal weights → BFS · 0/1 → 0-1 BFS
```
