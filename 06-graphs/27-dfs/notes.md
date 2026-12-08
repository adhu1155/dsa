# 27 · Depth-First Search (DFS)

> **Stage:** 06 Graphs · **Importance:** 🔴 Critical · **Prerequisites:** Graph Representation, Recursion, Stacks
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Depth-First Search** goes **as deep as possible** along one path before backing up. From the current node, it moves to an unvisited neighbour, then to *that* node's unvisited neighbour, and so on. When it hits a dead end, it **backtracks** to the last node that still has unexplored neighbours.

```
          A
        /   \
       B     C          DFS from A (neighbours in alphabetical order):
      / \     \         A → B → D (dead end, back to B) → E (back to A)
     D   E     F          → C → F
DFS order: A, B, D, E, C, F
```

DFS uses a **stack**: either the call stack (recursion) or an explicit list. Compare with BFS, which uses a queue and spreads in rings.

DFS **does not** find shortest paths. It's the tool for **exploring everything**: connectivity, counting regions, cycle detection, topological order, and all-paths / backtracking problems.

## 2. Real-life example (daily things)

**Exploring a maze with breadcrumbs.** You walk down one corridor until it ends, dropping breadcrumbs (the visited set). At a dead end you walk back to the last junction with an untried corridor and take that. You never re-enter a corridor with breadcrumbs. That's DFS with backtracking.

**Visiting a museum wing by wing.** You enter the Egypt wing and go room by room to its far end before returning to the main hall and starting the Greece wing. You finish one wing completely before the next. BFS would be peeking into the first room of every wing first.

**Reading Wikipedia late at night.** You open "Volcano", click a link to "Pompeii", then "Roman Empire", then "Julius Caesar"… deeper and deeper. Pressing Back takes you to the previous page to try another link. The browser's Back history is literally the DFS stack.

**Painting with the bucket tool.** Click inside a shape in MS Paint and the colour floods every connected pixel of the same colour. That's flood fill, the simplest DFS (LeetCode 733).

## 3. How it works (internals)

**Recursive version:**
```
dfs(node):
    visited.add(node)
    for nbr in graph[node]:
        if nbr not in visited:
            dfs(nbr)
    # ← "post-order" point: everything below node is finished here
```

**Trace** on `A: B, C · B: D, E · C: F` (call stack grows down):

| Call stack | Action | Visited |
|---|---|---|
| A | visit A | {A} |
| A → B | visit B | + B |
| A → B → D | visit D, no unvisited neighbours, return | + D |
| A → B → E | visit E, return | + E |
| A → B | B finished, return | |
| A → C → F | visit C, then F | + C, F |
| (empty) | done | all |

**Pre-order vs post-order.** Work done *before* the loop happens on the way down (like printing a node when first seen). Work done *after* the loop happens on the way back up, when all descendants are finished. Post-order is what powers topological sort (topic 28), subtree sizes and cycle detection.

**Iterative version.** Replace recursion with an explicit stack. A common simplification marks visited when **popped**, and skips nodes already visited:
```
stack = [start]
while stack:
    node = stack.pop()
    if node in visited: continue
    visited.add(node)
    push unvisited neighbours (in reverse to match the recursive order)
```
This visits the same set of nodes. Its exact order can differ from the recursive version, and it has no natural post-order point. Use it when order doesn't matter (counting components, flood fill).

**Recursion depth.** Python's default limit is ~1000 frames. A 300 × 300 grid that's all land can recurse 90 000 deep. Use the iterative version, or `sys.setrecursionlimit` (risky: a very deep C stack can still crash).

## 4. Operations & Complexity

| Graph type | Time | Space |
|---|---|---|
| Adjacency list | **O(V + E)** | O(V): visited + stack depth up to V |
| Adjacency matrix | O(V²) | O(V) |
| Grid R × C | O(R · C) | O(R · C) worst-case depth |
| Backtracking over all paths | Exponential (can be O(2^V) or O(V!)) | O(V) path depth |

| | BFS | DFS |
|---|---|---|
| Data structure | Queue | Stack / recursion |
| Shortest path (unweighted) | ✅ Yes | ❌ No |
| Memory | Widest level | Deepest path |
| Post-order / backtracking | Awkward | Natural |
| Typical use | Distances, spreading | Components, cycles, topo sort, all paths |

## 5. When to use / When not to

✅ **Use DFS when:**
- You need to **visit every node** in a component: count islands, measure area, flood fill.
- You need **all paths** or must **backtrack** (path from source to target, word search on a board).
- You need **post-order** information: subtree size, topological order, "can this node reach a safe node?"
- Detecting **cycles** (topic 29), finding **bridges / articulation points / SCCs**.
- The answer at a node depends on answers at its neighbours: **DFS + memoisation** (Longest Increasing Path in a Matrix).

