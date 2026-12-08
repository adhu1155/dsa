# 30 · Union-Find (Disjoint Set)

> **Stage:** 06 Graphs · **Importance:** 🟡 Medium · **Prerequisites:** Arrays, Graph Representation
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Union-Find** (also called **Disjoint Set Union, DSU**) keeps track of elements split into **non-overlapping groups**. It supports two operations, both almost O(1):

- **`find(x)`**: which group is x in? It returns the group's **representative** (root).
- **`union(a, b)`**: merge the groups containing a and b.

"Are a and b connected?" becomes `find(a) == find(b)`.

```
Start:     {0} {1} {2} {3} {4}          parent = [0, 1, 2, 3, 4]
union(0,1): {0,1} {2} {3} {4}           parent = [0, 0, 2, 3, 4]
union(2,3): {0,1} {2,3} {4}             parent = [0, 0, 2, 2, 4]
union(1,3): {0,1,2,3} {4}               parent = [0, 0, 0, 2, 4]
find(3) → 3 → 2 → 0 → root is 0
```

Each group is stored as a **tree** in a `parent` array. The root is its own parent. Two tricks make the trees almost flat:
- **Path compression:** during `find`, point every visited node straight at the root.
- **Union by size (or rank):** attach the smaller tree under the bigger one.

With both, each operation costs **O(α(n))** amortised, where α is the inverse Ackermann function. α(n) ≤ 4 for any n you'll ever see, so it's effectively constant.

## 2. Real-life example (daily things)

**Families joining through marriages.** Every family has a **head** (the representative). When someone from the Sharma family marries someone from the Iyer family, the families merge: one head becomes the head of the combined family. "Are Priya and Arjun related?" means "do they have the same family head?"

- **Union by size:** when two families merge, the **smaller family joins the bigger one**. The big family's head stays in charge. That way the chain "my head's head's head…" stays short.
- **Path compression:** the first time you ask "who's our head?", you might have to ask your father, who asks his uncle, who asks the patriarch. Once you know, you remember the patriarch directly and skip the chain next time.

**Merging WhatsApp groups.** Two class groups merge into one "Batch 2020" group. Nobody ever gets split back out. Union-Find handles **merges only**, never splits.

**Electricity in a new colony.** Houses get wired together one cable at a time. After each cable: "is house 17 connected to the transformer yet?" Union-Find answers that instantly after every cable. Re-running BFS each time would be slow.

## 3. How it works (internals)

### The parent array

`parent[x]` is x's parent in its group's tree. A root has `parent[r] == r`. `find(x)` follows parents until it reaches the root.

### Why plain union-find can be slow

Without the tricks, `union(0,1), union(1,2), union(2,3)…` can build a **chain** 0 ← 1 ← 2 ← … ← n. Then `find` costs O(n).

### Trick 1: union by size

Keep `size[root]`. In `union`, hang the **smaller** root under the **larger** root. A node's depth only grows when its tree is merged into a tree at least as big, so its tree size at least doubles each time. That can happen at most log₂ n times, so depth ≤ log n.

### Trick 2: path compression

```
find(5):  5 → 3 → 1 → 0 (root)
after:    5 → 0, 3 → 0, 1 → 0       (every node on the path now points at the root)
```

Later finds on any of those nodes take 1 step.

### Both together: O(α(n))

