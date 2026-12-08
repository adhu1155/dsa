# 35 · Bipartite Check

> **Stage:** 06 Graphs · **Importance:** 🟢 Low · **Prerequisites:** BFS, DFS
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A graph is **bipartite** if you can split its nodes into **two groups** so that **every edge goes between the groups** and never inside one. Equivalently, you can **colour every node with 2 colours** so that no edge joins two nodes of the same colour.

```
Bipartite (even cycle):          NOT bipartite (odd cycle):
  R ─── B                              R
  │     │                             / \
  B ─── R                            B ─ ?    ← must differ from both R and B
```

**The key theorem:** a graph is bipartite **if and only if it has no odd-length cycle**. A triangle (3-cycle) is the smallest non-bipartite graph.

How to check: BFS or DFS, giving each node the **opposite colour** of the node it was reached from. If you ever find an edge whose endpoints have the **same** colour, the graph is not bipartite.

## 2. Real-life example (daily things)

**Splitting the class into two teams for a debate.** Some pairs of students are rivals and must be on **opposite** teams. Put Asha on Team Red. Her rivals go to Team Blue. Their rivals go back to Red, and so on. If you ever need someone on both teams at once, it's impossible.

**Three mutual enemies (the odd cycle).** Ravi, Sita and Kiran all dislike each other. Ravi → Red, Sita → Blue, Kiran must differ from both… but there are only two teams. A triangle of rivalries makes the split impossible. Any **odd** loop of rivalries fails the same way. An even loop (A–B–C–D–A) works fine: Red, Blue, Red, Blue.

**Seating at a wedding with two tables.** Guests who've had a fight must sit at different tables. It's a bipartite check on the "feud graph".

**A chessboard.** Every square connects to its neighbours, and those neighbours are always the other colour. A knight also always jumps to the opposite colour. A chessboard grid is the textbook bipartite graph.

**Job applicants and job openings.** "Who applied for which job" edges always go person → job, never person → person. Any "who matches with what" graph is naturally bipartite, which is the setting for matching algorithms.

## 3. How it works (internals)

```
color = {}                              ← uncoloured
for every node s:                       ← the graph may be disconnected
    if s uncoloured:
        color[s] = 0; BFS from s
        for each edge u — v:
            if v uncoloured:  color[v] = 1 - color[u]; enqueue v
            elif color[v] == color[u]:  return False   ← same colour on one edge
return True
```

**Trace** on the square `0–1, 1–2, 2–3, 3–0` (BFS from 0):

| Pop | Neighbours | Action |
|---|---|---|
| 0 (colour 0) | 1, 3 | colour both 1 |
| 1 (colour 1) | 0, 2 | 0 is colour 0 ✓, colour 2 → 0 |
| 3 (colour 1) | 2, 0 | 2 is 0 ✓, 0 is 0 ✓ |
| 2 (colour 0) | 1, 3 | both 1 ✓ |

Bipartite: groups {0, 2} and {1, 3}.

**Add the edge 0–2** (making two triangles, 0–1–2 and 0–2–3): popping 0 colours its neighbours 1, 3 and 2 all as colour 1. Popping 1 (colour 1), its neighbour 2 is **also** colour 1, so it's **not bipartite**. The triangle 0–1–2 is the odd cycle that caused it.

**Why odd cycles are the only obstacle.** Colours alternate along any path. Going around a cycle of length L flips the colour L times. You only get back to the starting colour if L is even. If there's no odd cycle, BFS colouring never contradicts itself (BFS levels: even levels = colour 0, odd levels = colour 1, and an edge within one level would close an odd cycle).

**Union-Find alternative.** For each node u, all of u's neighbours must be in the **same** group as each other (the opposite of u). Union all of u's neighbours together. If u ever ends up in the same set as one of its neighbours, it's not bipartite.

## 4. Operations & Complexity

| Method | Time | Space |
|---|---|---|
| BFS colouring | **O(V + E)** | O(V) |
| DFS colouring | O(V + E) | O(V) (recursion depth) |
| Union-Find | O(E · α(V)) | O(V) |
| Grid / implicit graph | O(cells) | O(cells) |

| Related question | Answer |
|---|---|
| Is every tree bipartite? | ✅ Yes, trees have no cycles at all |
| Is every even cycle bipartite? | ✅ Yes |
| Is a 3-colouring check easy too? | ❌ No, 3-colouring is NP-complete. 2 colours is the special easy case |
| Is a grid graph bipartite? | ✅ Yes, colour by `(r + c) % 2` |

## 5. When to use / When not to

✅ **Use a bipartite check when:**
- The problem says **two groups / two teams / two sets**, with pairs that must be **separated** (dislikes, conflicts).
- You need to know whether the graph has an **odd cycle**.
- It's a precondition for something else: matching problems, or "divide nodes into groups where adjacent groups differ by 1" (2493).
- You're asked whether something can be **2-coloured**.

❌ **Don't use it when:**
- There are **more than 2** groups or colours. For 3+ colours there's no efficient general algorithm. (Special cases, like 1042 with max degree 3 and 4 colours, are solved greedily.)
- The constraint is "must be **together**" rather than "must be apart". That's plain Union-Find / components.
- The graph is directed. Bipartiteness is about the underlying undirected graph; ignore directions.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Adjacency-list input** | BFS/DFS 2-colouring, loop over all components | 785 Is Graph Bipartite? |
| **Build the graph from dislikes** | Edges = "must be apart" | 886 Possible Bipartition |
| **Greedy colouring, limited degree** | Each node picks a colour none of its neighbours uses | 1042 Flower Planting With No Adjacent |
| **Bipartite + BFS depth** | Per component: check bipartite, then the max BFS levels from any start | 2493 |
| **Union-Find colouring** | Union all neighbours of u. Conflict if u is joined with a neighbour | 785 (alt) |
| **Grid parity** | `(r + c) % 2` gives the two colours | Chessboard-style problems |

