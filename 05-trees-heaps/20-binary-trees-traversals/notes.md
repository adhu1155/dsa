# 20 · Binary Trees & Traversals

> **Stage:** 05 Trees & Heaps · **Importance:** 🔴 Critical · **Prerequisites:** Recursion, Queues
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **tree** is a **hierarchical** data structure: nodes connected by edges, with **no cycles**. One node at the top is the **root**.
In a **binary tree**, every node has **at most two children**: a **left** child and a **right** child.

```
            1          ← root (depth 0)
          /   \
         2     3       ← depth 1
        / \     \
       4   5     6     ← leaves (no children), depth 2
```

| Term | Meaning |
|---|---|
| **Root** | The top node (it has no parent) |
| **Leaf** | A node with no children |
| **Parent / child / sibling** | The usual family meanings |
| **Depth of a node** | The number of edges from the root down to the node |
| **Height of a tree** | The number of edges on the longest root-to-leaf path. Some books count nodes instead, so check the convention |
| **Subtree** | A node together with all of its descendants |
| **Full binary tree** | Every node has 0 or 2 children |
| **Complete binary tree** | Every level is full except possibly the last, which fills from the left (heaps are like this, topic 23) |
| **Perfect binary tree** | All levels completely full: 2^(h+1) − 1 nodes |
| **Balanced** | The heights of the left and right subtrees differ by ≤ 1 at every node, so the height is O(log n) |
| **Degenerate (skewed)** | Every node has only one child, so it's effectively a linked list with height n − 1 |

A **traversal** visits every node exactly once. The four you must know:

| Traversal | Order | Mnemonic |
|---|---|---|
| **Pre-order** | **Node** → Left → Right | Visit before the children |
| **In-order** | Left → **Node** → Right | Visit between the children (gives **sorted order** in a BST) |
| **Post-order** | Left → Right → **Node** | Visit after the children |
| **Level-order (BFS)** | Level by level, left to right | Uses a queue |

For the tree above: pre-order `1 2 4 5 3 6`, in-order `4 2 5 1 3 6`, post-order `4 5 2 6 3 1`, level-order `1 2 3 4 5 6`.

## 2. Real-life example (daily things)

### 👨‍👩‍👧 Your family tree (ancestry chart)

You sit at the root. Above you are your **two parents**, above each of them their two parents, and so on. That's a natural **binary tree**: everyone has exactly two biological parents. Your great-grandparents are at **depth 3**, and the people at the far edge of the chart whose parents aren't recorded are the **leaves**.

### 🏆 A tournament bracket

The final match is the **root**. Its two children are the semi-finals, their children are the quarter-finals, and the teams at the bottom are the **leaves**. To know who wins the final, you must first know the winners of both semi-finals. That's **post-order**: solve the children first, then the parent.

### 📘 A book's table of contents (pre-order)

You read **Chapter 1** first, then its sections 1.1, 1.2, then Chapter 2 and its sections. The parent heading always comes before its children. That's **pre-order**.

### 📦 Emptying nested boxes before throwing them out (post-order)

You can't throw a box away until **everything inside it** has been emptied out. So you deal with the inner boxes (the children) first and the outer box (the parent) last. Calculating a folder's total size works the same way: add up the subfolders first. That's **post-order**.

### 🏢 Announcing a building floor by floor (level-order)

A fire warden checks the **top floor, then the floor below, then the next**, one level at a time, covering every room on a floor before moving down. That's **level-order (BFS)**.

## 3. How it works (internals)

### The node

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

LeetCode shows trees as **level-order lists** with `None` for missing children: `[1, 2, 3, 4, 5, None, 6]` is the tree drawn above.

### Depth-first traversals (recursive)

```python
def preorder(node):
    if not node: return
    visit(node)                 # node first
    preorder(node.left)
    preorder(node.right)
```

Move `visit(node)` between or after the two recursive calls to get in-order or post-order. Each node is visited once: **O(n) time** and **O(h) stack space**, where h is the height. That's O(log n) for balanced trees and **O(n) for skewed ones**.

### Iterative traversals (explicit stack)

- **Pre-order:** push the root. Pop a node, visit it, push the **right** child, then the **left** child (so left is processed first).
- **In-order:** go as far **left** as possible, pushing nodes as you go. Pop a node, visit it, then move to its **right** child.
- **Post-order:** do pre-order with `Node → Right → Left`, then **reverse** the result.

### Breadth-first (level-order) with a queue

