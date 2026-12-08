# 05 · Hash Maps / Hash Sets — Practice Problems

> **Stage:** 01 Foundations · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

For each problem, first write (or at least describe) the **brute-force** solution and its complexity, then use a hash map or set to make it faster.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 217 · Contains Duplicate | Easy | Seen set | [LeetCode](https://leetcode.com/problems/contains-duplicate/) | ⬜ | | |
| 2 | 1 · Two Sum | Easy | Complement lookup | [LeetCode](https://leetcode.com/problems/two-sum/) | ⬜ | | The classic |
| 3 | 242 · Valid Anagram | Easy | Frequency count | [LeetCode](https://leetcode.com/problems/valid-anagram/) | ⬜ | | |
| 4 | 383 · Ransom Note | Easy | Frequency count | [LeetCode](https://leetcode.com/problems/ransom-note/) | ⬜ | | |
| 5 | 1512 · Number of Good Pairs | Easy | Count while iterating | [LeetCode](https://leetcode.com/problems/number-of-good-pairs/) | ⬜ | | |
| 6 | 349 · Intersection of Two Arrays | Easy | Set operations | [LeetCode](https://leetcode.com/problems/intersection-of-two-arrays/) | ⬜ | | |
| 7 | 205 · Isomorphic Strings | Easy | Two-map bijection | [LeetCode](https://leetcode.com/problems/isomorphic-strings/) | ⬜ | | |
| 8 | 290 · Word Pattern | Easy | Two-map bijection | [LeetCode](https://leetcode.com/problems/word-pattern/) | ⬜ | | |
| 9 | 202 · Happy Number | Easy | Seen set (cycle detection) | [LeetCode](https://leetcode.com/problems/happy-number/) | ⬜ | | |
| 10 | 706 · Design HashMap | Easy | Build it yourself (chaining) | [LeetCode](https://leetcode.com/problems/design-hashmap/) | ⬜ | | Don't use `dict` |
| 11 | 49 · Group Anagrams | Medium | Group by canonical key | [LeetCode](https://leetcode.com/problems/group-anagrams/) | ⬜ | | |
| 12 | 347 · Top K Frequent Elements | Medium | Count + bucket by frequency | [LeetCode](https://leetcode.com/problems/top-k-frequent-elements/) | ⬜ | | Aim for O(n) |
| 13 | 36 · Valid Sudoku | Medium | Tuple keys / sets per unit | [LeetCode](https://leetcode.com/problems/valid-sudoku/) | ⬜ | | |
| 14 | 128 · Longest Consecutive Sequence | Medium | Set + sequence start | [LeetCode](https://leetcode.com/problems/longest-consecutive-sequence/) | ⬜ | | Must be O(n) |
| 15 | 380 · Insert Delete GetRandom O(1) | Medium | Map + array combo | [LeetCode](https://leetcode.com/problems/insert-delete-getrandom-o1/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>2 · Two Sum</summary>

Store `value → index` as you go. For each `x`, check whether `target - x` is already stored **before** inserting `x`.
</details>

<details><summary>5 · Number of Good Pairs</summary>

When you see a value for the k-th time, it forms `k - 1` new pairs with the earlier copies. Add `count[x]` to the answer before incrementing it.
</details>

<details><summary>9 · Happy Number</summary>

Repeatedly replace n with the sum of the squares of its digits. If you see a number again, you're in a cycle → not happy. (Topic 06 shows an O(1)-space alternative with fast and slow pointers.)
</details>

<details><summary>12 · Top K Frequent Elements</summary>

Count with `Counter`, then make `buckets[freq] = [nums with that freq]`. Walk the buckets from the highest frequency down until you have k numbers. That's O(n) with no sorting.
</details>

<details><summary>13 · Valid Sudoku</summary>

Use one set per row, per column and per 3×3 box. The box index is `(r // 3, c // 3)`. Or use a single set of tuples like `("row", r, d)`, `("col", c, d)`, `("box", r // 3, c // 3, d)`.
</details>

<details><summary>14 · Longest Consecutive Sequence</summary>

Put everything in a set. Only start counting from `x` if `x - 1` is **not** in the set, which means `x` is the start of a sequence. Then count up.
</details>

<details><summary>15 · Insert Delete GetRandom O(1)</summary>

Keep a list of values (for `random.choice`) and a dict `value → index in list`. To delete, swap the element with the **last** element, update that element's index, then pop from the end.
</details>
