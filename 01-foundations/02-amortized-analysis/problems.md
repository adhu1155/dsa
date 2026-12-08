# 02 · Amortized Analysis — Practice Problems

> **Stage:** 01 Foundations · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Amortized analysis is mostly a **reasoning skill**. Do the analysis exercises first, then the two LeetCode problems, which are designed around amortized O(1) operations.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | A1 · Doubling vs +10 growth | Easy | Geometric growth | [↓](#a1--doubling-vs-10-growth) | ⬜ | | |
| 2 | A2 · Binary counter | Medium | Aggregate method | [↓](#a2--binary-counter) | ⬜ | | |
| 3 | A3 · Stack with multipop | Medium | Each element popped once | [↓](#a3--stack-with-multipop) | ⬜ | | |
| 4 | A4 · Grow-and-shrink thrashing | Medium | Shrink policy | [↓](#a4--grow-and-shrink-thrashing) | ⬜ | | |
| 5 | A5 · Hidden linear loop | Medium | Each element moved once | [↓](#a5--hidden-linear-loop) | ⬜ | | |
| 6 | A6 · Build your own dynamic array | Medium | Implementation | [↓](#a6--build-your-own-dynamic-array) | ⬜ | | |
| 7 | 232 · Implement Queue using Stacks | Easy | Two stacks, amortized O(1) | [LeetCode](https://leetcode.com/problems/implement-queue-using-stacks/) | ⬜ | | |
| 8 | 901 · Online Stock Span | Medium | Monotonic stack, amortized O(1) | [LeetCode](https://leetcode.com/problems/online-stock-span/) | ⬜ | | Revisit after topic 07 Stacks |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### A1 · Doubling vs +10 growth

An array starts at capacity 10. Compute the total number of element copies for **n = 1,000** appends when:
(a) capacity doubles when full, and (b) capacity grows by +10 when full.
What is the amortized cost per append in each case?

<details><summary>Answer</summary>

(a) Resizes at 10, 20, 40, …, 640 → copies = 10 + 20 + … + 640 = **1,270**, about 1.27 per append. **O(1) amortized.**
(b) Resizes at 10, 20, 30, …, 990 → copies = 10 + 20 + … + 990 = 10 · (1 + 2 + … + 99) = **49,500**, about 49.5 per append. That grows with n: **O(n) amortized.**
</details>

### A2 · Binary counter

A counter of bits starts at 0 and is incremented **n** times. An increment flips trailing 1s to 0, then one 0 to 1.
One increment can flip O(log n) bits. Show that **n increments flip fewer than 2n bits** in total.

<details><summary>Answer</summary>

Bit 0 flips every increment (n times), bit 1 every 2nd (n/2), bit 2 every 4th (n/4), and so on.
Total = n + n/2 + n/4 + … < **2n**, so the amortized cost per increment is O(1).
</details>

### A3 · Stack with multipop

A stack supports `push(x)` (O(1)), `pop()` (O(1)) and `multipop(k)`, which pops up to k elements in O(min(k, size)).
Starting empty, what is the worst-case total cost of **n** operations in any mix?

<details><summary>Answer</summary>

Each element can be popped **at most once** after it's pushed, and there are at most n pushes. So all pops, including those inside multipops, total at most n.
Total cost is O(n), which is **O(1) amortized** per operation. A single multipop can cost O(n), but it can't happen often.
</details>

### A4 · Grow-and-shrink thrashing

A dynamic array doubles when full and **halves when it drops to ½ full**. Construct a sequence of operations that costs O(n) **each**.
What shrink policy fixes it?

<details><summary>Answer</summary>

Fill the array to exactly its capacity n. Then alternate push (which grows to 2n and copies n elements) and pop (back to ½ full, so it shrinks and copies n elements). Every operation costs O(n).
**Fix:** shrink to half capacity only when the array is **¼ full**. After any resize, the array is ½ full, so at least n/4 cheap operations must happen before the next resize.
</details>

### A5 · Hidden linear loop

What is the total time complexity of this function? It looks like O(n²).

```python
def next_greater(nums):
    result = [-1] * len(nums)
    stack = []                       # indices
    for i, x in enumerate(nums):
        while stack and nums[stack[-1]] < x:
            result[stack.pop()] = x
        stack.append(i)
    return result
```

<details><summary>Answer</summary>

**O(n) time, O(n) space.** Each index is pushed once and popped at most once, so the inner `while` runs at most n times **in total** across all iterations. This "monotonic stack" pattern comes back in topic 07.
</details>

### A6 · Build your own dynamic array

Without using `list.append`, implement a class with `append`, `pop`, `get(i)` and `set(i, x)` on top of a fixed-size list (`[None] * capacity`).
Requirements:
- Double the capacity when full.
- Halve the capacity when **¼ full**.
- Count copies, and assert that `copies < 3n` after n random appends and pops.

Compare your structure against the `DynamicArray` template in [notes.md](notes.md#7-code-template-python) once you're done.
That template covers only the **grow** half (`append`, `_resize`, `__getitem__`). Adding `pop` with shrink-at-¼ and `set` is the part this exercise asks you to work out.
