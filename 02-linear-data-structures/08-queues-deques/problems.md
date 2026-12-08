# 08 · Queues / Deques — Practice Problems

> **Stage:** 02 Linear Data Structures · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Use `collections.deque` for every problem unless the problem asks you to build the structure yourself.
Problem 12 is a short preview of BFS, which you'll study properly in topic 26.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 933 · Number of Recent Calls | Easy | Sliding window over time | [LeetCode](https://leetcode.com/problems/number-of-recent-calls/) | ⬜ | | |
| 2 | 232 · Implement Queue using Stacks | Easy | Two stacks | [LeetCode](https://leetcode.com/problems/implement-queue-using-stacks/) | ⬜ | | Also in topic 02 |
| 3 | 2073 · Time Needed to Buy Tickets | Easy | Round-robin simulation | [LeetCode](https://leetcode.com/problems/time-needed-to-buy-tickets/) | ⬜ | | Then find an O(n) formula |
| 4 | 1700 · Number of Students Unable to Eat Lunch | Easy | Queue simulation / counting | [LeetCode](https://leetcode.com/problems/number-of-students-unable-to-eat-lunch/) | ⬜ | | |
| 5 | 622 · Design Circular Queue | Medium | Ring buffer | [LeetCode](https://leetcode.com/problems/design-circular-queue/) | ⬜ | | Don't use deque |
| 6 | 641 · Design Circular Deque | Medium | Ring buffer, both ends | [LeetCode](https://leetcode.com/problems/design-circular-deque/) | ⬜ | | |
| 7 | 1823 · Find the Winner of the Circular Game | Medium | Round-robin (Josephus) | [LeetCode](https://leetcode.com/problems/find-the-winner-of-the-circular-game/) | ⬜ | | |
| 8 | 649 · Dota2 Senate | Medium | Two queues, round-robin | [LeetCode](https://leetcode.com/problems/dota2-senate/) | ⬜ | | |
| 9 | 950 · Reveal Cards In Increasing Order | Medium | Reverse simulation | [LeetCode](https://leetcode.com/problems/reveal-cards-in-increasing-order/) | ⬜ | | |
| 10 | 1670 · Design Front Middle Back Queue | Medium | Two balanced deques | [LeetCode](https://leetcode.com/problems/design-front-middle-back-queue/) | ⬜ | | |
| 11 | 239 · Sliding Window Maximum | Hard | Monotonic deque | [LeetCode](https://leetcode.com/problems/sliding-window-maximum/) | ⬜ | | Very important pattern |
| 12 | 994 · Rotting Oranges | Medium | Multi-source BFS | [LeetCode](https://leetcode.com/problems/rotting-oranges/) | ⬜ | | BFS preview, revisit in topic 26 |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>3 · Time Needed to Buy Tickets</summary>

Simulate with a deque of `(index, tickets_left)`. For O(n) without a queue: person `i` (before or at k) contributes `min(tickets[i], tickets[k])`, and anyone after k contributes `min(tickets[i], tickets[k] - 1)`.
</details>

<details><summary>4 · Students Unable to Eat Lunch</summary>

The order of the students in line doesn't actually matter. Count how many prefer each sandwich type, then serve sandwiches from the top of the stack until nobody left wants the top sandwich.
</details>

<details><summary>5 · Design Circular Queue</summary>

Use an array plus `head` and `size`. The rear index is `(head + size - 1) % k`, and the next write goes to `(head + size) % k`. Keeping `size` makes "full" and "empty" easy to tell apart.
</details>

<details><summary>8 · Dota2 Senate</summary>

Put the indices of Radiant senators in one queue and Dire senators in another. Compare the two fronts: the smaller index acts first and bans the other, then re-joins its queue with index `+ n` (its next round). The side whose queue empties first loses.
</details>

<details><summary>9 · Reveal Cards In Increasing Order</summary>

Sort the deck. Simulate the reveal process on a deque of **positions** `0..n-1`: take the front position and give it the next smallest card, then move the following position to the back. Repeat.
</details>

<details><summary>10 · Design Front Middle Back Queue</summary>

Keep two deques, `left` and `right`, and pick one balance rule, for example `len(right) == len(left)` or `len(right) == len(left) + 1`. **Rebalance after every operation** by moving one element across the boundary. The middle is then always at the end of `left` or the start of `right`.
</details>

<details><summary>11 · Sliding Window Maximum</summary>

Keep a deque of indices with decreasing values. Pop from the back while the value there is ≤ the new value, pop the front once it's outside the window, and read the max from the front.
</details>

<details><summary>12 · Rotting Oranges</summary>

Put **every** rotten orange in the queue at the start (multi-source BFS). Process level by level; each level is one minute. At the end, if any fresh orange is left, return −1.
</details>
