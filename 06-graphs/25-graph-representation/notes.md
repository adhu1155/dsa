# 25 · Graph Representation (Adjacency List / Matrix)

> **Stage:** 06 Graphs · **Importance:** 🔴 Critical · **Prerequisites:** Arrays, Hash Maps
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **graph** is a set of **vertices** (nodes) connected by **edges** (links). It's the most general way to model **relationships**: trees and linked lists are just special kinds of graphs.

```
Undirected:        Directed:           Weighted (directed):
  A — B              A → B               A —5→ B
  |   |              ↑   ↓               |       |
  C — D              C ← D               2       1
                                         ↓       ↓
                                         C ←3— D
```

| Term | Meaning |
|---|---|
| **Vertex / node** | An entity: a person, city, web page, task |
| **Edge** | A relationship between two vertices |
| **Directed / undirected** | Edges point one way (A → B) or go both ways (A — B) |
| **Weighted** | Each edge has a cost, distance or capacity |
| **Degree** | The number of edges at a vertex. Directed graphs have **in-degree** and **out-degree** |
| **Path / cycle** | A sequence of connected vertices. A cycle starts and ends at the same vertex |
| **Connected** | (Undirected) every vertex can reach every other vertex |
| **DAG** | **D**irected **A**cyclic **G**raph: directed with no cycles (task dependencies) |
| **Sparse / dense** | Few edges (E ≈ V) vs many edges (E ≈ V²) |
| **Self-loop / multi-edge** | An edge from a vertex to itself / several edges between the same pair |
| **Implicit graph** | Not given as edges. Neighbours are *computed* (grid cells, puzzle states, words that differ by one letter) |

Before running any graph algorithm, you must **store** the graph. The three standard representations are the **adjacency list**, the **adjacency matrix** and the **edge list**.

## 2. Real-life example (daily things)

### 🗺️ A city road map

- **Intersections** are vertices and **roads** are edges.
- **One-way streets** make it a **directed** graph.
- Writing the **distance or travel time** on each road makes it **weighted**.
- "Can I drive from the station to the hospital?" is a **path** question. "What's the fastest route?" is a **shortest path** question (topic 31).

### 📒 Everyone's own contact diary (adjacency list)

Every person keeps a small diary listing **only the people they know**. To find Riya's friends, open Riya's diary. It's short and quick to read, and it doesn't waste pages on the thousands of people she doesn't know. That's an **adjacency list**, the usual choice.

### 📊 The distance chart in a road atlas (adjacency matrix)

Old road atlases have a big **table**: cities along the top and down the side, and the distance where a row meets a column. Checking "Mumbai to Pune?" is instant: look at one cell. But the table has a cell for **every pair**, even cities with no direct road. That's an **adjacency matrix**: O(1) lookups, but O(V²) space.

### ✈️ The airport departures board (edge list)

The board just lists every flight: "Delhi → Mumbai, 2h", "Mumbai → Goa, 1h", … It doesn't group flights by city. It's simply **a list of edges**. That works well when you want to process all the edges, for example sorted by cost (Kruskal, topic 34).

### 💸 Who owes money to whom

"Asha owes Ben ₹500" is a **directed, weighted** edge, Asha → Ben with weight 500. Friend groups at a wedding, where knowing someone works both ways, form an **undirected** graph.

## 3. How it works (internals)

Example: an undirected graph with edges `0—1, 0—2, 1—2, 2—3`.

### Adjacency list

```python
graph = {
    0: [1, 2],
    1: [0, 2],
    2: [0, 1, 3],
    3: [2],
}
# or a list of lists when the nodes are 0..n-1:  graph = [[1, 2], [0, 2], [0, 1, 3], [2]]
```

- Space **O(V + E)**. An undirected edge appears **twice**.
- Iterating over a vertex's neighbours is **O(degree)**, which is what traversals need.
- Checking "is there an edge u–v?" is O(degree), or O(1) if the neighbours are stored in a `set`.
- Weighted: store pairs, `graph[u].append((v, w))`.

### Adjacency matrix

```
     0  1  2  3
0  [ 0, 1, 1, 0 ]
1  [ 1, 0, 1, 0 ]
2  [ 1, 1, 0, 1 ]
3  [ 0, 0, 1, 0 ]
```

- Space **O(V²)**, even when there are few edges.
- Edge check: **O(1)**. Listing neighbours: **O(V)** (scan the row).
- Weighted: store the weight, using `inf` or `None` for no edge.
- Symmetric for undirected graphs.

### Edge list

```python
edges = [(0, 1), (0, 2), (1, 2), (2, 3)]          # weighted: (u, v, w)
```

- Space **O(E)**. Neighbour lookups are slow (O(E)), but it's ideal for **sorting edges** (Kruskal) or **relaxing all edges** (Bellman-Ford).
- Most problems **give** you an edge list, and you convert it to an adjacency list first.