❌ **Don't use DFS when:**
- You want the **shortest** path or **minimum steps**: use BFS (or Dijkstra for weights).
- The graph is extremely deep and you're using recursion in Python: switch to iterative.
- The state space is infinite or huge and the answer is close to the start. DFS might dive forever down the wrong branch.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Count components / islands** | Outer loop over all nodes; every *new* DFS = one more component | 200, 547 |
| **Flood fill / area** | DFS returns the size of the region | 733, 695 |
| **Border-connected regions** | DFS from the border first, mark "safe", then handle the rest | 130, 1020, 1254 |
| **Two-ocean / reverse reachability** | DFS backwards from targets, intersect the results | 417 |
| **Reachability / keys** | DFS from the start, check if everything got visited | 841 |
| **Clone a graph** | DFS with a map old → new node | 133 |
| **All paths (DAG)** | DFS with a path list, append/pop around the recursive call | 797 |
| **DFS + memo** | Cache the result per node; a DAG of increasing values | 329 |
| **Sub-island matching** | DFS one grid while checking another | 1905 |
| **Backtracking on a grid** | Mark on the way in, unmark on the way out | 79 Word Search |

## 7. Code template (Python)

```python
from functools import cache


# ---------- 1. Recursive DFS with pre- and post-order ----------
def dfs_orders(graph, start):
    visited, pre, post = set(), [], []

    def dfs(node):
        visited.add(node)
        pre.append(node)                  # on the way down
        for nbr in graph[node]:
            if nbr not in visited:
                dfs(nbr)
        post.append(node)                 # on the way up

    dfs(start)
    return pre, post


# ---------- 2. Iterative DFS (no recursion limit) ----------
def dfs_iterative(graph, start):
    visited, order = set(), []
    stack = [start]
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)
        for nbr in reversed(graph[node]):   # reversed → same order as recursive
            if nbr not in visited:
                stack.append(nbr)
    return order


# ---------- 3. Count islands (LC 200), iterative on a grid ----------
def num_islands(grid):
    rows, cols = len(grid), len(grid[0])
    grid = [row[:] for row in grid]
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] != "1":
                continue
            count += 1                     # a brand-new island
            grid[r][c] = "0"
            stack = [(r, c)]
            while stack:
                cr, cc = stack.pop()
                for nr, nc in ((cr + 1, cc), (cr - 1, cc), (cr, cc + 1), (cr, cc - 1)):
                    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                        grid[nr][nc] = "0"   # sink it so we never revisit
                        stack.append((nr, nc))
    return count


# ---------- 4. Area of a region (LC 695), recursive returning a value ----------
def max_area_of_island(grid):
    rows, cols = len(grid), len(grid[0])
    seen = set()

    def area(r, c):
        if not (0 <= r < rows and 0 <= c < cols) or grid[r][c] == 0 or (r, c) in seen:
            return 0
        seen.add((r, c))
        return 1 + area(r + 1, c) + area(r - 1, c) + area(r, c + 1) + area(r, c - 1)

    return max((area(r, c) for r in range(rows) for c in range(cols)), default=0)


# ---------- 5. Border-connected: Surrounded Regions (LC 130) ----------
def solve_surrounded(board):
    rows, cols = len(board), len(board[0])
    board = [row[:] for row in board]

    def mark_safe(r, c):
        stack = [(r, c)]
        while stack:
            r, c = stack.pop()
            if 0 <= r < rows and 0 <= c < cols and board[r][c] == "O":
                board[r][c] = "S"           # safe: touches the border
                stack.extend([(r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)])

    for r in range(rows):
        mark_safe(r, 0)
        mark_safe(r, cols - 1)
    for c in range(cols):
        mark_safe(0, c)
        mark_safe(rows - 1, c)
    for r in range(rows):
        for c in range(cols):
            board[r][c] = {"S": "O", "O": "X"}.get(board[r][c], board[r][c])
    return board


# ---------- 6. All paths from source to target in a DAG (LC 797) ----------
def all_paths(graph):
    target, paths, path = len(graph) - 1, [], [0]

    def dfs(node):
        if node == target:
            paths.append(path[:])          # copy, the list keeps changing
            return
        for nbr in graph[node]:
            path.append(nbr)
            dfs(nbr)
            path.pop()                     # backtrack

    dfs(0)
    return paths


# ---------- 7. Clone a graph (LC 133) with a dict ----------
class Node:
    def __init__(self, val, neighbors=None):
        self.val = val
        self.neighbors = neighbors or []


def clone_graph(node):
    copies = {}

    def dfs(old):
        if old in copies:
            return copies[old]
        new = Node(old.val)
        copies[old] = new                  # register BEFORE recursing (cycles!)
        new.neighbors = [dfs(n) for n in old.neighbors]
        return new

    return dfs(node) if node else None


# ---------- 8. DFS + memo: Longest Increasing Path (LC 329) ----------
def longest_increasing_path(matrix):
    rows, cols = len(matrix), len(matrix[0])

    @cache
    def best(r, c):
        longest = 1
        for nr, nc in ((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)):
            if 0 <= nr < rows and 0 <= nc < cols and matrix[nr][nc] > matrix[r][c]:
                longest = max(longest, 1 + best(nr, nc))
        return longest

    return max(best(r, c) for r in range(rows) for c in range(cols))


if __name__ == "__main__":
    g = {"A": ["B", "C"], "B": ["D", "E"], "C": ["F"], "D": [], "E": [], "F": []}
    pre, post = dfs_orders(g, "A")
    assert pre == ["A", "B", "D", "E", "C", "F"]
    assert post == ["D", "E", "B", "F", "C", "A"]
    assert dfs_iterative(g, "A") == pre

    grid = [list("11000"), list("11000"), list("00100"), list("00011")]
    assert num_islands(grid) == 3
    assert grid[0][0] == "1"               # input untouched

    assert max_area_of_island([[0, 1, 1], [1, 1, 0], [0, 0, 1]]) == 4
    assert max_area_of_island([[0, 0]]) == 0

    board = [list("XXXX"), list("XOOX"), list("XXOX"), list("XOXX")]
    assert solve_surrounded(board) == [list("XXXX"), list("XXXX"), list("XXXX"), list("XOXX")]

    assert all_paths([[1, 2], [3], [3], []]) == [[0, 1, 3], [0, 2, 3]]

    n1, n2, n3 = Node(1), Node(2), Node(3)
    n1.neighbors, n2.neighbors, n3.neighbors = [n2, n3], [n1, n3], [n1, n2]
    c1 = clone_graph(n1)
    assert c1 is not n1 and c1.val == 1
    assert [n.val for n in c1.neighbors] == [2, 3]
    assert c1.neighbors[0].neighbors[0] is c1   # cycle preserved in the copy

    assert longest_increasing_path([[9, 9, 4], [6, 6, 8], [2, 1, 1]]) == 4
    print("all DFS examples passed")
```

