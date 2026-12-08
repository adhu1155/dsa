# 07 · Stacks — Practice Problems

> **Stage:** 02 Linear Data Structures · **Importance:** 🟠 High
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Ask yourself: *What's the "most recent unresolved thing" in this problem?* That's what goes on the stack.
Problems 11–15 are **monotonic stack** problems, the most important stack pattern for interviews.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 20 · Valid Parentheses | Easy | Matching pairs | [LeetCode](https://leetcode.com/problems/valid-parentheses/) | ⬜ | | The classic |
| 2 | 682 · Baseball Game | Easy | Simulation | [LeetCode](https://leetcode.com/problems/baseball-game/) | ⬜ | | |
| 3 | 1047 · Remove All Adjacent Duplicates In String | Easy | Cancel adjacent items | [LeetCode](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/) | ⬜ | | |
| 4 | 844 · Backspace String Compare | Easy | Cancel adjacent items | [LeetCode](https://leetcode.com/problems/backspace-string-compare/) | ⬜ | | Follow-up: O(1) space |
| 5 | 225 · Implement Stack using Queues | Easy | Build it yourself | [LeetCode](https://leetcode.com/problems/implement-stack-using-queues/) | ⬜ | | |
| 6 | 155 · Min Stack | Medium | Auxiliary min stack | [LeetCode](https://leetcode.com/problems/min-stack/) | ⬜ | | |
| 7 | 150 · Evaluate Reverse Polish Notation | Medium | Expression evaluation | [LeetCode](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | ⬜ | | |
| 8 | 71 · Simplify Path | Medium | Path simplification | [LeetCode](https://leetcode.com/problems/simplify-path/) | ⬜ | | |
| 9 | 735 · Asteroid Collision | Medium | Cancel adjacent items | [LeetCode](https://leetcode.com/problems/asteroid-collision/) | ⬜ | | |
| 10 | 394 · Decode String | Medium | Nested decoding | [LeetCode](https://leetcode.com/problems/decode-string/) | ⬜ | | |
| 11 | 496 · Next Greater Element I | Easy | Monotonic stack + map | [LeetCode](https://leetcode.com/problems/next-greater-element-i/) | ⬜ | | Start the monotonic stack problems here |
| 12 | 739 · Daily Temperatures | Medium | Monotonic decreasing stack | [LeetCode](https://leetcode.com/problems/daily-temperatures/) | ⬜ | | |
| 13 | 503 · Next Greater Element II | Medium | Monotonic stack, circular | [LeetCode](https://leetcode.com/problems/next-greater-element-ii/) | ⬜ | | |
| 14 | 901 · Online Stock Span | Medium | Monotonic stack with counts | [LeetCode](https://leetcode.com/problems/online-stock-span/) | ⬜ | | Also listed in topic 02 |
| 15 | 853 · Car Fleet | Medium | Sort + stack | [LeetCode](https://leetcode.com/problems/car-fleet/) | ⬜ | | |
| 16 | 227 · Basic Calculator II | Medium | Expression evaluation with precedence | [LeetCode](https://leetcode.com/problems/basic-calculator-ii/) | ⬜ | | |
| 17 | 84 · Largest Rectangle in Histogram | Hard | Monotonic increasing stack | [LeetCode](https://leetcode.com/problems/largest-rectangle-in-histogram/) | ⬜ | | A famous hard problem |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>4 · Backspace String Compare</summary>

Stack version: build each final string by pushing characters and popping on `#`. For the O(1)-space follow-up, walk both strings **from the end**, counting the backspaces you still need to skip.
</details>

<details><summary>5 · Implement Stack using Queues</summary>

With a single queue: after pushing `x`, rotate the queue `len - 1` times (popleft, then append) so `x` comes to the front. Push is O(n) and pop is O(1).
</details>

<details><summary>9 · Asteroid Collision</summary>

A collision only happens when the top of the stack moves right (positive) and the new asteroid moves left (negative). Keep popping smaller right-movers. If they're equal, both explode. If the top is bigger, the new asteroid is destroyed.
</details>

<details><summary>11 · Next Greater Element I</summary>

Run a monotonic stack over `nums2` to build a dict `value → next greater value`. Then look up each element of `nums1`.
</details>

<details><summary>13 · Next Greater Element II</summary>

For a circular array, loop `i` from `0` to `2n - 1` and use `nums[i % n]`. Only push indices during the first pass (`i < n`).
</details>

<details><summary>14 · Online Stock Span</summary>

Store `(price, span)` pairs. For each new price, pop every entry with a price ≤ the current one and add their spans to the current span.
</details>

<details><summary>15 · Car Fleet</summary>

Sort the cars by position, closest to the target first. Compute each car's arrival time `(target - pos) / speed`. A car that would arrive no later than the fleet in front of it joins that fleet. Count the distinct arrival times that increase as you move away from the target.
</details>

<details><summary>16 · Basic Calculator II</summary>

Remember the **previous operator**. When you finish reading a number: `+` pushes `num`, `-` pushes `-num`, and `*` or `/` pops the top, combines it with `num` and pushes the result (use truncating division). The answer is `sum(stack)`.
</details>

<details><summary>17 · Largest Rectangle in Histogram</summary>

Keep indices of increasing heights on a stack. When a shorter bar arrives, pop: the popped bar's rectangle extends from just after the new stack top to just before the current index. Append a 0 at the end to flush the stack.
</details>
