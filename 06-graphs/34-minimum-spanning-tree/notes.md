# 34 · Minimum Spanning Tree (Kruskal, Prim)

> **Stage:** 06 Graphs · **Importance:** 🟡 Medium · **Prerequisites:** Union-Find, Heaps, Greedy (concept)
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

Given a **connected, undirected, weighted** graph, a **spanning tree** is a subset of edges that connects **all V nodes** with **no cycles**. It always has exactly **V − 1 edges**. A **minimum spanning tree (MST)** is the spanning tree with the **smallest total weight**.

```
Graph:                       MST (total = 1 + 2 + 3 = 6):
   A ──4── B                    A       B
   │ \     │                    │ \     │
   1   3   2                    1   3   2
   │     \ │                    │     \ │
   C ──5── D                    C       D
```

Two classic greedy algorithms:
- **Kruskal:** sort all edges by weight. Take each edge unless it would create a cycle (checked with **Union-Find**).
- **Prim:** grow one tree from any start node. Always add the **cheapest edge leaving the tree** (found with a **min-heap**).

Both are correct because of the **cut property**: for any split of the nodes into two groups, the cheapest edge crossing the split belongs to some MST.

## 2. Real-life example (daily things)

**Connecting villages with power lines.** The electricity board must connect 6 villages. Laying a cable between any two villages has a known cost. They don't need every pair directly connected, just every village reachable. They also don't want loops, since a loop is wasted cable. The cheapest such network is the MST.

- **Kruskal's way (the planner with a price list):** sort every possible cable from cheapest to most expensive. Go down the list: "Village A–C, ₹1 lakh: they're not connected yet, lay it. A–D ₹3 lakh: lay it. C–D ₹5 lakh: C and D are already connected through A, skip." Stop after 5 cables.
- **Prim's way (the crew that keeps extending):** start at the power station. Look at every cable from the connected villages to an unconnected one, lay the cheapest, and repeat. The network grows like a vine from one root.

**Laying water pipes in a new housing society**, or **cable TV wiring in an apartment block**: the same problem with different names. "Connect everyone, minimise total length, no redundancy."

**Clustering photos.** Build an MST over photos, using "how different they look" as the weight. Remove the k − 1 most expensive MST edges and the photos fall into k natural clusters. MSTs show up in machine learning too.

## 3. How it works (internals)

### Kruskal

```
sort edges by weight
dsu = DSU(V)
for (w, u, v) in sorted edges:
    if dsu.union(u, v):          ← different components → no cycle
        mst.append((u, v, w))
        if len(mst) == V - 1: break
```

**Trace** on the graph above, edges sorted: A–C 1, B–D 2, A–D 3, A–B 4, C–D 5

| Edge | Components before | Action |
|---|---|---|
| A–C 1 | {A} {B} {C} {D} | ✅ take → {A, C} |
| B–D 2 | {A, C} {B} {D} | ✅ take → {B, D} |
| A–D 3 | {A, C} {B, D} | ✅ take → {A, B, C, D}. Now 3 = V − 1 edges, stop |
| A–B 4 | – | (would form a cycle) |
| C–D 5 | – | (would form a cycle) |

Total: 1 + 2 + 3 = **6**.

### Prim (with a heap, lazy version)

```
in_tree = {start}; heap = all edges from start
while heap and tree not complete:
    w, v = heappop(heap)
    if v in in_tree: continue     ← stale: v was already added more cheaply
    add v, total += w
    push every edge from v to a node not in the tree
```

**Trace** from A: heap {(1, C), (3, D), (4, B)} → take C (1). Push C–D 5. → take D (3). Push D–B 2. → heap {(2, B), (4, B), (5, D)} → take B (2). Done. Total 6.

### Why greedy works: the cut property

Split the nodes into any two groups S and V − S. Let e be the cheapest edge crossing between them. Suppose some MST T doesn't use e. Adding e to T creates a cycle, and that cycle must cross the split somewhere else, through some edge f with `w(f) ≥ w(e)`. Swapping f for e gives a spanning tree that's no more expensive. So some MST contains e.
- Kruskal's edge is the cheapest across the cut "its component vs everything else".
- Prim's edge is the cheapest across the cut "tree vs non-tree".

**Cycle property** (the mirror image): the heaviest edge on any cycle is never needed in an MST, unless there's a tie.

**Uniqueness.** If all edge weights are distinct, the MST is unique.

### Dense graphs: O(V²) Prim

