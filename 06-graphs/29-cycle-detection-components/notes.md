# 29 · Cycle Detection & Connected Components

> **Stage:** 06 Graphs · **Importance:** 🟠 High · **Prerequisites:** BFS, DFS
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

Two closely related questions you ask about almost every graph:

**Connected components.** In an **undirected** graph, a component is a maximal group of nodes that can all reach each other. "How many separate pieces does this graph have?"

```
  1 — 2     4 — 5     7        3 components: {1, 2, 3}, {4, 5, 6}, {7}
   \ /       \
    3         6
```

For **directed** graphs the equivalent is a **strongly connected component (SCC)**: a maximal group where every node can reach every other node *following the arrows*.

**Cycle detection.** Does the graph contain a path that returns to its start?
- **Undirected:** any edge to an already-visited node that isn't the one you just came from (your parent) closes a cycle.
- **Directed:** an edge back to a node that's **still on the current DFS path** (a "back edge") closes a cycle. Reaching a node that's already *finished* is fine.

A bonus topic: **bridges**, edges whose removal disconnects the graph ("critical connections").

## 2. Real-life example (daily things)

**Friend circles at a wedding.** Guests who know each other, directly or through friends, end up at the same table cluster. Counting clusters is counting connected components. A guest who knows nobody forms a component of 1.

**Islands on a map.** Each island is a component of land cells. You can walk anywhere on one island, but you need a boat to reach the next one.

**The office paperwork deadlock (directed cycle).** Accounts won't sign until HR signs. HR won't sign until the Manager signs. The Manager won't sign until Accounts signs. Nobody can ever go first. In a "waits-for" graph, a directed cycle means a **deadlock**, exactly how operating systems and databases detect deadlocks.

**One-way streets (SCCs).** In a city with one-way roads, an SCC is a neighbourhood where you can drive from any junction to any other and back, legally. A street that leads you out of the neighbourhood with no road back separates two SCCs.

**The only bridge to a village (bridges).** If one road is the *only* link between a village and the town, a flood on that road cuts the village off. Network engineers find these "single points of failure" with the bridges algorithm.

## 3. How it works (internals)

### Counting components (undirected)

```
count = 0
for node in all nodes:
    if node not visited:
        count += 1
        DFS/BFS from node, marking everything reached
```
Union-Find (topic 30) is the other way: `count = n - successful unions`.

### Undirected cycle: track the parent

During DFS from u, for each neighbour v:
- v unvisited → recurse with parent = u.
- v visited **and v ≠ parent** → cycle.

The parent check is needed because every undirected edge is stored both ways: u → v and v → u. Going back over the same edge isn't a cycle. (A **multi-edge**, the same pair connected twice, *is* a cycle of length 2. With a parent-*node* check you'd miss it. Use the parent *edge id* if multi-edges matter.)

Quick shortcut: a connected undirected graph with V nodes is a **tree** ⇔ it has exactly **V − 1 edges** and no cycle. Any connected graph with ≥ V edges has a cycle.

### Directed cycle: 3 colours

```
WHITE = unvisited, GREY = on the current DFS path, BLACK = fully finished
dfs(u): colour u GREY
        for v in out-neighbours:
            GREY  → back edge → CYCLE
            WHITE → dfs(v)
        colour u BLACK
```

Why grey and not just "visited"? With `1 → 2, 1 → 3, 3 → 2`, DFS finishes 2, then reaches 2 again from 3. That's a **cross edge** to a black node, not a cycle. Only an edge to a grey node goes back up the current path.

Alternative: Kahn's algorithm (topic 28). If not every node gets popped, there's a cycle.

### SCCs: Kosaraju's algorithm (2 DFS passes)

1. DFS the original graph and record nodes in **finish order**.
2. **Reverse** every edge.
3. Process nodes in **reverse finish order**. Each DFS on the reversed graph that starts from an unvisited node collects exactly one SCC.

Intuition: the node that finished last belongs to a "source" SCC. In the reversed graph, that SCC becomes a sink, so a DFS from it can't leak into any other SCC.

### Bridges: Tarjan's low-link

DFS gives every node a discovery time `tin[u]`. `low[u]` is the smallest `tin` reachable from u's subtree using **at most one back edge**. A tree edge `u → v` is a **bridge** iff `low[v] > tin[u]`: nothing under v can climb back to u or above without that edge.

## 4. Operations & Complexity

| Task | Method | Time | Space |
|---|---|---|---|
| Count components | DFS/BFS from each unvisited node | O(V + E) | O(V) |
| Count components | Union-Find | O(E · α(V)) ≈ O(E) | O(V) |
| Undirected cycle | DFS + parent / Union-Find | O(V + E) | O(V) |
| Directed cycle | DFS 3 colours / Kahn's | O(V + E) | O(V) |
| SCCs | Kosaraju (or Tarjan) | O(V + E) | O(V + E) for the reversed graph |
| Bridges / articulation points | Tarjan low-link | O(V + E) | O(V) |
| Cycle in a functional graph (out-degree 1) | Walk + timestamps | O(V) | O(V) |

