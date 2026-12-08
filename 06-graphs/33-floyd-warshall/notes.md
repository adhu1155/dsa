# 33 · Floyd-Warshall

> **Stage:** 06 Graphs · **Importance:** 🟢 Low · **Prerequisites:** Dijkstra, DP Basics (helpful)
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Floyd-Warshall** computes the shortest distance between **every pair** of nodes at once. It's three nested loops over a V × V matrix:

```
for k in nodes:            ← "allowed stopover"
    for i in nodes:
        for j in nodes:
            dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])
```

After processing stopover k, `dist[i][j]` is the shortest path from i to j that only passes through nodes `0..k` in between. Once every node has been allowed as a stopover, you have the true all-pairs shortest distances.

- Handles **negative edges** (but not negative cycles).
- Detects negative cycles: `dist[i][i] < 0` for some i.
- O(V³) time, O(V²) space, so it's practical for V up to about 400–500.

It's a **dynamic programming** algorithm: the state is "shortest i → j path using only the first k nodes as intermediates".

## 2. Real-life example (daily things)

**The distance chart in a road atlas.** Old road atlases have a triangle table: find Mumbai's row and Chennai's column, and the cell says 1 330 km. That table is exactly Floyd-Warshall's output: every pair of cities answered in advance.

**How you'd build that chart by hand: "Is it shorter via Pune?"** Start with only direct highways. Now ask, for every pair of cities: *"Would going via Pune be shorter?"* Update the chart. Next: *"Would going via Bengaluru be shorter?"*, using the already-improved chart, so "via Bengaluru" can secretly also include "via Pune". Do this once for every city as a possible stopover. At the end, every route through any combination of stopovers has been considered. That "via k" question is the outer loop.

**Who can reach whom in an office (transitive closure).** "Can the intern's request reach the CEO through the chain of managers?" Replace `min/+` with `or/and`: `reach[i][j] |= reach[i][k] and reach[k][j]`. After all k, you know every indirect link.

## 3. How it works (internals)

**Initial matrix:** `dist[i][i] = 0`, `dist[i][j] = w` for an edge, ∞ otherwise.

