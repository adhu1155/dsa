# 12 · Recursion — Practice Problems

> **Stage:** 03 Core Techniques · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Solve **every** problem here **recursively**, even if you know a loop solution. For each one, write down:
1. What does the function return, in one sentence?
2. What's the base case?
3. How do you combine the smaller answers?
4. What are the time and space costs, including the stack?

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | R1 · Sum, max and count of a list | Easy | Index-based recursion | [↓](#r1--sum-max-and-count-of-a-list) | ⬜ | | No slicing |
| 2 | 509 · Fibonacci Number | Easy | Binary recursion → memo | [LeetCode](https://leetcode.com/problems/fibonacci-number/) | ⬜ | | Do naive, then memoized |
| 3 | 1137 · N-th Tribonacci Number | Easy | Memoized recursion | [LeetCode](https://leetcode.com/problems/n-th-tribonacci-number/) | ⬜ | | |
| 4 | 70 · Climbing Stairs | Easy | Memoized recursion | [LeetCode](https://leetcode.com/problems/climbing-stairs/) | ⬜ | | Revisit in topic 38 |
| 5 | 326 · Power of Three | Easy | Linear reduction | [LeetCode](https://leetcode.com/problems/power-of-three/) | ⬜ | | |
| 6 | 344 · Reverse String | Easy | Recursion on two indices | [LeetCode](https://leetcode.com/problems/reverse-string/) | ⬜ | | Recursive version this time |
| 7 | 206 · Reverse Linked List | Easy | Recursion on linked lists | [LeetCode](https://leetcode.com/problems/reverse-linked-list/) | ⬜ | | Recursive version this time |
| 8 | 21 · Merge Two Sorted Lists | Easy | Recursion on linked lists | [LeetCode](https://leetcode.com/problems/merge-two-sorted-lists/) | ⬜ | | Recursive version this time |
| 9 | R2 · Flatten a nested list | Easy | Recursion on structure | [↓](#r2--flatten-a-nested-list) | ⬜ | | |
| 10 | 50 · Pow(x, n) | Medium | Halving | [LeetCode](https://leetcode.com/problems/powx-n/) | ⬜ | | Handle negative n |
| 11 | 24 · Swap Nodes in Pairs | Medium | Recursion on linked lists | [LeetCode](https://leetcode.com/problems/swap-nodes-in-pairs/) | ⬜ | | |
| 12 | 779 · K-th Symbol in Grammar | Medium | Recursive pattern | [LeetCode](https://leetcode.com/problems/k-th-symbol-in-grammar/) | ⬜ | | |
| 13 | R3 · Tower of Hanoi | Medium | Recursive pattern | [↓](#r3--tower-of-hanoi) | ⬜ | | |
| 14 | 1922 · Count Good Numbers | Medium | Halving (modular fast power) | [LeetCode](https://leetcode.com/problems/count-good-numbers/) | ⬜ | | |
| 15 | 241 · Different Ways to Add Parentheses | Medium | Divide by an operator | [LeetCode](https://leetcode.com/problems/different-ways-to-add-parentheses/) | ⬜ | | |
| 16 | 78 · Subsets | Medium | Choose / don't choose | [LeetCode](https://leetcode.com/problems/subsets/) | ⬜ | | Preview of topic 36 |
| 17 | 22 · Generate Parentheses | Medium | Choose with constraints | [LeetCode](https://leetcode.com/problems/generate-parentheses/) | ⬜ | | Preview of topic 36 |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### R1 · Sum, max and count of a list

Write three recursive functions, `rec_sum(nums, i)`, `rec_max(nums, i)` and `rec_count(nums, target, i)`, **without slicing**.
Then explain why `rec_sum(nums[1:])` would be O(n²).

### R2 · Flatten a nested list

`flatten([1, [2, [3, [4]], 5], [], 6])` should return `[1, 2, 3, 4, 5, 6]`.
Write it recursively, then rewrite it **iteratively with an explicit stack**, and compare your versions with the ones in [notes.md](notes.md#7-code-template-python).

### R3 · Tower of Hanoi

Move `n` disks from peg A to peg C using peg B. You may only move one disk at a time, and a disk can never sit on a smaller one. Return the list of moves.
- How many moves does `n` disks take? Prove it with the recurrence `T(n) = 2·T(n−1) + 1`.
- What is the time complexity?

---

## Hints (open only when stuck)

<details><summary>5 · Power of Three</summary>

Base cases: `n == 1` → True, and `n <= 0` or `n % 3 != 0` → False. Otherwise recurse on `n // 3`.
</details>

<details><summary>7 · Reverse Linked List (recursive)</summary>

Reverse the rest of the list first (`new_head = f(head.next)`). Then `head.next.next = head` and `head.next = None`. Return `new_head`.
</details>

<details><summary>8 · Merge Two Sorted Lists (recursive)</summary>

If `a.val <= b.val`, then `a.next = merge(a.next, b)` and return `a`. Otherwise do the same with `b`. Base case: either list is empty, so return the other one.
</details>

<details><summary>10 · Pow(x, n)</summary>

`half = pow(x, n // 2)`. If n is even return `half * half`, otherwise `half * half * x`. For negative n, compute `1 / pow(x, -n)`.
</details>

<details><summary>12 · K-th Symbol in Grammar</summary>

Row n is row n−1 followed by its complement. If `k` is in the first half, the answer is the same as `(n-1, k)`. If it's in the second half, it's the **flip** of `(n-1, k - half)`.
</details>

<details><summary>13 · Tower of Hanoi</summary>

Move the top `n-1` disks to the spare peg, move the biggest disk to the target, then move the `n-1` disks onto it. That takes `2ⁿ − 1` moves, so it's O(2ⁿ).
</details>

<details><summary>14 · Count Good Numbers</summary>

Even positions have 5 choices and odd positions have 4. The answer is `5^ceil(n/2) · 4^floor(n/2) mod (10⁹+7)`. Write your own recursive fast power with the modulus applied at every step.
</details>

<details><summary>15 · Different Ways to Add Parentheses</summary>

For each operator, split the expression into left and right parts, recursively get all results for each side, and combine every pair. Base case: the expression is a plain number. Memoize on the substring.
</details>

<details><summary>17 · Generate Parentheses</summary>

Recurse with `(open_count, close_count)`. You can add `(` if `open < n`, and `)` if `close < open`. Stop when the length is `2n`.
</details>