```python
from collections import deque

def bfs(root, visit):
    q = deque([root] if root else [])
    while q:
        for _ in range(len(q)):     # one full level per outer iteration
            node = q.popleft()
            visit(node)
            if node.left:  q.append(node.left)
            if node.right: q.append(node.right)
```

The queue holds at most one level at a time, so the space is **O(w)**, the maximum width (up to about n/2 for a perfect tree).

### Two ways to think recursively about trees

| Style | Information flows | Typical question | Example |
|---|---|---|---|
| **Top-down** | **Parent → children** through parameters | "What do I know on the way down?" | Current depth, path sum so far, max value on the path |
| **Bottom-up** | **Children → parent** through return values | "What do my children tell me?" | Height, diameter, is-balanced, subtree sums |

Most tree problems are one of these, or a combination: return one thing upwards while updating a global answer (diameter, max path sum).

### Rebuilding a tree from traversals

- **Pre-order + in-order** (or post-order + in-order) uniquely define a tree **if the values are distinct**. Pre-order's first element is the root, and its position in the in-order list splits the left and right subtrees.
- Pre-order + post-order alone is **not** unique, unless the tree is full.

### Morris traversal (bonus)

An in-order traversal using **O(1) extra space** by temporarily threading `right` pointers back to the in-order predecessor. It's rarely needed, but it's a good answer to "can you do it without a stack?".

## 4. Operations & Complexity

| Operation | Time | Space |
|---|---|---|
| Any full traversal (pre/in/post/level) | O(n) | O(h) recursive DFS, O(w) BFS |
| Height / size / sum of all nodes | O(n) | O(h) |
| Search for a value (plain binary tree) | O(n) | O(h) |
| Insert / delete (no ordering rules) | O(n) to find the spot | O(h) |
| Lowest common ancestor (plain tree) | O(n) | O(h) |
| Build from pre-order + in-order | O(n) with a value → index map | O(n) |
| Serialise / deserialise | O(n) | O(n) |
| Morris in-order | O(n) | **O(1)** |

| Shape | Height h | DFS stack |
|---|---|---|
| Balanced / complete | ≈ log₂ n | O(log n) |
| Skewed (a linked list) | n − 1 | O(n): it can hit Python's recursion limit around 1000 |

## 5. When to use / When not to

**Use trees when:**
- The data is **naturally hierarchical**: file systems, the HTML DOM, org charts, JSON, comment threads, categories.
- You're **parsing** or **evaluating** expressions (syntax trees, `3 + 4 * 2`).
- You need **ordered data with fast operations** → a BST (topic 21) or a balanced tree (topic 22).
- You need **priority** access → a heap (topic 23). **Prefix** lookups → a trie (topic 24).
- In **decision trees**, game trees and tournament brackets.

**Pick the traversal by what the question needs:**
| Need | Traversal |
|---|---|
| Copy or serialise the tree, or pass info down from the root | **Pre-order** |
| Sorted order (in a BST) | **In-order** |
| Children's results before the parent's (sizes, heights, deleting a tree) | **Post-order** |
| Anything about **levels**: depth by depth, right side view, minimum depth, nearest | **Level-order (BFS)** |

**Plain binary trees aren't for:** fast search by value (O(n)). Use a BST, a hash map or a balanced tree for that.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Bottom-up return value** | `f(node) = combine(f(left), f(right))` | Maximum Depth, Balanced Binary Tree, Count Nodes |
| **Return one thing, update a global answer** | Return the height, update the best diameter or path sum | Diameter of Binary Tree, Binary Tree Maximum Path Sum |
| **Top-down parameters** | Pass depth, path sum or max-so-far down | Path Sum, Count Good Nodes, Sum Root to Leaf Numbers |
| **Two-tree recursion** | Recurse on a pair of nodes at the same time | Same Tree, Symmetric Tree, Subtree of Another Tree, Merge Two Binary Trees |
| **Modify the structure** | Swap or relink children | Invert Binary Tree, Flatten Binary Tree to Linked List |
| **Level-order BFS** | A queue, one level at a time | Level Order Traversal, Right Side View, Zigzag, Level Averages |
| **Path collection (backtracking)** | Append on the way down, pop on the way back | Path Sum II, Binary Tree Paths |
| **Prefix sums on paths** | A hash map of running sums along the root path | Path Sum III |
| **Lowest common ancestor** | Return a node if it's found in a subtree | LCA of a Binary Tree |
| **Construct from traversals** | Root from pre-order, split by in-order index | Construct from Preorder and Inorder |
| **Serialise / deserialise** | Pre-order with null markers | Serialize and Deserialize Binary Tree |

## 7. Code template (Python)

