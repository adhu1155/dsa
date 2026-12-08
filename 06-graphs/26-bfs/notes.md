# 26 · Breadth-First Search (BFS)

> **Stage:** 06 Graphs · **Importance:** 🔴 Critical · **Prerequisites:** Graph Representation, Queues
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Breadth-First Search** explores a graph **level by level**. It visits the start node, then all nodes 1 edge away, then all nodes 2 edges away, and so on. It uses a **queue** (FIFO), so nodes are processed in the order they were discovered.

```
          A            Level 0: A
        /   \
       B     C         Level 1: B, C
      / \     \
     D   E     F       Level 2: D, E, F

BFS order: A, B, C, D, E, F
```

The key property: **in an unweighted graph, BFS reaches every node by a shortest path** (fewest edges). The first time BFS sees a node is also the closest that node can be. That's why BFS is *the* shortest-path algorithm for unweighted graphs, grids and puzzles.

## 2. Real-life example (daily things)

**Ripples in a pond.** Drop a stone in still water. The ripple reaches everything 1 metre away, then 2 metres, then 3. A leaf 5 metres away is touched only after every leaf 4 metres away. BFS spreads exactly like that ripple, one ring at a time.

**Gossip in a family WhatsApp group.** Amma tells her 3 sisters on day 1. Each sister tells her own contacts on day 2. On day 3 those people tell theirs. "On which day did cousin Ravi hear the news?" is the BFS level, and it's the shortest chain of people between Amma and Ravi.

**Finding the nearest petrol pump.** You check every road junction 1 km from home, then every junction 2 km away, and so on. The first petrol pump you hit is the nearest one (in junctions). You never have to look further, which is why BFS can stop early.

**A forest fire (multi-source BFS).** A fire starts at 3 places at once. Each minute it spreads to every neighbouring tree. "When does each tree catch fire?" is BFS that starts with **all 3 fires in the queue at time 0**. That's the Rotting Oranges problem.

**Snakes & Ladders.** "What's the minimum number of dice rolls to reach 100?" Each square is a node, each roll is an edge to the next 1–6 squares (after following snakes or ladders). BFS from square 1 gives the answer.

## 3. How it works (internals)

```
queue = [start];  visited = {start}
while queue:
    node = queue.popleft()         ← take the oldest discovered node
    for each neighbour of node:
        if neighbour not visited:
            visited.add(neighbour) ← mark when ENQUEUED, not when popped
            queue.append(neighbour)
```

**Why the queue gives levels.** The queue always holds at most two levels: the end of level *d* followed by the start of level *d + 1*. Every level-*d* node is popped before any level-*d + 1* node, so distances come out in non-decreasing order.

**Trace** on `A: B, C · B: D, E · C: F`:

| Step | Pop | Enqueue | Queue after | Visited |
|---|---|---|---|---|
| 0 | – | A | [A] | {A} |
| 1 | A | B, C | [B, C] | {A, B, C} |
| 2 | B | D, E | [C, D, E] | + D, E |
| 3 | C | F | [D, E, F] | + F |
| 4–6 | D, E, F | – | [] | done |

