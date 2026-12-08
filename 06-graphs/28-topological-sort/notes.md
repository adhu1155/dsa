# 28 · Topological Sort

> **Stage:** 06 Graphs · **Importance:** 🟠 High · **Prerequisites:** BFS, DFS
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **topological order** of a directed graph lists every node so that **every edge `u → v` has u before v**. If `u → v` means "u must happen before v", a topological order is a valid schedule.

```
  socks → shoes          One valid order:
  pants → shoes          underwear, socks, pants, shirt, belt, tie, shoes, jacket
  pants → belt
  shirt → belt           Another valid order:
  shirt → tie            shirt, tie, underwear, pants, belt, socks, shoes, jacket
  tie → jacket
  belt → jacket          (many orders can be valid)
  underwear → pants
```

**It exists only for DAGs** (directed acyclic graphs). If there's a cycle `a → b → c → a`, none of them can go first. So topological sort doubles as a **cycle detector** for directed graphs.

There are two standard algorithms:
- **Kahn's algorithm (BFS):** repeatedly take a node with **in-degree 0** (nothing left that it waits for).
- **DFS post-order:** a node finishes only after everything it points to has finished. **Reverse** the finish order.

## 2. Real-life example (daily things)

**Getting dressed.** You must put on socks before shoes, and a shirt before a tie. Underwear and a shirt have no prerequisites, so either can go first. Any order that never puts shoes before socks works.

**College course prerequisites.** "Data Structures needs Programming 101. Algorithms needs Data Structures and Discrete Maths." Each semester you can take any course whose prerequisites you've all passed. That's exactly Kahn's algorithm: in-degree 0 = "all prerequisites done". If two courses require each other, you can never graduate (a cycle).

**Following a recipe.** Boil the water before adding pasta. Chop onions before frying them. Make the sauce and the pasta in any order, but both before plating. A kitchen schedule is a topological order of the recipe's steps.

**Building a house.** Foundation → walls → roof. Walls → wiring → plastering → painting. Plumbing can happen alongside wiring. The **longest chain** of dependent steps decides the minimum number of days. That's "DP on a DAG", the idea behind project planning (Parallel Courses III).

## 3. How it works (internals)

### Kahn's algorithm (BFS on in-degrees)

```
1. Compute indegree[v] for every node.
2. Queue every node with indegree 0.
3. Pop u, append it to the order. For each u → v: indegree[v] -= 1.
   If indegree[v] hits 0, push v.
4. If the order has fewer than V nodes → there's a cycle.
```

**Trace** on `0 → 1, 0 → 2, 1 → 3, 2 → 3`:

| Step | Pop | In-degree updates | Queue | Order |
|---|---|---|---|---|
| init | – | in = [0, 1, 1, 2] | [0] | [] |
| 1 | 0 | 1: 1→0 ✓, 2: 1→0 ✓ | [1, 2] | [0] |
| 2 | 1 | 3: 2→1 | [2] | [0, 1] |
| 3 | 2 | 3: 1→0 ✓ | [3] | [0, 1, 2] |
| 4 | 3 | – | [] | [0, 1, 2, 3] |

**Why it detects cycles.** Nodes on a cycle each wait for another node on the cycle, so their in-degree never reaches 0. They never get popped, and the order comes out short.

### DFS post-order

When `dfs(u)` finishes, every node reachable from u has already finished, so u must come **before** all of them. Collecting nodes at finish time gives a reversed topological order.

For cycle detection, use **3 colours**: white (unvisited), grey (on the current recursion stack), black (finished). Reaching a **grey** node means a back edge, which means a cycle. (More in topic 29.)

### Which one to pick

| | Kahn's (BFS) | DFS |
|---|---|---|
| Cycle detection | `len(order) < V` | Grey node found |
| Order by "layers" (semesters) | ✅ Natural: process level by level | ❌ |
| Lexicographically smallest order | ✅ Swap the queue for a min-heap | ❌ Hard |
| Recursion depth issues | None | Yes, in Python |
| Easiest to remember | ✅ | Short code |

## 4. Operations & Complexity

| Operation | Time | Space |
|---|---|---|
| Kahn's algorithm | **O(V + E)** | O(V) in-degrees + queue |
| DFS-based | **O(V + E)** | O(V) colours + recursion |
| Smallest lexicographic order (heap) | O(V log V + E) | O(V) |
| Longest path in a DAG (DP in topo order) | O(V + E) | O(V) |
| Count of layers / minimum semesters | O(V + E) | O(V) |

## 5. When to use / When not to