**The DP.** Let `D_k[i][j]` be the shortest i → j path whose intermediate nodes are all in `{0, …, k}`. Either the path doesn't use k (`D_{k-1}[i][j]`), or it goes through k exactly once (`D_{k-1}[i][k] + D_{k-1}[k][j]`). Take the min. You can update the matrix **in place**, because row k and column k don't change during round k (going via k to reach k doesn't help, since `dist[k][k] = 0`).

**Trace** (directed): `0→1 3, 0→2 8, 1→2 2, 2→0 5, 1→3 6, 2→3 1`

```
Initial            k = 0 (via 0)       k = 1 (via 1)       k = 2 (via 2)       k = 3
   0  1  2  3         0  1  2  3          0  1  2  3          0  1  2  3       (nothing
0 [0  3  8  ∞]     0 [0  3  8  ∞]      0 [0  3  5  9]      0 [0  3  5  6]       changes)
1 [∞  0  2  6]     1 [∞  0  2  6]      1 [∞  0  2  6]      1 [7  0  2  3]
2 [5  ∞  0  1]     2 [5  8  0  1]      2 [5  8  0  1]      2 [5  8  0  1]
3 [∞  ∞  ∞  0]     3 [∞  ∞  ∞  0]      3 [∞  ∞  ∞  0]      3 [∞  ∞  ∞  0]
```
- k = 0: 2 → 1 via 0 = 5 + 3 = **8**.
- k = 1: 0 → 2 via 1 = 3 + 2 = **5**, 0 → 3 via 1 = 3 + 6 = **9**.
- k = 2: 0 → 3 via 2 = 5 + 1 = **6**, 1 → 0 via 2 = 2 + 5 = **7**, 1 → 3 via 2 = 2 + 1 = **3**.

**Why k must be the OUTER loop.** The DP's layers are "which stopovers are allowed". If you put k inside, `dist[i][k]` and `dist[k][j]` may not be final yet when you use them, and you get wrong answers.

**Path reconstruction.** Keep `nxt[i][j]` = the first hop from i towards j. Initialise `nxt[i][j] = j` for every edge. When going via k improves `dist[i][j]`, set `nxt[i][j] = nxt[i][k]`. Then walk `i → nxt[i][j] → …` until you reach j.

**Negative cycles.** After the algorithm, if `dist[i][i] < 0`, node i is on (or can reach and return from) a negative cycle. Any pair whose path can touch that node has no real shortest distance.

## 4. Operations & Complexity

| | Time | Space |
|---|---|---|
| Floyd-Warshall | **O(V³)** | O(V²) |
| + path reconstruction | O(V³) | O(V²) extra |
| Transitive closure (booleans) | O(V³), or O(V³ / 64) with bitsets | O(V²) |
| Query after precomputing | **O(1)** | |

| All-pairs approach | Time | Negative edges? | Best when |
|---|---|---|---|
| **Floyd-Warshall** | O(V³) | ✅ | Small V (≤ ~400), dense graphs, simple code |
| Dijkstra from every node | O(V · (V + E) log V) | ❌ | Large sparse graphs |
| BFS from every node | O(V · (V + E)) | Unweighted only | Unweighted |
| Bellman-Ford from every node | O(V² · E) | ✅ | Almost never |

## 5. When to use / When not to

✅ **Use Floyd-Warshall when:**
- You need distances between **many / all pairs** and V is small (n ≤ 100–400 in the constraints is a strong hint).
- You'll answer **many queries** "distance from a to b?" after one precomputation.
- Edges can be **negative** (no negative cycles) and you need all pairs.
- You need **transitive closure**: "can i reach j?" for all pairs (prerequisites, ancestry, equivalences).
- You want the **shortest code**: three loops, no heap, no queue.

❌ **Don't use it when:**
- V is large (10⁴ nodes means 10¹² operations).
- You only need **one source**: Dijkstra or BFS.
- The graph is huge and sparse: run Dijkstra from each node instead.
- There are **negative cycles** and you need real distances (they don't exist; detect and report instead).

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Count reachable within a threshold** | Floyd-Warshall, then count `dist ≤ T` per node | 1334 |
| **Character conversion costs** | 26 × 26 matrix of conversion costs | 2976 Minimum Cost to Convert String I |
| **Prerequisite queries** | Transitive closure with booleans | 1462 Course Schedule IV |
| **Ratios** | `ratio[i][j] = ratio[i][k] × ratio[k][j]` | 399 Evaluate Division |
| **Close each node in turn** | All-pairs on subsets (small n) | 2959 |
| **Detect negative cycle** | `dist[i][i] < 0` | `has_negative_cycle` in §7 |
| **Minimax / maximin all pairs** | Replace `+` with `max` (or `min`) | Bottleneck paths |

## 7. Code template (Python)

```python
INF = float("inf")


# ---------- 1. Floyd-Warshall with path reconstruction ----------
def floyd_warshall(n, edges):
    """edges: (u, v, w), directed. Returns (dist, nxt)."""
    dist = [[INF] * n for _ in range(n)]
    nxt = [[None] * n for _ in range(n)]
    for i in range(n):
        dist[i][i] = 0
        nxt[i][i] = i
    for u, v, w in edges:
        if w < dist[u][v]:                  # keep the cheapest of parallel edges
            dist[u][v] = w
            nxt[u][v] = v
    for k in range(n):                      # k OUTERMOST
        dk = dist[k]
        for i in range(n):
            dik = dist[i][k]
            if dik == INF:
                continue                    # small speed-up
            di = dist[i]
            for j in range(n):
                if dik + dk[j] < di[j]:
                    di[j] = dik + dk[j]
                    nxt[i][j] = nxt[i][k]
    return dist, nxt


def get_path(nxt, i, j):
    if nxt[i][j] is None:
        return []
    path = [i]
    while i != j:
        i = nxt[i][j]
        path.append(i)
    return path


def has_negative_cycle(dist):
    return any(dist[i][i] < 0 for i in range(len(dist)))


# ---------- 2. City with the fewest neighbours within a threshold (LC 1334) ----------
def find_the_city(n, edges, distance_threshold):
    both_ways = [(u, v, w) for u, v, w in edges] + [(v, u, w) for u, v, w in edges]
    dist, _ = floyd_warshall(n, both_ways)
    best_city, best_count = -1, INF
    for i in range(n):
        count = sum(1 for j in range(n) if j != i and dist[i][j] <= distance_threshold)
        if count <= best_count:             # ties → the larger index wins
            best_city, best_count = i, count
    return best_city


# ---------- 3. Transitive closure (LC 1462 Course Schedule IV) ----------
def check_if_prerequisite(n, prerequisites, queries):
    reach = [[False] * n for _ in range(n)]
    for a, b in prerequisites:
        reach[a][b] = True
    for k in range(n):
        for i in range(n):
            if reach[i][k]:
                for j in range(n):
                    if reach[k][j]:
                        reach[i][j] = True
    return [reach[a][b] for a, b in queries]


# ---------- 4. 26-letter conversion costs (LC 2976) ----------
def minimum_cost(source, target, original, changed, cost):
    idx = lambda ch: ord(ch) - ord("a")
    edges = [(idx(a), idx(b), c) for a, b, c in zip(original, changed, cost)]
    dist, _ = floyd_warshall(26, edges)
    total = 0
    for s, t in zip(source, target):
        d = dist[idx(s)][idx(t)]
        if d == INF:
            return -1
        total += d
    return total


if __name__ == "__main__":
    edges = [(0, 1, 3), (0, 2, 8), (1, 2, 2), (2, 0, 5), (1, 3, 6), (2, 3, 1)]
    dist, nxt = floyd_warshall(4, edges)
    assert dist == [[0, 3, 5, 6], [7, 0, 2, 3], [5, 8, 0, 1], [INF, INF, INF, 0]]
    assert get_path(nxt, 0, 3) == [0, 1, 2, 3]
    assert get_path(nxt, 1, 0) == [1, 2, 0]
    assert get_path(nxt, 3, 0) == []
    assert not has_negative_cycle(dist)

    neg, _ = floyd_warshall(3, [(0, 1, 1), (1, 2, -3), (2, 0, 1)])
    assert has_negative_cycle(neg)

    assert find_the_city(4, [[0, 1, 3], [1, 2, 1], [1, 3, 4], [2, 3, 1]], 4) == 3
    assert find_the_city(5, [[0, 1, 2], [0, 4, 8], [1, 2, 3], [1, 4, 2], [2, 3, 1], [3, 4, 1]], 2) == 0

    assert check_if_prerequisite(3, [[1, 2], [1, 0], [2, 0]], [[1, 0], [1, 2]]) == [True, True]
    assert check_if_prerequisite(2, [[1, 0]], [[0, 1], [1, 0]]) == [False, True]

    assert minimum_cost("abcd", "acbe", ["a", "b", "c", "c", "e", "d"],
                        ["b", "c", "b", "e", "b", "e"], [2, 5, 5, 1, 2, 20]) == 28
    assert minimum_cost("abcd", "abce", ["a"], ["e"], [10000]) == -1
    print("all Floyd-Warshall examples passed")
```

## 8. Pitfalls & edge cases

- **Wrong loop order.** `k` must be the **outermost** loop. `for i: for j: for k:` gives wrong answers on many graphs, and it's the most common bug.
- **Forgetting `dist[i][i] = 0`.** Without it, paths via i break, and the negative-cycle check stops working.
- **Parallel edges.** If the input has two edges between the same pair, keep the **cheaper** one when initialising (2976 has this).
- **Undirected input.** Add both directions.
- **Overflow with a fake infinity.** In Python, `float("inf")` is safe. If you use a big integer like 10⁹, `INF + INF` can still compare wrongly in fixed-width languages. Skip the update when `dist[i][k]` is INF.
- **Negative cycles.** Distances involving them are meaningless (they keep shrinking). Check `dist[i][i] < 0` after the algorithm.
- **Using it for large n.** n = 1000 means 10⁹ iterations, far too slow in Python. Even n = 400 (6.4 × 10⁷) is slow-ish; the inner-row trick from the template helps.
- **Path reconstruction after a negative cycle** can loop forever. Check for negative cycles first.

## 9. Quick revision (cheat sheet)

```
Floyd-Warshall: ALL pairs, negatives OK (no negative cycles)
dist[i][i] = 0, dist[u][v] = w, else ∞
for k:              ← OUTER: "allowed stopover"
  for i:
    for j:
      dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])

O(V³) time · O(V²) space · good for V ≤ ~400
Negative cycle: dist[i][i] < 0
Path: nxt[i][j] = j initially; on improvement nxt[i][j] = nxt[i][k]
Closure: reach[i][j] |= reach[i][k] and reach[k][j]
Big sparse graph → Dijkstra from each node instead
```