When E ≈ V² (for example, every pair of points is connected, as in 1584), skip the heap. Keep `min_cost[v]` = the cheapest edge from the tree to v, and scan the array each step to pick the minimum. O(V²) beats O(E log V) = O(V² log V).

## 4. Operations & Complexity

| Algorithm | Time | Space | Best for |
|---|---|---|---|
| **Kruskal** | O(E log E) (sorting dominates) | O(V + E) | Sparse graphs, edge list input |
| **Prim + binary heap** | O(E log V) | O(V + E) | Sparse/medium, adjacency list |
| **Prim, array (no heap)** | **O(V²)** | O(V) | **Dense** / complete graphs (points) |
| Check that a graph is connected | Kruskal ends with fewer than V − 1 edges | | |

## 5. When to use / When not to

✅ **Use MST when:**
- "Connect all nodes at minimum total cost", with any route allowed and no particular source.
- Network design: cables, roads, pipes, wiring.
- **Minimax / bottleneck paths**: in an MST, the path between two nodes minimises the **largest** edge on the path. That's why Kruskal + DSU also solves 1631 and 778.
- Clustering: remove the largest MST edges.
- Problems about which edges are **critical** (in every MST) or **pseudo-critical** (in some MST): 1489.

❌ **Don't use MST when:**
- You need the **shortest path between two nodes**. The MST minimises *total* weight, not individual paths. A → B in the MST can be much longer than the direct shortest path. Use Dijkstra.
- The graph is **directed**. MST is for undirected graphs (the directed version is the much harder "arborescence" problem).
- The graph is **disconnected**: there's no spanning tree (you get a minimum spanning *forest*).

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Classic MST on points** | Complete graph, Manhattan distance, O(V²) Prim | 1584 Min Cost to Connect All Points |
| **Virtual node** | A "well" or "power station" node with edges to every house | 1168 (premium), Exercise M2 |
| **Critical / pseudo-critical edges** | Re-run Kruskal excluding / forcing each edge | 1489 |
| **Offline queries by threshold** | Sort edges and queries by limit, union as you go | 1697 |
| **Minimax path via Kruskal** | Add edges in order until source and target connect | 1631, 778 |
| **Keep graph traversable** | Kruskal-style shared edges first | 1579 (topic 30) |
| **Check connectivity** | `edges_used == V - 1`, otherwise impossible | Most MST problems |

## 7. Code template (Python)

