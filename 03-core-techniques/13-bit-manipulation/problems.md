# 13 · Bit Manipulation — Practice Problems

> **Stage:** 03 Core Techniques · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Before each problem, write a few small numbers **in binary on paper**. The pattern usually becomes obvious once you can see the bits.
Remember: Python ints are unbounded, so mask with `0xFFFFFFFF` when a problem assumes 32-bit integers.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | 136 · Single Number | Easy | XOR cancellation | [LeetCode](https://leetcode.com/problems/single-number/) | ⬜ | | Start here |
| 2 | 191 · Number of 1 Bits | Easy | Clear the lowest bit | [LeetCode](https://leetcode.com/problems/number-of-1-bits/) | ⬜ | | |
| 3 | 231 · Power of Two | Easy | `x & (x - 1)` | [LeetCode](https://leetcode.com/problems/power-of-two/) | ⬜ | | |
| 4 | 268 · Missing Number | Easy | XOR cancellation | [LeetCode](https://leetcode.com/problems/missing-number/) | ⬜ | | |
| 5 | 389 · Find the Difference | Easy | XOR cancellation on chars | [LeetCode](https://leetcode.com/problems/find-the-difference/) | ⬜ | | |
| 6 | 461 · Hamming Distance | Easy | XOR + count bits | [LeetCode](https://leetcode.com/problems/hamming-distance/) | ⬜ | | |
| 7 | 476 · Number Complement | Easy | Masks | [LeetCode](https://leetcode.com/problems/number-complement/) | ⬜ | | |
| 8 | 338 · Counting Bits | Easy | Counting bits DP | [LeetCode](https://leetcode.com/problems/counting-bits/) | ⬜ | | O(n) |
| 9 | 190 · Reverse Bits | Easy | Bit-by-bit construction | [LeetCode](https://leetcode.com/problems/reverse-bits/) | ⬜ | | |
| 10 | 1318 · Minimum Flips to Make a OR b Equal to c | Medium | Compare bit by bit | [LeetCode](https://leetcode.com/problems/minimum-flips-to-make-a-or-b-equal-to-c/) | ⬜ | | |
| 11 | 137 · Single Number II | Medium | Count bits at each position (mod 3) | [LeetCode](https://leetcode.com/problems/single-number-ii/) | ⬜ | | Watch out for negatives |
| 12 | 260 · Single Number III | Medium | Split by a distinguishing bit | [LeetCode](https://leetcode.com/problems/single-number-iii/) | ⬜ | | |
| 13 | 201 · Bitwise AND of Numbers Range | Medium | Common prefix | [LeetCode](https://leetcode.com/problems/bitwise-and-of-numbers-range/) | ⬜ | | |
| 14 | 89 · Gray Code | Medium | `i ^ (i >> 1)` | [LeetCode](https://leetcode.com/problems/gray-code/) | ⬜ | | |
| 15 | 78 · Subsets | Medium | Bitmask enumeration | [LeetCode](https://leetcode.com/problems/subsets/) | ⬜ | | Recursion version in topic 12. Solve it with masks here |
| 16 | 371 · Sum of Two Integers | Medium | Add without + | [LeetCode](https://leetcode.com/problems/sum-of-two-integers/) | ⬜ | | Tricky in Python: masking |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Hints (open only when stuck)

<details><summary>4 · Missing Number</summary>

XOR all the indices `0..n` together with all the values. Every present number cancels with its index, so only the missing one survives. (The sum formula `n(n+1)/2 - sum(nums)` also works.)
</details>

<details><summary>5 · Find the Difference</summary>

XOR the character codes (`ord`) of both strings. The extra character is the only one left.
</details>

<details><summary>7 · Number Complement</summary>

Build a mask of all 1s with the same bit length as `num`: `(1 << num.bit_length()) - 1`. Then the answer is `num ^ mask`.
</details>

<details><summary>8 · Counting Bits</summary>

`i >> 1` is `i` without its last bit, and you've already computed its count. So `bits[i] = bits[i >> 1] + (i & 1)`.
</details>

<details><summary>10 · Minimum Flips</summary>

Check each bit position. If c's bit is 1 but a and b are both 0, that's 1 flip. If c's bit is 0, every 1 among a and b needs a flip.
</details>

<details><summary>11 · Single Number II</summary>

For each of the 32 bit positions, count how many numbers have that bit set and take the count mod 3. The bits that survive belong to the single number. Convert the result to a signed value if bit 31 is set.
</details>

<details><summary>12 · Single Number III</summary>

XOR everything to get `a ^ b`. Its lowest set bit (`x & -x`) is a bit where a and b differ. Split the numbers into two groups by that bit and XOR each group separately.
</details>

<details><summary>13 · Bitwise AND of Numbers Range</summary>

The AND of a range keeps only the **common binary prefix** of `left` and `right`. Shift both right until they're equal, then shift back left by the same amount.
</details>

<details><summary>16 · Sum of Two Integers</summary>

`a ^ b` is the sum without carries, and `(a & b) << 1` is the carry. Repeat until the carry is 0. In Python, mask with `0xFFFFFFFF` at each step and convert back to signed at the end.
</details>