### Grids as graphs

A 2D grid is an **implicit graph**. Each cell `(r, c)` is a vertex, and its neighbours are the cells up, down, left and right (sometimes diagonals too) that are inside the grid and passable.

```python
DIRS = [(1, 0), (-1, 0), (0, 1), (0, -1)]

def open_neighbors(grid, r, c):
    rows, cols = len(grid), len(grid[0])
    for dr, dc in DIRS:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] != "#":
            yield nr, nc            # (nr, nc) is a neighbour
```

You never build an adjacency list for a grid. You compute the neighbours on the fly.

### State graphs (implicit)

Sometimes vertices are **states**: a lock combination "0000", a word in Word Ladder, `(position, keys_collected)`. The edges are the **moves** between states. You generate them on demand, and BFS or Dijkstra treat them like any other graph.

## 4. Operations & Complexity

| Operation | Adjacency list | Adjacency matrix | Edge list |
|---|---|---|---|
| Space | **O(V + E)** | O(V²) | O(E) |
| Add an edge | O(1) | O(1) | O(1) |
| Remove an edge | O(degree) (O(1) with sets) | O(1) | O(E) |
| Check whether edge u–v exists | O(degree) (O(1) with sets) | **O(1)** | O(E) |
| Iterate over the neighbours of u | **O(degree(u))** | O(V) | O(E) |
| Iterate over all edges | O(V + E) | O(V²) | **O(E)** |
| BFS / DFS over the whole graph | **O(V + E)** | O(V²) | Convert first |

**Rule of thumb:** use an **adjacency list** by default (most real graphs are sparse). Use a **matrix** for dense graphs, small V (≤ ~1000), or algorithms built on it (Floyd-Warshall, topic 33). Use an **edge list** for edge-centric algorithms (Kruskal, Bellman-Ford).

## 5. When to use / When not to

**Model a problem as a graph when you see:**
- **Connections or relationships**: friends, roads, flights, links, network cables.
- **Dependencies / prerequisites**: courses, build steps, recipes → a directed graph (DAG).
- A **grid or maze**, where cells are nodes and moves are edges.
- **"Transform A into B with minimum steps"**, where states are nodes (Word Ladder, Open the Lock).
- **Equivalences** (a == b, b == c) → union-find or connected components.

**Which representation:**
| Situation | Choice |
|---|---|
| Typical sparse graph, traversals | Adjacency list (`defaultdict(list)` or a list of lists) |
| Need fast "is there an edge?" | Adjacency set, or a matrix |
| Dense graph or small V, all-pairs algorithms | Matrix |
| Sort or scan the edges | Edge list |
| Grid | Compute the neighbours on the fly |

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Edge list → adjacency list** | Loop over the edges and append both directions for undirected graphs | Find if Path Exists in Graph |
| **Degree counting** | in-degree / out-degree arrays, no traversal needed | Find the Town Judge, Find Center of Star Graph, Destination City |
| **In-degree 0 = source** | Nodes nobody points to must be starting points | Minimum Number of Vertices to Reach All Nodes |
| **Degree + adjacency set** | Combine degrees with an O(1) edge check | Maximal Network Rank |
| **Greedy on degree** | Give high values to high-degree nodes | Maximum Total Importance of Roads |
| **Grid as a graph** | Count shared edges / neighbours | Island Perimeter |
| **Implicit state graph** | Generate neighbours on demand | Word Ladder, Open the Lock (topic 26) |

## 7. Code template (Python)

