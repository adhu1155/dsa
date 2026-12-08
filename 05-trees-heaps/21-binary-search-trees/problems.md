# 21 · Binary Search Trees (BST) — Practice Problems

> **Stage:** 05 Trees & Heaps · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

For each problem, ask: *Can I use the BST property to skip half the tree?* and *Does in-order (sorted) traversal make this easy?*
Convert Sorted Array to BST is in topic 19.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 700 · Search in a Binary Search Tree | Easy | Walk down | [LeetCode](https://leetcode.com/problems/search-in-a-binary-search-tree/) | ⬜ | | Write it iteratively |
| 2 | 938 · Range Sum of BST | Easy | Prune by range | [LeetCode](https://leetcode.com/problems/range-sum-of-bst/) | ⬜ | | |
| 3 | 530 · Minimum Absolute Difference in BST | Easy | In-order = sorted | [LeetCode](https://leetcode.com/problems/minimum-absolute-difference-in-bst/) | ⬜ | | |
| 4 | 501 · Find Mode in Binary Search Tree | Easy | In-order with run counting | [LeetCode](https://leetcode.com/problems/find-mode-in-binary-search-tree/) | ⬜ | | Follow-up: O(1) extra space |
| 5 | 653 · Two Sum IV - Input is a BST | Easy | In-order + two pointers (or a set) | [LeetCode](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/) | ⬜ | | |
| 6 | 701 · Insert into a Binary Search Tree | Medium | Walk down + attach | [LeetCode](https://leetcode.com/problems/insert-into-a-binary-search-tree/) | ⬜ | | |
| 7 | 450 · Delete Node in a BST | Medium | Three delete cases | [LeetCode](https://leetcode.com/problems/delete-node-in-a-bst/) | ⬜ | | Must know |
| 8 | 98 · Validate Binary Search Tree | Medium | Bounds passed down | [LeetCode](https://leetcode.com/problems/validate-binary-search-tree/) | ⬜ | | The classic trap |
| 9 | 235 · Lowest Common Ancestor of a Binary Search Tree | Medium | Walk until p and q split | [LeetCode](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | ⬜ | | Compare with 236 in topic 20 |
| 10 | 230 · Kth Smallest Element in a BST | Medium | Iterative in-order | [LeetCode](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | ⬜ | | |
| 11 | 173 · Binary Search Tree Iterator | Medium | Stack of the left spine | [LeetCode](https://leetcode.com/problems/binary-search-tree-iterator/) | ⬜ | | |
| 12 | 538 · Convert BST to Greater Tree | Medium | Reverse in-order | [LeetCode](https://leetcode.com/problems/convert-bst-to-greater-tree/) | ⬜ | | |
| 13 | 669 · Trim a Binary Search Tree | Medium | Prune by range | [LeetCode](https://leetcode.com/problems/trim-a-binary-search-tree/) | ⬜ | | |
| 14 | 1382 · Balance a Binary Search Tree | Medium | In-order → build balanced | [LeetCode](https://leetcode.com/problems/balance-a-binary-search-tree/) | ⬜ | | Bridge to topic 22 |
| 15 | 99 · Recover Binary Search Tree | Medium | In-order, find 2 misplaced nodes | [LeetCode](https://leetcode.com/problems/recover-binary-search-tree/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>3 · Minimum Absolute Difference</summary>

The in-order traversal is sorted, so the minimum difference is between **consecutive** values. Track the previous value during the traversal.
</details>

<details><summary>4 · Find Mode</summary>

Equal values are consecutive in in-order. Count the current run length, and update the best count and its values when a run ends.
</details>

<details><summary>5 · Two Sum IV</summary>

Either use a set while traversing (O(n) space), or take the in-order list and run two pointers. Advanced: use a forward and a backward BST iterator, which takes O(h) space.
</details>

<details><summary>7 · Delete Node in a BST</summary>

Found the key? No left child → return the right one. No right child → return the left one. Both → copy the value of the minimum of the right subtree, then delete that value from the right subtree.
</details>

<details><summary>8 · Validate BST</summary>

Recurse with `(low, high)`. Going left sets `high = node.val`, going right sets `low = node.val`. The values must be **strictly** inside the bounds.
</details>

<details><summary>12 · Convert BST to Greater Tree</summary>

Traverse right → node → left (descending order), keeping a running sum. Add the running sum to each node.
</details>

<details><summary>13 · Trim a BST</summary>

If `node.val < low`, the whole left subtree is too small, so return `trim(node.right)`. If `node.val > high`, return `trim(node.left)`. Otherwise trim both children and keep the node.
</details>

<details><summary>15 · Recover BST</summary>

In the in-order sequence, find the places where `prev > cur`. The first such `prev` and the last such `cur` are the two swapped nodes. Swap their values back.
</details>