```python
from collections import deque


class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right


# ---------- Helpers: LeetCode-style level-order list ↔ tree ----------
def build(values):
    if not values or values[0] is None:
        return None
    root = TreeNode(values[0])
    q, i = deque([root]), 1
    while q and i < len(values):
        node = q.popleft()
        if i < len(values) and values[i] is not None:
            node.left = TreeNode(values[i]); q.append(node.left)
        i += 1
        if i < len(values) and values[i] is not None:
            node.right = TreeNode(values[i]); q.append(node.right)
        i += 1
    return root


# ---------- Depth-first traversals ----------
def preorder(root):
    return [root.val] + preorder(root.left) + preorder(root.right) if root else []


def inorder(root):
    return inorder(root.left) + [root.val] + inorder(root.right) if root else []


def postorder(root):
    return postorder(root.left) + postorder(root.right) + [root.val] if root else []


def preorder_iter(root):
    out, stack = [], [root] if root else []
    while stack:
        node = stack.pop()
        out.append(node.val)
        if node.right: stack.append(node.right)   # push right first so left is processed first
        if node.left:  stack.append(node.left)
    return out


def inorder_iter(root):
    out, stack, cur = [], [], root
    while cur or stack:
        while cur:                                  # go as far left as possible
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()
        out.append(cur.val)
        cur = cur.right
    return out


def postorder_iter(root):
    out, stack = [], [root] if root else []
    while stack:                                    # Node → Right → Left, then reverse
        node = stack.pop()
        out.append(node.val)
        if node.left:  stack.append(node.left)
        if node.right: stack.append(node.right)
    return out[::-1]


# ---------- Breadth-first: level order ----------
def level_order(root):
    if not root:
        return []
    res, q = [], deque([root])
    while q:
        level = []
        for _ in range(len(q)):
            node = q.popleft()
            level.append(node.val)
            if node.left:  q.append(node.left)
            if node.right: q.append(node.right)
        res.append(level)
    return res


def right_side_view(root):
    return [level[-1] for level in level_order(root)]


# ---------- Bottom-up ----------
def max_depth(root):
    return 0 if not root else 1 + max(max_depth(root.left), max_depth(root.right))


def is_balanced(root):
    def height(node):                    # returns -1 if unbalanced
        if not node:
            return 0
        lh, rh = height(node.left), height(node.right)
        if lh < 0 or rh < 0 or abs(lh - rh) > 1:
            return -1
        return 1 + max(lh, rh)
    return height(root) >= 0


def diameter(root):
    best = 0

    def height(node):
        nonlocal best
        if not node:
            return 0
        lh, rh = height(node.left), height(node.right)
        best = max(best, lh + rh)        # the longest path through this node (in edges)
        return 1 + max(lh, rh)

    height(root)
    return best


def max_path_sum(root):
    best = float("-inf")

    def gain(node):                      # the best downward path sum starting at node
        nonlocal best
        if not node:
            return 0
        left, right = max(gain(node.left), 0), max(gain(node.right), 0)
        best = max(best, node.val + left + right)
        return node.val + max(left, right)

    gain(root)
    return best


# ---------- Top-down ----------
def has_path_sum(root, target):
    if not root:
        return False
    if not root.left and not root.right:
        return root.val == target
    rest = target - root.val
    return has_path_sum(root.left, rest) or has_path_sum(root.right, rest)


def count_good_nodes(root, best=float("-inf")):
    if not root:
        return 0
    good = 1 if root.val >= best else 0
    best = max(best, root.val)
    return good + count_good_nodes(root.left, best) + count_good_nodes(root.right, best)


# ---------- Two-tree recursion and modification ----------
def is_same(a, b):
    if not a or not b:
        return a is b
    return a.val == b.val and is_same(a.left, b.left) and is_same(a.right, b.right)


def is_symmetric(root):
    def mirror(a, b):
        if not a or not b:
            return a is b
        return a.val == b.val and mirror(a.left, b.right) and mirror(a.right, b.left)
    return mirror(root.left, root.right) if root else True


def invert(root):
    if root:
        root.left, root.right = invert(root.right), invert(root.left)
    return root


# ---------- Lowest common ancestor ----------
def lca(root, p, q):
    if not root or root is p or root is q:
        return root
    left, right = lca(root.left, p, q), lca(root.right, p, q)
    if left and right:
        return root                      # p and q are on different sides
    return left or right


# ---------- Construct from pre-order + in-order ----------
def build_from_pre_in(pre, ino):
    index = {v: i for i, v in enumerate(ino)}
    it = iter(pre)

    def go(lo, hi):                      # builds the subtree for ino[lo..hi]
        if lo > hi:
            return None
        val = next(it)
        node = TreeNode(val)
        node.left = go(lo, index[val] - 1)
        node.right = go(index[val] + 1, hi)
        return node

    return go(0, len(ino) - 1)


# ---------- Serialise / deserialise (pre-order with '#' for null) ----------
def serialize(root):
    out = []

    def go(node):
        if not node:
            out.append("#"); return
        out.append(str(node.val))
        go(node.left); go(node.right)

    go(root)
    return ",".join(out)


def deserialize(data):
    vals = iter(data.split(","))

    def go():
        v = next(vals)
        if v == "#":
            return None
        node = TreeNode(int(v))
        node.left, node.right = go(), go()
        return node

    return go()


if __name__ == "__main__":
    root = build([1, 2, 3, 4, 5, None, 6])
    assert preorder(root) == preorder_iter(root) == [1, 2, 4, 5, 3, 6]
    assert inorder(root) == inorder_iter(root) == [4, 2, 5, 1, 3, 6]
    assert postorder(root) == postorder_iter(root) == [4, 5, 2, 6, 3, 1]
    assert level_order(root) == [[1], [2, 3], [4, 5, 6]]
    assert right_side_view(root) == [1, 3, 6]

    assert max_depth(root) == 3 and max_depth(None) == 0
    assert is_balanced(root) and not is_balanced(build([1, 2, None, 3]))
    assert diameter(root) == 4                       # 4 → 2 → 1 → 3 → 6
    assert max_path_sum(build([-10, 9, 20, None, None, 15, 7])) == 42
    assert has_path_sum(root, 7) and not has_path_sum(root, 5)  # 1 → 2 → 4 = 7
    assert count_good_nodes(build([3, 1, 4, 3, None, 1, 5])) == 4

    assert is_same(root, build([1, 2, 3, 4, 5, None, 6]))
    assert is_symmetric(build([1, 2, 2, 3, 4, 4, 3])) and not is_symmetric(root)
    assert level_order(invert(build([4, 2, 7, 1, 3, 6, 9]))) == [[4], [7, 2], [9, 6, 3, 1]]

    p, q = root.left.left, root.left.right           # nodes 4 and 5
    assert lca(root, p, q).val == 2 and lca(root, p, root.right.right).val == 1

    t = build_from_pre_in([3, 9, 20, 15, 7], [9, 3, 15, 20, 7])
    assert level_order(t) == [[3], [9, 20], [15, 7]]
    assert serialize(deserialize(serialize(root))) == serialize(root) == "1,2,4,#,#,5,#,#,3,#,6,#,#"
    print("all binary tree examples passed")
```

