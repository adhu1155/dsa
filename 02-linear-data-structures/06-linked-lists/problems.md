# 06 · Linked Lists — Practice Problems

> **Stage:** 02 Linear Data Structures · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

**Draw the pointers on paper** before coding. Most linked list bugs are lost or misordered pointers.
Test every solution with an empty list, 1 node, 2 nodes, and both even and odd lengths.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 206 · Reverse Linked List | Easy | Iterative reversal | [LeetCode](https://leetcode.com/problems/reverse-linked-list/) | ⬜ | | Also try recursive |
| 2 | 21 · Merge Two Sorted Lists | Easy | Dummy head + merge | [LeetCode](https://leetcode.com/problems/merge-two-sorted-lists/) | ⬜ | | |
| 3 | 876 · Middle of the Linked List | Easy | Fast & slow | [LeetCode](https://leetcode.com/problems/middle-of-the-linked-list/) | ⬜ | | |
| 4 | 141 · Linked List Cycle | Easy | Fast & slow (Floyd) | [LeetCode](https://leetcode.com/problems/linked-list-cycle/) | ⬜ | | O(1) space |
| 5 | 83 · Remove Duplicates from Sorted List | Easy | Pointer skipping | [LeetCode](https://leetcode.com/problems/remove-duplicates-from-sorted-list/) | ⬜ | | |
| 6 | 203 · Remove Linked List Elements | Easy | Dummy head | [LeetCode](https://leetcode.com/problems/remove-linked-list-elements/) | ⬜ | | |
| 7 | 160 · Intersection of Two Linked Lists | Easy | Two-pass alignment | [LeetCode](https://leetcode.com/problems/intersection-of-two-linked-lists/) | ⬜ | | |
| 8 | 234 · Palindrome Linked List | Easy | Split → reverse → compare | [LeetCode](https://leetcode.com/problems/palindrome-linked-list/) | ⬜ | | O(1) space |
| 9 | 707 · Design Linked List | Medium | Build it yourself | [LeetCode](https://leetcode.com/problems/design-linked-list/) | ⬜ | | Singly, then doubly |
| 10 | 19 · Remove Nth Node From End of List | Medium | Gap pointer | [LeetCode](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | ⬜ | | One pass |
| 11 | 2 · Add Two Numbers | Medium | Carry propagation | [LeetCode](https://leetcode.com/problems/add-two-numbers/) | ⬜ | | |
| 12 | 142 · Linked List Cycle II | Medium | Floyd phase 2 | [LeetCode](https://leetcode.com/problems/linked-list-cycle-ii/) | ⬜ | | |
| 13 | 143 · Reorder List | Medium | Split → reverse → merge | [LeetCode](https://leetcode.com/problems/reorder-list/) | ⬜ | | |
| 14 | 138 · Copy List with Random Pointer | Medium | Hash map old → new | [LeetCode](https://leetcode.com/problems/copy-list-with-random-pointer/) | ⬜ | | |
| 15 | 146 · LRU Cache | Medium | Hash map + doubly linked list | [LeetCode](https://leetcode.com/problems/lru-cache/) | ⬜ | | Very common interview question |
| 16 | 25 · Reverse Nodes in k-Group | Hard | Reversal in segments | [LeetCode](https://leetcode.com/problems/reverse-nodes-in-k-group/) | ⬜ | | |
| 17 | 23 · Merge k Sorted Lists | Hard | Merge + heap | [LeetCode](https://leetcode.com/problems/merge-k-sorted-lists/) | ⬜ | | Revisit after topic 23 Heaps |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>7 · Intersection of Two Linked Lists</summary>

Walk pointer `a` through list A and then list B, and pointer `b` through list B and then list A. Both walk `lenA + lenB` steps, so they meet at the intersection node, or both reach `None` at the same time if there isn't one.
</details>

<details><summary>8 · Palindrome Linked List</summary>

Find the middle with fast and slow pointers, reverse the second half, and compare it node by node with the first half.
</details>

<details><summary>10 · Remove Nth Node From End</summary>

Start both pointers at a dummy node. Move `fast` n + 1 steps, then move both until `fast` is `None`. `slow` now sits just before the node to remove.
</details>

<details><summary>11 · Add Two Numbers</summary>

The digits are stored in reverse, so add from the head: `total = a + b + carry`, write `total % 10`, and carry `total // 10`. Don't forget a final carry of 1.
</details>

<details><summary>12 · Linked List Cycle II</summary>

After `slow` and `fast` meet, move one of them back to the head. Then move both **one step at a time**. They meet at the cycle start. (Why: the distance from the head to the start equals the distance from the meeting point to the start, measured around the cycle.)
</details>

<details><summary>13 · Reorder List</summary>

Three steps: (1) find the middle, (2) reverse the second half and cut the first half off at the middle, (3) alternately merge the nodes of the two halves.
</details>

<details><summary>14 · Copy List with Random Pointer</summary>

First pass: create a copy of each node and store `old → new` in a dict. Second pass: set `new.next = map[old.next]` and `new.random = map[old.random]`. There's also an O(1)-space trick: interleave the copies between the original nodes.
</details>

<details><summary>16 · Reverse Nodes in k-Group</summary>

Using a dummy node, check whether k nodes remain. If they do, reverse exactly those k nodes, reconnect the previous group's tail to the new head, and move on. Leave a final group with fewer than k nodes as it is.
</details>