```python
import heapq


class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]   # path halving
            x = self.parent[x]
        return x

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        if self.size[ra] < self.size[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra
        self.size[ra] += self.size[rb]
        return True


# ---------- 1. Kruskal ----------
def kruskal(n, edges):
    """edges: (u, v, w), undirected. Returns (total, mst_edges), or (-1, []) if disconnected."""
    dsu = DSU(n)
    total, mst = 0, []
    for u, v, w in sorted(edges, key=lambda e: e[2]):
        if dsu.union(u, v):
            total += w
            mst.append((u, v, w))
            if len(mst) == n - 1:
                break
    return (total, mst) if len(mst) == n - 1 else (-1, [])


# ---------- 2. Prim with a heap (lazy) ----------
def prim(n, edges, start=0):
    graph = [[] for _ in range(n)]
    for u, v, w in edges:
        graph[u].append((w, v))
        graph[v].append((w, u))
    in_tree = [False] * n
    heap = [(0, start)]
    total, added = 0, 0
    while heap and added < n:
        w, u = heapq.heappop(heap)
        if in_tree[u]:
            continue                        # already joined via a cheaper edge
        in_tree[u] = True
        total += w
        added += 1
        for w2, v in graph[u]:
            if not in_tree[v]:
                heapq.heappush(heap, (w2, v))
    return total if added == n else -1


# ---------- 3. Dense Prim O(V²): Min Cost to Connect All Points (LC 1584) ----------
def min_cost_connect_points(points):
    n = len(points)
    INF = float("inf")
    min_cost = [INF] * n                   # cheapest edge from the tree to each node
    min_cost[0] = 0
    in_tree = [False] * n
    total = 0
    for _ in range(n):
        u = -1
        for i in range(n):                 # pick the cheapest node not in the tree
            if not in_tree[i] and (u == -1 or min_cost[i] < min_cost[u]):
                u = i
        in_tree[u] = True
        total += min_cost[u]
        ux, uy = points[u]
        for v in range(n):                 # update costs through u
            if not in_tree[v]:
                d = abs(ux - points[v][0]) + abs(uy - points[v][1])
                if d < min_cost[v]:
                    min_cost[v] = d
    return total


# ---------- 4. Virtual node: wells + pipes ----------
def min_cost_water(n, wells, pipes):
    """Houses 1..n. wells[i] = cost to dig a well at house i+1. pipes: (a, b, cost)."""
    edges = [(0, i + 1, c) for i, c in enumerate(wells)]   # node 0 = "the water source"
    edges += [(a, b, c) for a, b, c in pipes]
    total, _ = kruskal(n + 1, edges)
    return total


# ---------- 5. Offline threshold queries (LC 1697) ----------
def distance_limited_paths_exist(n, edge_list, queries):
    edge_list = sorted(edge_list, key=lambda e: e[2])
    order = sorted(range(len(queries)), key=lambda i: queries[i][2])
    dsu = DSU(n)
    ans = [False] * len(queries)
    e = 0
    for qi in order:
        p, q, limit = queries[qi]
        while e < len(edge_list) and edge_list[e][2] < limit:   # strictly less than
            dsu.union(edge_list[e][0], edge_list[e][1])
            e += 1
        ans[qi] = dsu.find(p) == dsu.find(q)
    return ans


if __name__ == "__main__":
    A, B, C, D = range(4)
    g = [(A, B, 4), (A, C, 1), (A, D, 3), (B, D, 2), (C, D, 5)]
    total, mst = kruskal(4, g)
    assert total == 6 and sorted(w for _, _, w in mst) == [1, 2, 3]
    assert prim(4, g) == 6
    assert kruskal(4, [(0, 1, 1), (2, 3, 1)]) == (-1, [])
    assert prim(4, [(0, 1, 1), (2, 3, 1)]) == -1

    assert min_cost_connect_points([[0, 0], [2, 2], [3, 10], [5, 2], [7, 0]]) == 20
    assert min_cost_connect_points([[3, 12], [-2, 5], [-4, 1]]) == 18
    assert min_cost_connect_points([[0, 0]]) == 0

    assert min_cost_water(3, [1, 2, 2], [(1, 2, 1), (2, 3, 1)]) == 3

    assert distance_limited_paths_exist(
        3, [[0, 1, 2], [1, 2, 4], [2, 0, 8], [1, 0, 16]], [[0, 1, 2], [0, 2, 5]]) == [False, True]
    print("all MST examples passed")
```

## 8. Pitfalls & edge cases

- **Disconnected graph.** There's no spanning tree. Check that you ended with exactly V − 1 edges (Kruskal) or V nodes (Prim), and return -1 otherwise.
- **Using MST for shortest paths.** The MST minimises the **sum of all edges**, not the distance between two particular nodes. The classic counterexample is a triangle with weights 2, 2, 3: the MST drops the 3-edge, so that pair's MST path costs 4 instead of 3.
- **Directed graphs.** Kruskal and Prim assume undirected edges.
- **Prim: marking in-tree on push instead of on pop.** That locks a node in via the first edge seen, not the cheapest one. Mark when **popped**, exactly as in Dijkstra.
- **Prim vs Dijkstra confusion.** Prim pushes the **edge weight** `w`. Dijkstra pushes **`dist[u] + w`**. Mixing them up produces a shortest-path tree, not an MST.
- **Complete graphs with Kruskal.** Building and sorting all n² edges is O(n² log n) and memory-heavy. The O(n²) array Prim is better (1584).
- **Ties.** With equal weights there can be several MSTs, all with the same total. Don't assert one particular edge set.
- **Self-loops** are never in an MST: union returns False.
- **Strict vs non-strict limits** in threshold queries (1697 uses **strictly less** than the limit).

## 9. Quick revision (cheat sheet)

```
MST: connect all V nodes, V-1 edges, no cycles, minimum total weight (undirected)
Cut property: cheapest edge across ANY cut is in some MST → greedy works

Kruskal: sort edges, DSU union, skip if same component
         O(E log E) · great for edge lists / sparse graphs
Prim:    grow from one node, min-heap of (w, v), skip if already in the tree
         O(E log V) · dense: array min_cost[] scan, O(V²), e.g. 1584 points
Disconnected → fewer than V-1 edges → return -1
MST path between two nodes = minimax (smallest possible max edge), NOT shortest
Virtual node trick: "build here OR connect" → extra node 0 with build costs
```