## 8. Pitfalls & edge cases

- **An empty tree (`root is None`).** Check it first in every function.
- **A single node,** and leaves vs `None` children. "Leaf" means **both** children are `None`. Path Sum must stop at leaves, not at `None`.
- **Height conventions.** Edges vs nodes differ by 1. Diameter is usually counted in **edges**.
- **Skewed trees** → recursion depth n → `RecursionError` beyond about 1000 nodes. Use iterative versions or raise the limit carefully.
- **Level-order:** capture `len(q)` **before** the inner loop, or the levels blur together.
- **Global answers with nested functions:** use `nonlocal` (or a list or attribute) to update outer variables.
- **Negative values** in path-sum problems. You can't prune early just because the sum went over the target. In max path sum, use `max(gain, 0)` to drop negative branches.
- **Comparing nodes:** use `is` for identity (LCA), `==` on `.val` for values.
- **Duplicates** break the uniqueness of construct-from-traversals.
- **Mutating vs returning:** `invert` changes the tree in place. Know whether the caller expects a new tree.

## 9. Quick revision (cheat sheet)

- Binary tree: each node has ≤ 2 children. Height O(log n) if balanced, O(n) if skewed.
- **Pre** (N L R) → copy/serialise. **In** (L N R) → sorted order in a BST. **Post** (L R N) → children first. **Level** → queue, levels.
- DFS: O(n) time, O(h) space. BFS: O(n) time, O(w) space.
- Iterative: pre-order with a stack (push right then left). In-order: "go left, pop, go right". Post-order: reversed N R L.
- **Bottom-up** (return values): height, balanced, diameter. **Top-down** (parameters): depth, path sums.
- "Return one thing, update a global": diameter, max path sum.
- LCA: return the node when found. If both sides return something, the current node is the LCA.
- Pre-order + in-order → a unique tree (distinct values). Serialise with null markers.
- Always test: empty, single node, skewed left, skewed right, perfect tree, negative values.