## 7. Code template (Python)

```python
from collections import deque


# ---------- 1. BFS 2-colouring (LC 785 input: adjacency list) ----------
def is_bipartite(graph):
    n = len(graph)
    color = [-1] * n                        # -1 = uncoloured
    for s in range(n):                      # handle every component
        if color[s] != -1:
            continue
        color[s] = 0
        queue = deque([s])
        while queue:
            u = queue.popleft()
            for v in graph[u]:
                if color[v] == -1:
                    color[v] = 1 - color[u]
                    queue.append(v)
                elif color[v] == color[u]:
                    return False            # an edge inside one group
    return True


# ---------- 2. Return the two groups (or None) ----------
def two_groups(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    color = [-1] * n
    for s in range(n):
        if color[s] != -1:
            continue
        color[s] = 0
        stack = [s]                          # DFS works just as well
        while stack:
            u = stack.pop()
            for v in graph[u]:
                if color[v] == -1:
                    color[v] = 1 - color[u]
                    stack.append(v)
                elif color[v] == color[u]:
                    return None
    return ([i for i in range(n) if color[i] == 0],
            [i for i in range(n) if color[i] == 1])


# ---------- 3. Possible Bipartition (LC 886): 1-indexed dislikes ----------
def possible_bipartition(n, dislikes):
    return two_groups(n, [(a - 1, b - 1) for a, b in dislikes]) is not None


# ---------- 4. Union-Find version ----------
def is_bipartite_dsu(graph):
    parent = list(range(len(graph)))

    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    for u, nbrs in enumerate(graph):
        for v in nbrs:
            if find(u) == find(v):
                return False                 # u and its neighbour in one group
            parent[find(v)] = find(nbrs[0])  # all of u's neighbours → one group
    return True


# ---------- 5. Greedy colouring with 4 colours (LC 1042) ----------
def garden_no_adj(n, paths):
    graph = [[] for _ in range(n)]
    for a, b in paths:
        graph[a - 1].append(b - 1)
        graph[b - 1].append(a - 1)
    colour = [0] * n
    for g in range(n):
        used = {colour[nb] for nb in graph[g]}
        colour[g] = next(c for c in (1, 2, 3, 4) if c not in used)   # degree ≤ 3 → always one free
    return colour


if __name__ == "__main__":
    square = [[1, 3], [0, 2], [1, 3], [0, 2]]
    assert is_bipartite(square) is True
    assert is_bipartite_dsu(square) is True
    two_triangles = [[1, 2, 3], [0, 2], [0, 1, 3], [0, 2]]
    assert is_bipartite(two_triangles) is False
    assert is_bipartite_dsu(two_triangles) is False
    assert is_bipartite([[], [2], [1], []]) is True          # disconnected + isolated

    assert two_groups(4, [(0, 1), (1, 2), (2, 3), (3, 0)]) == ([0, 2], [1, 3])
    assert two_groups(3, [(0, 1), (1, 2), (2, 0)]) is None

    assert possible_bipartition(4, [[1, 2], [1, 3], [2, 4]]) is True
    assert possible_bipartition(3, [[1, 2], [1, 3], [2, 3]]) is False

    res = garden_no_adj(4, [[1, 2], [2, 3], [3, 4], [4, 1], [1, 3], [2, 4]])
    pairs = [[1, 2], [2, 3], [3, 4], [4, 1], [1, 3], [2, 4]]
    assert all(res[a - 1] != res[b - 1] for a, b in pairs)
    print("all bipartite check examples passed")
```

## 8. Pitfalls & edge cases

- **Disconnected graphs.** Checking only the component of node 0 misses conflicts elsewhere. Loop over every node and start a new BFS from each uncoloured one.
- **Isolated nodes** are fine. Any colour works.
- **Self-loops** (`u — u`) make a graph **not** bipartite: the edge joins a node to its own colour.
- **Colouring on pop instead of on push** can let a node be coloured twice with different values. Colour when you first discover it.
- **1-indexed input** (886 dislikes use 1..n). Size arrays as `n + 1`, or shift.
- **Directed input.** Treat each edge as undirected. "a dislikes b" means they're apart either way.
- **Assuming 3-colouring is similar.** It isn't. Only 2-colouring has an O(V + E) algorithm. 1042 works only because every node has degree ≤ 3 and there are 4 colours available.
- **Union-Find version.** Union u's **neighbours with each other**, never u with its neighbours.

## 9. Quick revision (cheat sheet)

```
Bipartite ⇔ 2-colourable ⇔ NO ODD CYCLE
Trees, even cycles, grids ((r+c)%2) are bipartite. Triangles are not.

color = [-1]*n
for s in range(n): if uncoloured → color[s]=0, BFS/DFS:
    uncoloured nbr → color = 1 - color[u]
    same colour nbr → NOT bipartite
O(V + E)

Union-Find alt: union all neighbours of u together; conflict if find(u) == find(v)
3+ colours → hard in general (NP-complete); greedy only with special structure
```