```python
from collections import defaultdict


# ---------- Edge list → adjacency list ----------
def build_adj_list(n, edges, directed=False):
    adj = [[] for _ in range(n)]
    for u, v in edges:
        adj[u].append(v)
        if not directed:
            adj[v].append(u)
    return adj


def build_weighted(edges, directed=True):
    adj = defaultdict(list)                  # works with any hashable node labels
    for u, v, w in edges:
        adj[u].append((v, w))
        if not directed:
            adj[v].append((u, w))
    return adj


# ---------- Adjacency matrix ----------
def build_matrix(n, edges, directed=False):
    m = [[0] * n for _ in range(n)]
    for u, v in edges:
        m[u][v] = 1
        if not directed:
            m[v][u] = 1
    return m


def matrix_to_list(m):
    return [[v for v, has_edge in enumerate(row) if has_edge] for row in m]


# ---------- Degrees ----------
def degrees(n, edges):
    indeg, outdeg = [0] * n, [0] * n
    for u, v in edges:
        outdeg[u] += 1
        indeg[v] += 1
    return indeg, outdeg


def find_judge(n, trust):
    """The judge (1..n) trusts nobody and is trusted by everyone else."""
    score = [0] * (n + 1)
    for a, b in trust:
        score[a] -= 1
        score[b] += 1
    for person in range(1, n + 1):
        if score[person] == n - 1:
            return person
    return -1


def maximal_network_rank(n, roads):
    adj = [set() for _ in range(n)]
    for a, b in roads:
        adj[a].add(b); adj[b].add(a)
    best = 0
    for a in range(n):
        for b in range(a + 1, n):
            best = max(best, len(adj[a]) + len(adj[b]) - (b in adj[a]))   # a shared road counts once
    return best


# ---------- Grid neighbours (implicit graph) ----------
DIRS = [(1, 0), (-1, 0), (0, 1), (0, -1)]


def neighbors(grid, r, c):
    rows, cols = len(grid), len(grid[0])
    for dr, dc in DIRS:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols:
            yield nr, nc


def island_perimeter(grid):
    perim = 0
    for r, row in enumerate(grid):
        for c, cell in enumerate(row):
            if cell == 1:
                perim += 4
                perim -= sum(grid[nr][nc] == 1 for nr, nc in neighbors(grid, r, c))
    return perim


# ---------- State graph (implicit): neighbours of a lock combination ----------
def lock_neighbors(state):
    for i in range(len(state)):
        d = int(state[i])
        for step in (1, -1):
            yield state[:i] + str((d + step) % 10) + state[i + 1:]


if __name__ == "__main__":
    edges = [(0, 1), (0, 2), (1, 2), (2, 3)]
    adj = build_adj_list(4, edges)
    assert adj == [[1, 2], [0, 2], [0, 1, 3], [2]]
    m = build_matrix(4, edges)
    assert m[2][3] == m[3][2] == 1 and m[0][3] == 0
    assert matrix_to_list(m) == adj

    w = build_weighted([("A", "B", 5), ("B", "D", 1), ("D", "C", 3), ("A", "C", 2)])
    assert w["A"] == [("B", 5), ("C", 2)] and w["Z"] == []

    indeg, outdeg = degrees(4, [(0, 1), (0, 2), (1, 2), (2, 3)])
    assert indeg == [0, 1, 2, 1] and outdeg == [2, 1, 1, 0]
    assert find_judge(3, [[1, 3], [2, 3]]) == 3 and find_judge(3, [[1, 3], [2, 3], [3, 1]]) == -1
    assert maximal_network_rank(4, [[0, 1], [0, 3], [1, 2], [1, 3]]) == 4

    assert sorted(neighbors([[0] * 3] * 3, 0, 0)) == [(0, 1), (1, 0)]
    assert island_perimeter([[0, 1, 0, 0], [1, 1, 1, 0], [0, 1, 0, 0], [1, 1, 0, 0]]) == 16
    assert sorted(lock_neighbors("09"))[:2] == ["00", "08"] and len(list(lock_neighbors("0000"))) == 8
    print("all graph representation examples passed")
```

## 8. Pitfalls & edge cases

- **Undirected edges must be added both ways.** Forgetting `adj[v].append(u)` silently breaks traversals.
- **1-indexed vs 0-indexed nodes.** Many problems label nodes `1..n`. Allocate `n + 1` slots, or subtract 1.
- **Isolated vertices** (no edges) don't appear in an edge list. With `defaultdict`, they're missing from the keys too. Loop over `range(n)`, not over `adj`.
- **The `[[0] * n] * n` trap** creates n references to **one** row. Use a list comprehension.
- **Duplicate edges / self-loops** inflate degrees and can confuse cycle detection. Check whether the problem allows them.
- **Matrix memory:** V = 10⁵ means 10¹⁰ cells, which is impossible. Use a list for large sparse graphs.
- **Grid bounds:** always check `0 <= nr < rows and 0 <= nc < cols` **before** indexing. Negative indices wrap around silently in Python.
- **Grid coordinates as `(r, c)`, not `(x, y)`.** Mixing them up transposes the grid.
- **Mutable defaults:** `defaultdict(list)` creates an entry when you merely *read* a missing key. Use `adj.get(u, [])` to avoid that.

## 9. Quick revision (cheat sheet)

- Graph = vertices + edges. Directed or undirected, weighted or not, sparse or dense, DAG, implicit.
- **Adjacency list:** O(V + E) space, O(deg) neighbours. **The default.**
- **Adjacency matrix:** O(V²) space, O(1) edge check. Dense or small graphs, Floyd-Warshall.
- **Edge list:** O(E). Sorting or relaxing all edges (Kruskal, Bellman-Ford).
- Undirected → add **both directions**. Weighted → store `(v, w)`.
- Grids and state spaces are **implicit graphs**: compute neighbours on the fly.
- Degree arrays alone solve many "easy graph" problems (judge, star centre, sources).
- Traversals on an adjacency list are **O(V + E)**.
