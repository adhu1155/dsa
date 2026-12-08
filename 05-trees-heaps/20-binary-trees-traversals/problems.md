# 20 · Binary Trees & Traversals — Practice Problems

> **Stage:** 05 Trees & Heaps · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Before coding, decide: **top-down** (pass info down as parameters) or **bottom-up** (return info up)? **DFS** or **BFS**?
Write the traversals (1–3) both recursively **and** iteratively.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 144 · Binary Tree Preorder Traversal | Easy | DFS (recursive + iterative) | [LeetCode](https://leetcode.com/problems/binary-tree-preorder-traversal/) | ⬜ | | |
| 2 | 94 · Binary Tree Inorder Traversal | Easy | DFS (recursive + iterative) | [LeetCode](https://leetcode.com/problems/binary-tree-inorder-traversal/) | ⬜ | | |
| 3 | 145 · Binary Tree Postorder Traversal | Easy | DFS (recursive + iterative) | [LeetCode](https://leetcode.com/problems/binary-tree-postorder-traversal/) | ⬜ | | |
| 4 | 104 · Maximum Depth of Binary Tree | Easy | Bottom-up | [LeetCode](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | ⬜ | | |
| 5 | 100 · Same Tree | Easy | Two-tree recursion | [LeetCode](https://leetcode.com/problems/same-tree/) | ⬜ | | |
| 6 | 226 · Invert Binary Tree | Easy | Modify the structure | [LeetCode](https://leetcode.com/problems/invert-binary-tree/) | ⬜ | | |
| 7 | 101 · Symmetric Tree | Easy | Two-tree recursion (mirror) | [LeetCode](https://leetcode.com/problems/symmetric-tree/) | ⬜ | | |
| 8 | 112 · Path Sum | Easy | Top-down | [LeetCode](https://leetcode.com/problems/path-sum/) | ⬜ | | |
| 9 | 543 · Diameter of Binary Tree | Easy | Return the height, update a global | [LeetCode](https://leetcode.com/problems/diameter-of-binary-tree/) | ⬜ | | |
| 10 | 110 · Balanced Binary Tree | Easy | Bottom-up with a sentinel | [LeetCode](https://leetcode.com/problems/balanced-binary-tree/) | ⬜ | | |
| 11 | 572 · Subtree of Another Tree | Easy | Two-tree recursion | [LeetCode](https://leetcode.com/problems/subtree-of-another-tree/) | ⬜ | | |
| 12 | 102 · Binary Tree Level Order Traversal | Medium | BFS by levels | [LeetCode](https://leetcode.com/problems/binary-tree-level-order-traversal/) | ⬜ | | The core BFS template |
| 13 | 199 · Binary Tree Right Side View | Medium | BFS (last of each level) | [LeetCode](https://leetcode.com/problems/binary-tree-right-side-view/) | ⬜ | | |
| 14 | 103 · Binary Tree Zigzag Level Order Traversal | Medium | BFS + alternate direction | [LeetCode](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) | ⬜ | | |
| 15 | 1448 · Count Good Nodes in Binary Tree | Medium | Top-down max so far | [LeetCode](https://leetcode.com/problems/count-good-nodes-in-binary-tree/) | ⬜ | | |
| 16 | 113 · Path Sum II | Medium | Path collection (backtracking) | [LeetCode](https://leetcode.com/problems/path-sum-ii/) | ⬜ | | |
| 17 | 236 · Lowest Common Ancestor of a Binary Tree | Medium | LCA | [LeetCode](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | ⬜ | | Very common in interviews |
| 18 | 105 · Construct Binary Tree from Preorder and Inorder Traversal | Medium | Construct from traversals | [LeetCode](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | ⬜ | | |
| 19 | 437 · Path Sum III | Medium | Prefix sums on paths | [LeetCode](https://leetcode.com/problems/path-sum-iii/) | ⬜ | | Uses topic 11 |
| 20 | 124 · Binary Tree Maximum Path Sum | Hard | Return the gain, update a global | [LeetCode](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | ⬜ | | Classic hard problem |
| 21 | 297 · Serialize and Deserialize Binary Tree | Hard | Pre-order with null markers | [LeetCode](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>2 · Inorder (iterative)</summary>

`while cur or stack`: push `cur` and go left until `cur` is `None`, pop a node and visit it, then set `cur = node.right`.
</details>

<details><summary>9 · Diameter of Binary Tree</summary>

The longest path through a node is `height(left) + height(right)`. Return the height upwards, and update a global `best` at every node. The longest path doesn't have to pass through the root.
</details>

<details><summary>10 · Balanced Binary Tree</summary>

Return the height, or −1 to signal "unbalanced". Propagate −1 upwards immediately. That's O(n) total, instead of O(n²) from calling `height()` separately at every node.
</details>

<details><summary>11 · Subtree of Another Tree</summary>

At every node of `root`, check `is_same(node, subRoot)`. That's O(m·n). Faster: serialise both trees with null markers and check substring containment.
</details>

<details><summary>15 · Count Good Nodes</summary>

Pass the maximum value seen on the path from the root down. A node is good if `node.val >= max_so_far`.
</details>

<details><summary>16 · Path Sum II</summary>

Keep a `path` list: append on the way down, record a **copy** at a leaf whose sum matches, then pop on the way back up.
</details>

<details><summary>17 · Lowest Common Ancestor</summary>

If the current node is `None`, `p` or `q`, return it. Recurse left and right. If both sides return something, the current node is the LCA. Otherwise return whichever side isn't `None`.
</details>

<details><summary>18 · Construct from Preorder and Inorder</summary>

The next pre-order value is the root. Its index in the in-order list splits the left and right subtrees. Use a dict `value → in-order index` for O(1) lookups, and an iterator over the pre-order list.
</details>

<details><summary>19 · Path Sum III</summary>

DFS with a running sum and a counter of the prefix sums on the **current root path** (starting with `{0: 1}`). At each node, add `count[cur - target]`. Increment `count[cur]` before recursing and decrement it after.
</details>

<details><summary>20 · Binary Tree Maximum Path Sum</summary>

`gain(node)` = `node.val + max(gain(left), gain(right), 0)` is the best path going **down** from the node. The best path **through** the node is `node.val + max(gain(left), 0) + max(gain(right), 0)`. Update a global with it.
</details>