✅ **Use topological sort when:**
- The problem has **dependencies / prerequisites / "before"** relations: courses, build systems, tasks, recipes.
- You need to know whether a valid order **exists** (= is the graph acyclic?).
- You need **DP over a DAG**: longest path, earliest finish time, counting paths. Process nodes in topo order so all predecessors are done first.
- You must recover an order from **partial comparisons** (Alien Dictionary-style).

❌ **Don't use it when:**
- The graph is **undirected**: there's no "before" relation. (Topic 29 covers undirected cycles.)
- The graph has cycles and you need something anyway: find SCCs first (topic 29), then sort the condensed DAG.
- You need **shortest paths with weights** in a general graph: use Dijkstra. (On a DAG, though, relaxing edges in topo order gives shortest paths in O(V + E), even with negative weights.)

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Can you finish?** | Kahn's; check `len(order) == n` | 207 Course Schedule |
| **Return the order** | Kahn's order (or [] on a cycle) | 210 Course Schedule II |
| **Prerequisite queries** | Topo order + propagate ancestor sets | 1462, 2192 |
| **Safe nodes** | Reverse the graph, Kahn's from terminal nodes | 802 |
| **Peel leaves** (undirected) | Kahn's-style on degree 1, layer by layer | 310 Minimum Height Trees |
| **Layers = time** | Count BFS rounds of Kahn's | Parallel Courses, 2050 |
| **Longest path / earliest finish** | `finish[v] = max(finish[u]) + time[v]` in topo order | 2050 Parallel Courses III |
| **Supply chains** | Ingredients → recipe edges | 2115 |
| **Two-level sort** | Sort groups, then items inside groups | 1203 |
| **Propagate best value** | Push answers along edges in topo order | 851 Loud and Rich |

## 7. Code template (Python)

```python
import heapq
from collections import deque


# ---------- 1. Kahn's algorithm (LC 207/210) ----------
def topo_kahn(n, edges):
    """edges: (u, v) meaning u must come before v. Returns [] if there's a cycle."""
    graph = [[] for _ in range(n)]
    indeg = [0] * n
    for u, v in edges:
        graph[u].append(v)
        indeg[v] += 1
    queue = deque(i for i in range(n) if indeg[i] == 0)
    order = []
    while queue:
        u = queue.popleft()
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                queue.append(v)
    return order if len(order) == n else []


def can_finish(num_courses, prerequisites):
    # LeetCode gives [course, prereq], so the edge is prereq → course
    return len(topo_kahn(num_courses, [(b, a) for a, b in prerequisites])) == num_courses


# ---------- 2. DFS post-order with 3 colours ----------
def topo_dfs(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
    WHITE, GREY, BLACK = 0, 1, 2
    color = [WHITE] * n
    post = []

    def dfs(u):
        color[u] = GREY                   # on the current path
        for v in graph[u]:
            if color[v] == GREY:          # back edge → cycle
                return False
            if color[v] == WHITE and not dfs(v):
                return False
        color[u] = BLACK
        post.append(u)                    # all of u's descendants are done
        return True

    for u in range(n):
        if color[u] == WHITE and not dfs(u):
            return []
    return post[::-1]


# ---------- 3. Lexicographically smallest order (min-heap) ----------
def topo_smallest(n, edges):
    graph = [[] for _ in range(n)]
    indeg = [0] * n
    for u, v in edges:
        graph[u].append(v)
        indeg[v] += 1
    heap = [i for i in range(n) if indeg[i] == 0]
    heapq.heapify(heap)
    order = []
    while heap:
        u = heapq.heappop(heap)
        order.append(u)
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                heapq.heappush(heap, v)
    return order if len(order) == n else []


# ---------- 4. Minimum number of semesters (layers) ----------
def min_semesters(n, edges):
    graph = [[] for _ in range(n)]
    indeg = [0] * n
    for u, v in edges:
        graph[u].append(v)
        indeg[v] += 1
    queue = deque(i for i in range(n) if indeg[i] == 0)
    semesters, taken = 0, 0
    while queue:
        semesters += 1
        for _ in range(len(queue)):       # one layer = one semester
            u = queue.popleft()
            taken += 1
            for v in graph[u]:
                indeg[v] -= 1
                if indeg[v] == 0:
                    queue.append(v)
    return semesters if taken == n else -1


# ---------- 5. DP on a DAG: earliest finish (LC 2050 Parallel Courses III) ----------
def minimum_time(n, relations, time):
    """Courses are 1-indexed. relations: [prev, next]. time[i] = months for course i+1."""
    graph = [[] for _ in range(n)]
    indeg = [0] * n
    for a, b in relations:
        graph[a - 1].append(b - 1)
        indeg[b - 1] += 1
    finish = time[:]                      # finish[i] = earliest month course i is done
    queue = deque(i for i in range(n) if indeg[i] == 0)
    while queue:
        u = queue.popleft()
        for v in graph[u]:
            finish[v] = max(finish[v], finish[u] + time[v])
            indeg[v] -= 1
            if indeg[v] == 0:
                queue.append(v)
    return max(finish)


# ---------- 6. Peel leaves: Minimum Height Trees (LC 310) ----------
def find_min_height_trees(n, edges):
    if n <= 2:
        return list(range(n))
    graph = [set() for _ in range(n)]
    for u, v in edges:
        graph[u].add(v)
        graph[v].add(u)
    leaves = [i for i in range(n) if len(graph[i]) == 1]
    remaining = n
    while remaining > 2:
        remaining -= len(leaves)
        new_leaves = []
        for leaf in leaves:
            nbr = graph[leaf].pop()
            graph[nbr].discard(leaf)
            if len(graph[nbr]) == 1:
                new_leaves.append(nbr)
        leaves = new_leaves
    return sorted(leaves)


def is_topological(order, edges):
    pos = {node: i for i, node in enumerate(order)}
    return all(pos[u] < pos[v] for u, v in edges)


if __name__ == "__main__":
    edges = [(0, 1), (0, 2), (1, 3), (2, 3)]
    assert topo_kahn(4, edges) == [0, 1, 2, 3]
    assert is_topological(topo_dfs(4, edges), edges)
    assert topo_kahn(3, [(0, 1), (1, 2), (2, 0)]) == []
    assert topo_dfs(3, [(0, 1), (1, 2), (2, 0)]) == []

    assert can_finish(2, [[1, 0]]) is True
    assert can_finish(2, [[1, 0], [0, 1]]) is False

    assert topo_smallest(4, [(3, 0), (2, 0), (1, 3)]) == [1, 2, 3, 0]

    assert min_semesters(3, [(0, 2), (1, 2)]) == 2
    assert min_semesters(3, [(0, 1), (1, 2), (2, 0)]) == -1

    assert minimum_time(3, [[1, 3], [2, 3]], [3, 2, 5]) == 8
    assert minimum_time(5, [[1, 5], [2, 5], [3, 5], [3, 4], [4, 5]], [1, 2, 3, 4, 5]) == 12

    assert find_min_height_trees(4, [[1, 0], [1, 2], [1, 3]]) == [1]
    assert find_min_height_trees(6, [[3, 0], [3, 1], [3, 2], [3, 4], [5, 4]]) == [3, 4]
    print("all topological sort examples passed")
```