## 5. When to use / When not to

✅ **Use these when:**
- The question asks "how many groups / provinces / islands / networks?" → components.
- "Can these tasks / courses be scheduled?" → directed cycle check.
- "Is this graph a valid tree?" → connected + V − 1 edges (or no cycle).
- "Which connections are critical / single points of failure?" → bridges.
- "Which nodes are mutually reachable?" or collapsing cycles before a DAG algorithm → SCCs.

❌ **Pick something else when:**
- Edges arrive one at a time and you need components **online**: Union-Find (topic 30) handles that without re-running DFS.
- You need the **order** too, not just "is there a cycle": use topological sort (topic 28), which detects cycles for free.
- You're using the parent trick on a **directed** graph. It doesn't work there; use 3 colours.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Count components** | Outer loop + DFS, or Union-Find | 547 Number of Provinces |
| **Components → minimum extra edges** | Need `components - 1` edges; impossible if `edges < n - 1` | 1319 |
| **Component sizes → pair counting** | Unreachable pairs = Σ size × (remaining nodes) | 2316 |
| **Complete component check** | A component of k nodes is complete iff it has k(k−1)/2 edges | 2685 |
| **Undirected cycle in a grid** | DFS with parent cell, same letter | 1559 |
| **Longest cycle (out-degree ≤ 1)** | Walk each chain with timestamps | 2360 |
| **Bridges** | Tarjan low-link | 1192 Critical Connections |
| **Edge direction counting** | DFS from 0 on undirected copies, count edges pointing away | 1466 |
| **Directed cycle** | 3-colour DFS / Kahn's | 207 (topic 28), 802 |

## 7. Code template (Python)

```python
import sys
from collections import defaultdict


def build_undirected(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    return graph


# ---------- 1. Count components and their sizes ----------
def component_sizes(n, edges):
    graph = build_undirected(n, edges)
    seen = [False] * n
    sizes = []
    for start in range(n):
        if seen[start]:
            continue
        seen[start] = True
        stack, size = [start], 0
        while stack:
            u = stack.pop()
            size += 1
            for v in graph[u]:
                if not seen[v]:
                    seen[v] = True
                    stack.append(v)
        sizes.append(size)
    return sizes


def count_unreachable_pairs(n, edges):           # LC 2316
    total, remaining = 0, n
    for size in component_sizes(n, edges):
        remaining -= size
        total += size * remaining               # pairs with nodes in later components
    return total


# ---------- 2. Undirected cycle: DFS with parent ----------
def has_cycle_undirected(n, edges):
    graph = build_undirected(n, edges)
    seen = [False] * n
    for start in range(n):
        if seen[start]:
            continue
        seen[start] = True
        stack = [(start, -1)]                   # (node, parent)
        while stack:
            u, parent = stack.pop()
            for v in graph[u]:
                if v == parent:
                    continue                    # the edge we came in on
                if seen[v]:
                    return True
                seen[v] = True
                stack.append((v, u))
    return False


def is_valid_tree(n, edges):
    return len(edges) == n - 1 and len(component_sizes(n, edges)) == 1


# ---------- 3. Directed cycle: 3 colours ----------
def has_cycle_directed(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
    WHITE, GREY, BLACK = 0, 1, 2
    color = [WHITE] * n

    def dfs(u):
        color[u] = GREY
        for v in graph[u]:
            if color[v] == GREY:
                return True                     # back edge
            if color[v] == WHITE and dfs(v):
                return True
        color[u] = BLACK
        return False

    return any(color[u] == WHITE and dfs(u) for u in range(n))


# ---------- 4. Longest cycle when every node has ≤ 1 outgoing edge (LC 2360) ----------
def longest_cycle(edges):
    n = len(edges)
    visit_time = [0] * n                         # 0 = never visited
    clock, best = 1, -1
    for start in range(n):
        if visit_time[start]:
            continue
        first = clock                            # timestamps of THIS walk are ≥ first
        u = start
        while u != -1 and not visit_time[u]:
            visit_time[u] = clock
            clock += 1
            u = edges[u]
        if u != -1 and visit_time[u] >= first:   # we hit our own walk → a cycle
            best = max(best, clock - visit_time[u])
    return best


# ---------- 5. SCCs: Kosaraju ----------
def kosaraju_scc(n, edges):
    graph, rev = defaultdict(list), defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        rev[v].append(u)

    seen, order = [False] * n, []

    def dfs1(u):
        seen[u] = True
        for v in graph[u]:
            if not seen[v]:
                dfs1(v)
        order.append(u)                         # finish order

    for u in range(n):
        if not seen[u]:
            dfs1(u)

    comp = [-1] * n

    def dfs2(u, label):
        comp[u] = label
        for v in rev[u]:
            if comp[v] == -1:
                dfs2(v, label)

    label = 0
    for u in reversed(order):
        if comp[u] == -1:
            dfs2(u, label)
            label += 1
    return label, comp                          # number of SCCs, SCC id per node


# ---------- 6. Bridges: Tarjan low-link (LC 1192) ----------
def critical_connections(n, connections):
    graph = build_undirected(n, connections)
    tin, low = [-1] * n, [0] * n
    timer, bridges = 0, []

    def dfs(u, parent):
        nonlocal timer
        tin[u] = low[u] = timer
        timer += 1
        for v in graph[u]:
            if v == parent:
                continue
            if tin[v] == -1:                    # tree edge
                dfs(v, u)
                low[u] = min(low[u], low[v])
                if low[v] > tin[u]:
                    bridges.append(sorted((u, v)))
            else:                               # back edge
                low[u] = min(low[u], tin[v])

    for u in range(n):
        if tin[u] == -1:
            dfs(u, -1)
    return sorted(bridges)


if __name__ == "__main__":
    sys.setrecursionlimit(10_000)

    assert sorted(component_sizes(7, [(0, 1), (1, 2), (2, 0), (3, 4), (3, 5)])) == [1, 3, 3]
    assert count_unreachable_pairs(7, [(0, 2), (0, 5), (2, 4), (1, 6), (5, 4)]) == 14
    assert count_unreachable_pairs(3, [(0, 1), (0, 2), (1, 2)]) == 0

    assert has_cycle_undirected(3, [(0, 1), (1, 2), (2, 0)]) is True
    assert has_cycle_undirected(4, [(0, 1), (1, 2), (1, 3)]) is False
    assert is_valid_tree(5, [(0, 1), (0, 2), (0, 3), (1, 4)]) is True
    assert is_valid_tree(5, [(0, 1), (1, 2), (2, 3), (1, 3), (1, 4)]) is False

    assert has_cycle_directed(3, [(0, 1), (0, 2), (2, 1)]) is False   # cross edge, not a cycle
    assert has_cycle_directed(3, [(0, 1), (1, 2), (2, 0)]) is True

    assert longest_cycle([3, 3, 4, 2, 3]) == 3
    assert longest_cycle([2, -1, 3, 1]) == -1

    count, comp = kosaraju_scc(5, [(0, 1), (1, 2), (2, 0), (1, 3), (3, 4)])
    assert count == 3
    assert comp[0] == comp[1] == comp[2] and len({comp[0], comp[3], comp[4]}) == 3

    assert critical_connections(4, [[0, 1], [1, 2], [2, 0], [1, 3]]) == [[1, 3]]
    assert critical_connections(2, [[0, 1]]) == [[0, 1]]
    print("all cycle detection & components examples passed")
```

