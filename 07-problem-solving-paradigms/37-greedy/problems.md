# 37 · Greedy Algorithms — Practice Problems

> **Stage:** 07 Problem-Solving Paradigms · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | G1 · Break the greedy | Easy | Counterexamples | [↓](#g1--break-the-greedy) | ⬜ | | Do this before the rest |
| 2 | 455 · Assign Cookies | Easy | Sort both + two pointers | [LeetCode](https://leetcode.com/problems/assign-cookies/) | ⬜ | | |
| 3 | 860 · Lemonade Change | Easy | Give the biggest change first | [LeetCode](https://leetcode.com/problems/lemonade-change/) | ⬜ | | |
| 4 | 55 · Jump Game | Medium | Farthest reach | [LeetCode](https://leetcode.com/problems/jump-game/) | ⬜ | | ⭐ Classic |
| 5 | 45 · Jump Game II | Medium | Farthest reach, BFS-like levels | [LeetCode](https://leetcode.com/problems/jump-game-ii/) | ⬜ | | |
| 6 | 134 · Gas Station | Medium | Reset on failure | [LeetCode](https://leetcode.com/problems/gas-station/) | ⬜ | | |
| 7 | 435 · Non-overlapping Intervals | Medium | Sort by end | [LeetCode](https://leetcode.com/problems/non-overlapping-intervals/) | ⬜ | | ⭐ Classic |
| 8 | 452 · Minimum Number of Arrows to Burst Balloons | Medium | Sort by end, touching counts | [LeetCode](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | ⬜ | | |
| 9 | 881 · Boats to Save People | Medium | Heaviest + lightest | [LeetCode](https://leetcode.com/problems/boats-to-save-people/) | ⬜ | | |
| 10 | 1029 · Two City Scheduling | Medium | Sort by cost difference | [LeetCode](https://leetcode.com/problems/two-city-scheduling/) | ⬜ | | |
| 11 | 763 · Partition Labels | Medium | Last occurrence | [LeetCode](https://leetcode.com/problems/partition-labels/) | ⬜ | | |
| 12 | 621 · Task Scheduler | Medium | Most frequent first | [LeetCode](https://leetcode.com/problems/task-scheduler/) | ⬜ | | |
| 13 | 767 · Reorganize String | Medium | Heap, hold back the last char | [LeetCode](https://leetcode.com/problems/reorganize-string/) | ⬜ | | |
| 14 | 402 · Remove K Digits | Medium | Monotonic stack greedy | [LeetCode](https://leetcode.com/problems/remove-k-digits/) | ⬜ | | |
| 15 | 179 · Largest Number | Medium | Custom comparator | [LeetCode](https://leetcode.com/problems/largest-number/) | ⬜ | | |
| 16 | 135 · Candy | Hard | Two passes | [LeetCode](https://leetcode.com/problems/candy/) | ⬜ | | |
| 17 | 630 · Course Schedule III | Hard | Sort by deadline + max-heap swap | [LeetCode](https://leetcode.com/problems/course-schedule-iii/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### G1 · Break the greedy

For each proposed greedy rule, either find a small counterexample or say why it's correct.

1. **Coin change:** coins `{1, 3, 4}`, "always take the largest coin that fits".
2. **Max non-overlapping intervals:** "always take the interval that starts earliest".
3. **0/1 knapsack:** capacity 50, items (value, weight) = (60, 10), (100, 20), (120, 30). "Take items by highest value/weight ratio, whole items only."
4. **Assign Cookies:** "go through the children in order, and give each one the **biggest** cookie left".
5. **Jump Game:** "always jump as far as you can from your current position".
6. **Interval scheduling:** "always take the interval that ends earliest".

<details><summary>Answer</summary>

1. ❌ Amount 6: greedy 4 + 1 + 1 = **3 coins**, optimal 3 + 3 = **2 coins**. Use DP (LC 322).
2. ❌ `[1, 10], [2, 3], [4, 5]`: greedy takes [1, 10] (1 interval), optimal takes [2, 3] and [4, 5] (2).
3. ❌ Ratios: 6, 5, 4. Greedy takes the 10 and the 20 (value 160, weight 30), then the 30 doesn't fit. Optimal: the 20 and the 30 = **220**. Use DP (topic 39).
4. ❌ Greed `[1, 3]`, cookies `[1, 3]`: child 1 gets the 3-cookie, so child 2 (greed 3) only has the 1-cookie left. That's **1** happy child instead of **2**. The correct greedy gives each child the **smallest** cookie that satisfies them, so big cookies are saved for greedy children.
5. ❌ `[2, 3, 0, 0, 1]`: jumping the max from index 0 lands on index 2 (value 0), and you're stuck. Jumping 1 to index 1 (value 3) reaches the end. The **correct** greedy tracks the farthest index reachable from **every** position seen so far, not just from the landing spot.
6. ✅ Correct, by the exchange argument: the earliest-ending interval can replace the first interval of any optimal solution without causing overlaps.
</details>

---

## Hints (open only when stuck)

<details><summary>2 · Assign Cookies</summary>

Sort children's greed and cookie sizes. Give each cookie, smallest first, to the least greedy child it satisfies (two pointers).
</details>

<details><summary>3 · Lemonade Change</summary>

Keep counts of $5 and $10 bills. For a $20, prefer giving $10 + $5 (keeps more $5s, which are more flexible) over $5 × 3.
</details>

<details><summary>5 · Jump Game II</summary>

Think of BFS levels: `[cur_start, cur_end]` is everything reachable with `jumps` jumps. While scanning it, track the farthest next position. When `i == cur_end`, jump (`jumps += 1`, `cur_end = farthest`).
</details>

<details><summary>6 · Gas Station</summary>

If total gas < total cost, return -1. Otherwise, run a tank. Whenever it goes negative at i, no station from the current start to i can be the start, so restart at i + 1.
</details>

<details><summary>8 · Minimum Arrows</summary>

Sort by end. Shoot an arrow at the first balloon's end. Every balloon starting at or before that point (`start <= arrow`) bursts. The next balloon with `start > arrow` needs a new arrow.
</details>

<details><summary>10 · Two City Scheduling</summary>

Sort people by `costA - costB`. Send the first n (who save the most by going to A) to A and the rest to B.
</details>

<details><summary>11 · Partition Labels</summary>

Record each letter's last index. Scan, extending `end = max(end, last[ch])`. When `i == end`, close the part.
</details>

<details><summary>12 · Task Scheduler</summary>

The most frequent task (count f) forces `(f - 1)` gaps of size `n + 1`, plus one slot for each task tied at count f. The answer is `max(len(tasks), (f - 1) × (n + 1) + ties)`.
</details>

<details><summary>13 · Reorganize String</summary>

If any char appears more than `(n + 1) // 2` times, return "". Otherwise use a max-heap of counts. Pop the most frequent char, append it, and hold it out for one turn so it can't be used twice in a row.
</details>

<details><summary>14 · Remove K Digits</summary>

Scan left to right with a stack. While the top digit is **bigger** than the current one and k > 0, pop it (a smaller digit earlier makes a smaller number). Remove any remaining k from the end. Strip leading zeros, and return "0" if it's empty.
</details>

<details><summary>15 · Largest Number</summary>

Sort the strings with the comparator "a before b if `a + b > b + a`". If the result starts with "0", return "0".
</details>

<details><summary>16 · Candy</summary>

Pass 1 (left → right): if rating rises, give one more than the left neighbour. Pass 2 (right → left): if rating is higher than the right neighbour, take `max(current, right + 1)`. Sum.
</details>

<details><summary>17 · Course Schedule III</summary>

Sort courses by deadline. Take each course, adding its duration to the time, and push its duration onto a max-heap. If the time exceeds the deadline, drop the **longest** course taken so far (pop from the heap). The heap size is the answer.
</details>