## 8. Pitfalls & edge cases

- **Edge direction.** LeetCode's `[a, b]` in Course Schedule means "to take a, finish b first", so the edge is **b → a**. Getting this backwards gives a reversed order (207 still passes, 210 fails).
- **Forgetting nodes with no edges.** Isolated nodes have in-degree 0 and must appear in the order. Build the graph for all `n` nodes, not just the ones mentioned in the edges.
- **DFS: reversing.** The post-order is the topological order **reversed**. Forgetting `[::-1]` gives an order where every edge points backwards.
- **DFS cycle detection with only visited/unvisited.** Two colours aren't enough in a directed graph: reaching an already-finished node (black) is fine, only reaching a grey node is a cycle. You need 3 states.
- **Duplicate edges.** If the same edge appears twice, in-degree counts it twice and both copies decrement it, so Kahn's is still correct. Just be consistent.
- **Uniqueness.** The order is unique only if the queue never holds more than one node at a time (equivalently, consecutive nodes are linked by edges).
- **Undirected graphs.** "Topological sort" doesn't apply. The leaf-peeling trick in 310 uses degree 1, not in-degree 0.
- **Self-loops** (`u → u`) are cycles: u's in-degree never reaches 0.

## 9. Quick revision (cheat sheet)

```
Topo order: every edge u → v has u before v. Exists ⇔ DAG.

Kahn's (BFS):
  indeg[] → queue all 0s → pop u, append, indeg[v]-- → push when 0
  len(order) < n  ⇒ cycle
  min-heap instead of queue ⇒ lexicographically smallest
  rounds of len(queue) ⇒ minimum number of layers/semesters

DFS:
  colours WHITE / GREY (on stack) / BLACK (done)
  append u at FINISH, answer = post[::-1]
  edge to GREY ⇒ cycle

DP on DAG: process in topo order, finish[v] = max(finish[u] + time[v])
LeetCode [a, b] = "b before a" ⇒ edge b → a
Time O(V + E)
```