## 8. Pitfalls & edge cases

- **RecursionError on big grids.** Python stops at ~1000 frames. For grids larger than about 30 × 30 that can be all land, prefer an explicit stack.
- **Forgetting to mark visited** (or marking too late) causes infinite recursion on cycles. Mark as soon as you enter a node.
- **Clone graph: registering the copy after recursing.** On a cycle, the recursion comes back to the original before it's in the map, and loops forever. Put it in the map first.
- **Backtracking: forgetting to undo.** In Word Search, unmark the cell after exploring it. In All Paths, `path.pop()` after the recursive call. Append a **copy** (`path[:]`) to the results.
- **Using DFS for shortest path.** DFS finds *a* path, not the shortest. Use BFS.
- **Disconnected graphs.** One DFS covers one component. Loop over all nodes and start a new DFS from every unvisited one.
- **Grid bounds checks.** Check bounds **before** indexing. `grid[-1]` doesn't raise an error in Python: it silently reads the last row.
- **Iterative DFS order differs** from recursive DFS unless you push neighbours in reverse. This matters when the problem wants a specific order.
- **Memoised DFS on a graph with cycles** is wrong: a cycle means a node depends on itself. Memo only works on DAG-shaped dependencies (strictly increasing values in 329 guarantee that).

## 9. Quick revision (cheat sheet)

```
DFS = go deep, backtrack at dead ends. Stack / recursion + visited.
Time O(V + E) · grid O(R·C) · space O(depth) up to O(V)

def dfs(u):
    visited.add(u)              ← pre-order work here
    for v in g[u]:
        if v not in visited: dfs(v)
    ...                         ← post-order work here (topo sort, subtree sizes)

Components: for every node, if unvisited → count += 1; dfs(node)
Border trick: DFS from the edges first, everything unreached is enclosed
Backtracking: mark → recurse → unmark;  path.append → recurse → path.pop
Clone: map[old] = new BEFORE recursing
Deep grids in Python → iterative stack
Shortest path → NOT DFS, use BFS
```