## 8. Pitfalls & edge cases

- **Using the parent trick on directed graphs.** It's wrong there. In `0 → 1, 0 → 2, 2 → 1`, node 1 is visited twice but there's no cycle. Use 3 colours.
- **Two colours for directed graphs.** "Already visited ⇒ cycle" reports cross edges as cycles. Only an edge to a **grey** (on-stack) node is a cycle.
- **Isolated nodes.** They're components of size 1. Loop over **all n nodes**, not just the nodes that appear in edges.
- **Multi-edges in undirected graphs.** Two edges between the same pair form a cycle, but the "skip the parent node" check hides it. Skip the parent **edge id** instead if the input can contain duplicates.
- **Self-loops** (`u — u`) are cycles in both directed and undirected graphs.
- **Valid tree check.** You need **both** conditions: exactly n − 1 edges **and** connected. n − 1 edges alone could be a cycle plus an isolated node.
- **Recursion depth.** Kosaraju and Tarjan are recursive. For large inputs in Python, raise the limit or write them iteratively.
- **Bridge condition.** `low[v] > tin[u]` (strict) gives bridges. `low[v] >= tin[u]` is the articulation point condition (for non-root nodes). Mixing them up is a classic bug.
- **Longest cycle (2360).** When a walk runs into a node visited by an **earlier** walk, that's not a new cycle. Compare timestamps against the start of the current walk.

## 9. Quick revision (cheat sheet)

```
Components (undirected):  for each unvisited node → count++, DFS/BFS
                          or Union-Find: count = n - successful unions
Tree ⇔ connected AND edges == n - 1

Undirected cycle: DFS, neighbour visited AND ≠ parent → cycle
Directed cycle:   WHITE / GREY / BLACK, edge to GREY → cycle
                  or Kahn's: popped < n → cycle

SCC (Kosaraju): DFS finish order → reverse edges → DFS in reverse finish order
Bridges (Tarjan): tin[], low[] (min tin reachable via one back edge)
                  tree edge u→v is a bridge iff low[v] > tin[u]
Out-degree ≤ 1 graphs: walk with timestamps, cycle length = clock - time[hit]
All O(V + E)
```