**Mark visited on enqueue.** If you mark on pop instead, a node can be added to the queue many times (once by every neighbour that sees it before it's popped). It stays correct but can blow up to O(E) queue entries and duplicate work. Marking on enqueue guarantees every node enters the queue **once**.

**Distances and paths.** Store `dist[nbr] = dist[node] + 1` when enqueuing. To rebuild the actual path, also store `parent[nbr] = node`, then walk back from the target to the start.

**Level-by-level processing.** When you need to know *which* level you're on (minutes, moves, depth), process the queue in batches: `for _ in range(len(queue))` handles exactly one level.

## 4. Operations & Complexity

| Graph type | Time | Space |
|---|---|---|
| Adjacency list (V nodes, E edges) | **O(V + E)** | O(V) for visited + queue |
| Adjacency matrix | O(V²) | O(V) |
| Grid R × C | O(R · C) (each cell has ≤ 4 neighbours) | O(R · C) |
| State space (puzzles) | O(states × moves per state) | O(states) |

| Variant | Time | Use for |
|---|---|---|
| Plain BFS | O(V + E) | Shortest path, unweighted |
| Multi-source BFS | O(V + E) | Distance to the *nearest* of several sources |
| 0-1 BFS (deque) | O(V + E) | Edge weights only 0 or 1 |
| Bidirectional BFS | ~O(b^(d/2)) vs O(b^d) | Single source, single known target, huge branching |
| Dijkstra (topic 31) | O((V + E) log V) | General non-negative weights |

## 5. When to use / When not to

✅ **Use BFS when:**
- You want the **shortest path / fewest steps** in an **unweighted** graph or grid.
- The question says "minimum number of moves / steps / transformations / minutes".
- Something **spreads** from one or many sources (fire, infection, rotting, flooding).
- You need nodes **by level** (level-order traversal, "all nodes at distance k").
- The graph is huge or infinite but the answer is close, so stopping early helps.

❌ **Don't use BFS when:**
- Edges have **different weights**: use Dijkstra (topic 31), or 0-1 BFS if weights are only 0/1.
- You just need to **visit everything** (counting islands, connectivity). DFS is simpler, though BFS also works.
- You need **all paths**, backtracking or post-order logic (subtree sizes, topological post-order): use DFS.
- The graph is very wide and memory is tight. BFS stores a whole level at once; DFS stores only one path.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Shortest path in a grid** | Cells are nodes, 4 or 8 directions are edges | 1091, 1926 |
| **Multi-source BFS** | Put *all* sources in the queue at distance 0 | 994 Rotting Oranges, 542 01 Matrix, 1162 |
| **Level counting** | Process `len(queue)` items per round = one minute/step | 994, 102 (trees) |
| **State-space BFS** | A node is a whole *state* (lock combination, word, board) | 752 Open the Lock, 127 Word Ladder, 433 |
| **BFS with extra state** | Node = (position, extra), e.g. obstacles removed or last edge colour | 1293, 1129 |
| **0-1 BFS** | Deque: weight-0 edges to the front, weight-1 to the back | 2290, 1368 |
| **Islands → BFS between them** | Find one island (DFS), then BFS outward to the other | 934 Shortest Bridge |
| **Tree as graph** | Add parent links, then BFS from any node | 863 All Nodes Distance K |
| **Bidirectional BFS** | Grow from both ends, stop when they meet | 127 (optimisation) |

## 7. Code template (Python)

```python
from collections import deque


# ---------- 1. Basic BFS: order of visiting ----------
def bfs_order(graph, start):
    visited = {start}
    order = []
    queue = deque([start])
    while queue:
        node = queue.popleft()
        order.append(node)
        for nbr in graph[node]:
            if nbr not in visited:
                visited.add(nbr)            # mark on ENQUEUE
                queue.append(nbr)
    return order


# ---------- 2. Shortest distances + path reconstruction ----------
def shortest_path(graph, start, target):
    parent = {start: None}                 # doubles as the visited set
    queue = deque([start])
    while queue:
        node = queue.popleft()
        if node == target:
            path = []
            while node is not None:        # walk the parent links back
                path.append(node)
                node = parent[node]
            return path[::-1]
        for nbr in graph[node]:
            if nbr not in parent:
                parent[nbr] = node
                queue.append(nbr)
    return []                               # unreachable


def all_distances(graph, start):
    dist = {start: 0}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for nbr in graph[node]:
            if nbr not in dist:
                dist[nbr] = dist[node] + 1
                queue.append(nbr)
    return dist                             # missing key = unreachable


# ---------- 3. Grid shortest path (LC 1091, 8 directions) ----------
def shortest_path_binary_matrix(grid):
    n = len(grid)
    if grid[0][0] or grid[n - 1][n - 1]:
        return -1
    dirs = [(dr, dc) for dr in (-1, 0, 1) for dc in (-1, 0, 1) if dr or dc]
    grid = [row[:] for row in grid]         # don't mutate the caller's grid
    grid[0][0] = 1                          # mark visited in place
    queue = deque([(0, 0, 1)])              # (row, col, path length in cells)
    while queue:
        r, c, d = queue.popleft()
        if (r, c) == (n - 1, n - 1):
            return d
        for dr, dc in dirs:
            nr, nc = r + dr, c + dc
            if 0 <= nr < n and 0 <= nc < n and grid[nr][nc] == 0:
                grid[nr][nc] = 1
                queue.append((nr, nc, d + 1))
    return -1


# ---------- 4. Multi-source BFS + level counting (LC 994) ----------
def oranges_rotting(grid):
    rows, cols = len(grid), len(grid[0])
    grid = [row[:] for row in grid]
    queue = deque()
    fresh = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))        # every rotten orange starts at time 0
            elif grid[r][c] == 1:
                fresh += 1
    minutes = 0
    while queue and fresh:
        for _ in range(len(queue)):         # exactly one level = one minute
            r, c = queue.popleft()
            for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2
                    fresh -= 1
                    queue.append((nr, nc))
        minutes += 1
    return -1 if fresh else minutes


# ---------- 5. State-space BFS (LC 752 Open the Lock) ----------
def open_lock(deadends, target):
    dead = set(deadends)
    if "0000" in dead:
        return -1
    seen = {"0000"}
    queue = deque([("0000", 0)])
    while queue:
        state, moves = queue.popleft()
        if state == target:
            return moves
        for i in range(4):
            digit = int(state[i])
            for step in (1, -1):
                nxt = state[:i] + str((digit + step) % 10) + state[i + 1:]
                if nxt not in seen and nxt not in dead:
                    seen.add(nxt)
                    queue.append((nxt, moves + 1))
    return -1


# ---------- 6. 0-1 BFS (weights 0 or 1) with a deque ----------
def zero_one_bfs(n, edges, src):
    """edges: (u, v, w) with w in {0, 1}, directed."""
    graph = [[] for _ in range(n)]
    for u, v, w in edges:
        graph[u].append((v, w))
    INF = float("inf")
    dist = [INF] * n
    dist[src] = 0
    dq = deque([src])
    while dq:
        u = dq.popleft()
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                if w == 0:
                    dq.appendleft(v)        # same distance → front
                else:
                    dq.append(v)            # one more → back
    return dist


# ---------- 7. Bidirectional BFS (LC 127 Word Ladder) ----------
def ladder_length(begin, end, word_list):
    words = set(word_list)
    if end not in words:
        return 0
    front, back = {begin}, {end}
    words.discard(begin)
    words.discard(end)
    steps = 1
    while front and back:
        if len(front) > len(back):          # always grow the smaller side
            front, back = back, front
        nxt = set()
        for word in front:
            for i in range(len(word)):
                for ch in "abcdefghijklmnopqrstuvwxyz":
                    cand = word[:i] + ch + word[i + 1:]
                    if cand in back:
                        return steps + 1
                    if cand in words:
                        words.discard(cand) # mark visited
                        nxt.add(cand)
        front = nxt
        steps += 1
    return 0


if __name__ == "__main__":
    g = {"A": ["B", "C"], "B": ["D", "E"], "C": ["F"], "D": [], "E": [], "F": []}
    assert bfs_order(g, "A") == ["A", "B", "C", "D", "E", "F"]
    assert shortest_path(g, "A", "E") == ["A", "B", "E"]
    assert shortest_path(g, "D", "A") == []
    assert all_distances(g, "A") == {"A": 0, "B": 1, "C": 1, "D": 2, "E": 2, "F": 2}

    assert shortest_path_binary_matrix([[0, 1], [1, 0]]) == 2
    assert shortest_path_binary_matrix([[0, 0, 0], [1, 1, 0], [1, 1, 0]]) == 4
    assert shortest_path_binary_matrix([[1, 0, 0], [1, 1, 0], [1, 1, 0]]) == -1

    assert oranges_rotting([[2, 1, 1], [1, 1, 0], [0, 1, 1]]) == 4
    assert oranges_rotting([[2, 1, 1], [0, 1, 1], [1, 0, 1]]) == -1
    assert oranges_rotting([[0, 2]]) == 0

    assert open_lock(["0201", "0101", "0102", "1212", "2002"], "0202") == 6
    assert open_lock(["8888"], "0009") == 1
    assert open_lock(["0000"], "8888") == -1

    assert zero_one_bfs(4, [(0, 1, 1), (0, 2, 0), (2, 1, 0), (1, 3, 1)], 0) == [0, 0, 0, 1]

    assert ladder_length("hit", "cog", ["hot", "dot", "dog", "lot", "log", "cog"]) == 5
    assert ladder_length("hit", "cog", ["hot", "dot", "dog", "lot", "log"]) == 0
    print("all BFS examples passed")
```

## 8. Pitfalls & edge cases

- **Marking visited on pop instead of on enqueue.** Nodes get queued many times. In grids this often causes Time Limit Exceeded.
- **Using a list as a queue.** `list.pop(0)` is O(n), which makes BFS O(V²). Always use `collections.deque` and `popleft()`.
- **BFS on weighted graphs.** BFS counts *edges*, not total weight. A 2-edge path of weight 100 beats a 3-edge path of weight 3 under BFS, which is wrong. Use Dijkstra.
- **Multi-source: adding sources one by one.** Running a separate BFS from every source is O(k · (V + E)). Put them all in the queue first: one BFS, O(V + E).
- **Off-by-one in the answer.** Is the answer counted in *cells* (1091 counts the start cell) or in *moves* (752 counts edges)? Read the problem carefully.
- **Level counting with a trailing extra round.** In Rotting Oranges, the last round may rot nothing. Stop the loop when `fresh == 0` (or subtract 1 at the end).
- **Start == target.** Return 0 (or 1 if counting cells) before the loop. Also check whether the start or target is blocked.
- **State BFS with extra dimensions.** In 1293 (remove up to k obstacles), visited must be keyed on `(r, c, k_left)`, not just `(r, c)`, or you'll wrongly prune better states.
- **Disconnected graphs.** One BFS only reaches the start's component. Loop over all nodes to cover every component.
- **Mutating the input grid** to mark visited is fast, but copy it first if the caller still needs it.

## 9. Quick revision (cheat sheet)

```
BFS = queue (deque) + visited, mark on ENQUEUE
Order: level by level → first visit = shortest path (UNWEIGHTED only)
Time O(V + E) · grid O(R·C) · space O(V)

dist[nbr] = dist[node] + 1      parent[nbr] = node → walk back for the path
One level at a time:  for _ in range(len(q)): ...  then steps += 1
Multi-source:  put ALL sources in the queue at dist 0
0-1 weights:   deque, w=0 → appendleft, w=1 → append
Bidirectional: grow the smaller frontier, stop when the frontiers touch
State BFS:     node = tuple of everything that matters (pos, keys, k_left, ...)

Weighted → Dijkstra · explore everything / backtrack → DFS
```