Path compression plus union by size/rank gives **O(α(n))** amortised per operation (Tarjan's proof). For practical purposes, that's constant.

### Counting components

Start with `count = n`. Every union that actually merges two different groups does `count -= 1`. A union of two nodes that are already together returns False: in a graph, **that edge closes a cycle**.

### Weighted union-find (bonus)

Store a value on each node relative to its parent, for example `weight[x] = x / parent[x]`. During `find`, multiply the weights along the path while compressing. This answers "what is a / b?" queries (LC 399 Evaluate Division).

## 4. Operations & Complexity

| Operation | Naive | Size/rank only | Path compression + size/rank |
|---|---|---|---|
| `find(x)` | O(n) | O(log n) | **O(α(n)) ≈ O(1)** amortised |
| `union(a, b)` | O(n) | O(log n) | **O(α(n))** |
| `connected(a, b)` | O(n) | O(log n) | **O(α(n))** |
| Build for n elements | O(n) | O(n) | O(n) |
| Space | O(n) | O(n) | O(n) |

| Task | Union-Find | DFS/BFS |
|---|---|---|
| Components of a fixed graph | O(E α(V)) | O(V + E) |
| Components as edges **arrive one by one** | ✅ O(α) per edge | ❌ Re-run each time |
| Find the edge that first creates a cycle | ✅ Natural | Awkward |
| Splitting groups / deleting edges | ❌ Not supported | Re-run |
| Paths, distances | ❌ | ✅ |

## 5. When to use / When not to

✅ **Use Union-Find when:**
- Groups only ever **merge**, and you ask "same group?" repeatedly: **dynamic connectivity**.
- You need the **first edge that creates a cycle** (Redundant Connection).
- **Kruskal's MST** (topic 34): add edges cheapest first, skip any that would form a cycle.
- Things are "equivalent" through chains of relations: equal variables (990), accounts sharing an email (721), swappable indices (1202), similar strings (839).
- Offline queries sorted by a threshold (1697).

❌ **Don't use it when:**
- You need the **path** or the **distance** between two nodes: use BFS/DFS/Dijkstra.
- Groups can **split** or edges get **deleted** (DSU can't undo; process the operations in reverse if possible).
- The graph is **directed** and direction matters (DSU ignores direction). Use DFS / SCCs.
- You only need components once for a small graph. A DFS is just as quick to write.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Redundant edge** | The first union that returns False | 684 |
| **Count components** | `count -= 1` on every successful union | 547, 1319 |
| **Equations / equality** | Union all `==` first, then check every `!=` | 990 |
| **Union by shared key** | Map each key (email, row, column) to the first item that has it | 721, 947 |
| **Groups → sort within groups** | Union swappable indices, sort each group's values | 1202, 1061 |
| **Weighted DSU** | Store ratios/offsets to the parent | 399 |
| **Two DSUs in parallel** | One per agent (Alice / Bob), shared edges first | 1579 |
| **Component property** | Track the min/max edge per root while merging | 2492 |
| **Directed redundant edge** | Handle "two parents" cases plus a cycle | 685 |
| **Kruskal** | Sort edges, union, skip cycles | 1584 (topic 34) |

## 7. Code template (Python)

```python
class DSU:
    """Union-Find with path compression + union by size."""

    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n
        self.count = n                      # number of groups

    def find(self, x):
        root = x
        while self.parent[root] != root:    # 1st pass: find the root
            root = self.parent[root]
        while self.parent[x] != root:       # 2nd pass: compress the path
            self.parent[x], x = root, self.parent[x]
        return root

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False                    # already together → this edge closes a cycle
        if self.size[ra] < self.size[rb]:
            ra, rb = rb, ra                 # ra is the bigger root
        self.parent[rb] = ra
        self.size[ra] += self.size[rb]
        self.count -= 1
        return True

    def connected(self, a, b):
        return self.find(a) == self.find(b)


# ---------- Recursive find (shorter, but recursion depth can be an issue) ----------
def find_recursive(parent, x):
    if parent[x] != x:
        parent[x] = find_recursive(parent, parent[x])
    return parent[x]


# ---------- 1. Redundant Connection (LC 684) ----------
def find_redundant_connection(edges):
    dsu = DSU(len(edges) + 1)               # nodes are 1..n
    for u, v in edges:
        if not dsu.union(u, v):
            return [u, v]
    return []


# ---------- 2. Equality equations (LC 990) ----------
def equations_possible(equations):
    dsu = DSU(26)
    idx = lambda ch: ord(ch) - ord("a")
    for eq in equations:
        if eq[1] == "=":
            dsu.union(idx(eq[0]), idx(eq[3]))
    return all(not dsu.connected(idx(eq[0]), idx(eq[3])) for eq in equations if eq[1] == "!")


# ---------- 3. Union by a shared key: Accounts Merge (LC 721) ----------
def accounts_merge(accounts):
    dsu = DSU(len(accounts))
    owner = {}                              # email → first account index that has it
    for i, (_, *emails) in enumerate(accounts):
        for email in emails:
            if email in owner:
                dsu.union(i, owner[email])
            else:
                owner[email] = i
    groups = {}
    for email, i in owner.items():
        groups.setdefault(dsu.find(i), []).append(email)
    return sorted([accounts[root][0]] + sorted(emails) for root, emails in groups.items())


# ---------- 4. Groups → sort within groups (LC 1202) ----------
def smallest_string_with_swaps(s, pairs):
    dsu = DSU(len(s))
    for a, b in pairs:
        dsu.union(a, b)
    groups = {}
    for i in range(len(s)):
        groups.setdefault(dsu.find(i), []).append(i)
    res = list(s)
    for idxs in groups.values():            # idxs are already in increasing order
        for i, ch in zip(idxs, sorted(s[i] for i in idxs)):
            res[i] = ch
    return "".join(res)


# ---------- 5. Weighted DSU: Evaluate Division (LC 399) ----------
def calc_equation(equations, values, queries):
    parent, ratio = {}, {}                  # ratio[x] = x / parent[x]

    def find(x):
        if parent[x] != x:
            root = find(parent[x])
            ratio[x] *= ratio[parent[x]]    # parent[x] now points at root
            parent[x] = root
        return parent[x]

    for (a, b), val in zip(equations, values):
        for x in (a, b):
            if x not in parent:
                parent[x], ratio[x] = x, 1.0
        ra, rb = find(a), find(b)
        if ra != rb:
            parent[ra] = rb                 # a/b = val, so ra/rb = val * ratio[b] / ratio[a]
            ratio[ra] = val * ratio[b] / ratio[a]

    out = []
    for a, b in queries:
        if a not in parent or b not in parent or find(a) != find(b):
            out.append(-1.0)
        else:
            out.append(ratio[a] / ratio[b])
    return out


if __name__ == "__main__":
    d = DSU(5)
    assert d.union(0, 1) and d.union(2, 3) and d.union(1, 3)
    assert d.connected(0, 2) and not d.connected(0, 4)
    assert d.union(0, 3) is False           # already in the same group
    assert d.count == 2 and d.size[d.find(0)] == 4

    p = [0, 0, 1, 2]
    assert find_recursive(p, 3) == 0 and p == [0, 0, 0, 0]   # path compressed

    assert find_redundant_connection([[1, 2], [1, 3], [2, 3]]) == [2, 3]
    assert find_redundant_connection([[1, 2], [2, 3], [3, 4], [1, 4], [1, 5]]) == [1, 4]

    assert equations_possible(["a==b", "b!=a"]) is False
    assert equations_possible(["a==b", "b==c", "a==c"]) is True
    assert equations_possible(["a==b", "b!=c", "c==a"]) is False

    accts = [["John", "j1@x", "j2@x"], ["John", "j3@x"], ["John", "j1@x", "j4@x"], ["Mary", "m@x"]]
    assert accounts_merge(accts) == [["John", "j1@x", "j2@x", "j4@x"], ["John", "j3@x"], ["Mary", "m@x"]]

    assert smallest_string_with_swaps("dcab", [[0, 3], [1, 2]]) == "bacd"
    assert smallest_string_with_swaps("dcab", [[0, 3], [1, 2], [0, 2]]) == "abcd"

    res = calc_equation([["a", "b"], ["b", "c"]], [2.0, 3.0],
                        [["a", "c"], ["b", "a"], ["a", "e"], ["a", "a"], ["x", "x"]])
    assert [round(r, 5) for r in res] == [6.0, 0.5, -1.0, 1.0, -1.0]
    print("all union-find examples passed")
```

## 8. Pitfalls & edge cases

- **Comparing parents instead of roots.** `parent[a] == parent[b]` is wrong: always compare `find(a) == find(b)`.
- **Union without finding roots first.** `parent[a] = b` links a node, not its whole tree, which corrupts the structure. Always link **root to root**.
- **1-indexed nodes.** LC 684 numbers nodes 1..n, so create `DSU(n + 1)`.
- **Recursive `find` on long chains.** Before compression kicks in, a chain can be very deep. Use the iterative two-pass version (or union by size, which caps depth at log n).
- **Updating `size` on the wrong root.** Add the absorbed root's size to the **surviving** root.
- **The `count` of components** must only drop when the union actually merges (roots differ).
- **Union-Find ignores direction.** For directed problems (685 Redundant Connection II), you need extra logic for "a node with two parents".
- **Equations (990).** Process **all** `==` first, then check the `!=`. Checking in input order fails when an `==` appears after its `!=`.
- **Weighted DSU.** Update the ratio **before** overwriting the parent during compression. Get the formula `ratio[ra] = val × ratio[b] / ratio[a]` right by writing out a/b on paper.
- **Path compression changes `parent`.** Don't use the `parent` array as "the original edge list" after finds.

## 9. Quick revision (cheat sheet)

```
parent[x] = x initially · size[x] = 1 · count = n

find(x):  follow parent to the root, then point everything on the path at the root
union(a,b): ra, rb = find(a), find(b)
            same → return False (cycle!)
            hang the SMALLER root under the BIGGER, size[big] += size[small], count -= 1
connected(a,b): find(a) == find(b)

Cost: O(α(n)) ≈ O(1) amortised with BOTH tricks
Uses: dynamic connectivity, redundant edge, Kruskal, equivalence groups
Can't: split groups, give paths/distances, respect edge direction
Weighted DSU: ratio[x] relative to parent, multiply along the path in find
```
