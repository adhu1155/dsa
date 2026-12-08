# 23 · Heaps / Priority Queues — Practice Problems

> **Stage:** 05 Trees & Heaps · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Each time, decide: **min-heap or max-heap?** **What goes in the heap** (values, tuples, indices)? **How big** does it get (all n, or capped at k)?
Kth Largest (215), K Closest Points (973) and Top K Frequent (347) appeared in earlier topics. **Redo them with a heap** (rows 4–6).

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 1046 · Last Stone Weight | Easy | Max-heap, repeatedly take the best | [LeetCode](https://leetcode.com/problems/last-stone-weight/) | ⬜ | | Warm-up |
| 2 | 2558 · Take Gifts From the Richest Pile | Easy | Max-heap, repeatedly take the best | [LeetCode](https://leetcode.com/problems/take-gifts-from-the-richest-pile/) | ⬜ | | |
| 3 | 703 · Kth Largest Element in a Stream | Easy | Min-heap of size k | [LeetCode](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | ⬜ | | The core top-k template |
| 4 | 215 · Kth Largest Element in an Array | Medium | Min-heap of size k | [LeetCode](https://leetcode.com/problems/kth-largest-element-in-an-array/) | ⬜ | | Heap version (quickselect in topic 16) |
| 5 | 973 · K Closest Points to Origin | Medium | Max-heap of size k | [LeetCode](https://leetcode.com/problems/k-closest-points-to-origin/) | ⬜ | | Heap version |
| 6 | 347 · Top K Frequent Elements | Medium | Count + heap | [LeetCode](https://leetcode.com/problems/top-k-frequent-elements/) | ⬜ | | Heap version |
| 7 | 378 · Kth Smallest Element in a Sorted Matrix | Medium | k-way merge | [LeetCode](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | ⬜ | | Also solvable by binary search on the answer |
| 8 | 767 · Reorganize String | Medium | Count + max-heap, alternate | [LeetCode](https://leetcode.com/problems/reorganize-string/) | ⬜ | | |
| 9 | 621 · Task Scheduler | Medium | Count + max-heap + cooldown queue | [LeetCode](https://leetcode.com/problems/task-scheduler/) | ⬜ | | |
| 10 | 1834 · Single-Threaded CPU | Medium | Scheduling by time | [LeetCode](https://leetcode.com/problems/single-threaded-cpu/) | ⬜ | | |
| 11 | 1642 · Furthest Building You Can Reach | Medium | Greedy with regret | [LeetCode](https://leetcode.com/problems/furthest-building-you-can-reach/) | ⬜ | | |
| 12 | 2462 · Total Cost to Hire K Workers | Medium | Two heaps from both ends | [LeetCode](https://leetcode.com/problems/total-cost-to-hire-k-workers/) | ⬜ | | |
| 13 | 355 · Design Twitter | Medium | Heap of iterators (k-way merge) | [LeetCode](https://leetcode.com/problems/design-twitter/) | ⬜ | | |
| 14 | 23 · Merge k Sorted Lists | Hard | k-way merge | [LeetCode](https://leetcode.com/problems/merge-k-sorted-lists/) | ⬜ | | Heap version (D&C in topic 15) |
| 15 | 295 · Find Median from Data Stream | Hard | Two heaps | [LeetCode](https://leetcode.com/problems/find-median-from-data-stream/) | ⬜ | | Very common in interviews |
| 16 | 502 · IPO | Hard | Sort + max-heap of affordable projects | [LeetCode](https://leetcode.com/problems/ipo/) | ⬜ | | |
| 17 | 480 · Sliding Window Median | Hard | Two heaps + lazy deletion | [LeetCode](https://leetcode.com/problems/sliding-window-median/) | ⬜ | | Toughest one here |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>3 · Kth Largest Element in a Stream</summary>

Keep a **min**-heap of the k largest values seen so far. Its root is the k-th largest. When a new value beats the root, use `heapreplace`.
</details>

<details><summary>5 · K Closest Points (heap)</summary>

Keep a **max**-heap of size k keyed by distance (push `(-dist, x, y)`). If the size exceeds k, pop, which removes the farthest of the current k.
</details>

<details><summary>7 · Kth Smallest in a Sorted Matrix</summary>

Push the first element of each row as `(value, row, col)`. Pop k − 1 times, each time pushing the next element of the same row. The top is now the answer.
</details>

<details><summary>8 · Reorganize String</summary>

Max-heap of `(-count, char)`. Each step, pop the most frequent char, append it, and hold it aside for one step so it can't be used twice in a row. Push the previously held char back if it has any left. If the heap empties too early, return `""`.
</details>

<details><summary>9 · Task Scheduler</summary>

Simulation: a max-heap of counts plus a queue of `(ready_time, count)` for tasks on cooldown. Formula approach: `max(len(tasks), (max_freq - 1) * (n + 1) + number_of_tasks_with_max_freq)`.
</details>

<details><summary>10 · Single-Threaded CPU</summary>

Sort the tasks by enqueue time (keep their indices). Keep a min-heap of `(processing_time, index)` for the tasks that are available. If the heap is empty, jump the clock forward to the next task's enqueue time.
</details>

<details><summary>11 · Furthest Building</summary>

Use bricks by default, recording each climb in a min-heap. If the heap grows bigger than `ladders`, pop the **smallest** climb and pay for it with bricks. Fail when the bricks run out.
</details>

<details><summary>12 · Total Cost to Hire K Workers</summary>

Two min-heaps: the first `candidates` workers and the last `candidates` workers (no overlap). Each round, take the cheaper top (break ties by smaller index) and refill that side from the middle.
</details>

<details><summary>15 · Find Median from Data Stream</summary>

`low` is a max-heap (negated), `high` is a min-heap. Push to `low`, move `low`'s max to `high`, and if `high` is bigger, move its min back. The median is `-low[0]`, or the average of both tops.
</details>

<details><summary>16 · IPO</summary>

Sort the projects by capital. Each round, push every project you can now afford (by profit) into a max-heap, then take the most profitable one. Repeat k times.
</details>

<details><summary>17 · Sliding Window Median</summary>

Two heaps as in 15, plus a dict of values waiting to be deleted. When a value leaves the window, record it, adjust the balance, and only actually pop it when it reaches a heap's top.
</details>
