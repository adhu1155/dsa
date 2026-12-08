# 40 · Math Basics (GCD, Modular Arithmetic, Sieve) — Practice Problems

> **Stage:** 08 Advanced & Specialised · **Importance:** 🟡 Medium
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | N1 · Number crunching by hand | Easy | GCD, mod, fast power, sieve | [↓](#n1--number-crunching-by-hand) | ⬜ | | |
| 2 | 1979 · Find Greatest Common Divisor of Array | Easy | GCD | [LeetCode](https://leetcode.com/problems/find-greatest-common-divisor-of-array/) | ⬜ | | |
| 3 | 1071 · Greatest Common Divisor of Strings | Easy | GCD of lengths | [LeetCode](https://leetcode.com/problems/greatest-common-divisor-of-strings/) | ⬜ | | |
| 4 | 2427 · Number of Common Factors | Easy | Divisors up to gcd | [LeetCode](https://leetcode.com/problems/number-of-common-factors/) | ⬜ | | |
| 5 | 263 · Ugly Number | Easy | Divide out 2, 3, 5 | [LeetCode](https://leetcode.com/problems/ugly-number/) | ⬜ | | |
| 6 | 268 · Missing Number | Easy | Sum formula / XOR | [LeetCode](https://leetcode.com/problems/missing-number/) | ⬜ | | |
| 7 | 9 · Palindrome Number | Easy | Digit manipulation | [LeetCode](https://leetcode.com/problems/palindrome-number/) | ⬜ | | Try without converting to a string |
| 8 | 202 · Happy Number | Easy | Digit sums + cycle detection | [LeetCode](https://leetcode.com/problems/happy-number/) | ⬜ | | |
| 9 | 168 · Excel Sheet Column Title | Easy | Base 26 without a zero | [LeetCode](https://leetcode.com/problems/excel-sheet-column-title/) | ⬜ | | |
| 10 | 204 · Count Primes | Medium | Sieve | [LeetCode](https://leetcode.com/problems/count-primes/) | ⬜ | | ⭐ Classic |
| 11 | 172 · Factorial Trailing Zeroes | Medium | Count factors of 5 | [LeetCode](https://leetcode.com/problems/factorial-trailing-zeroes/) | ⬜ | | |
| 12 | 7 · Reverse Integer | Medium | Digits + overflow check | [LeetCode](https://leetcode.com/problems/reverse-integer/) | ⬜ | | |
| 13 | 50 · Pow(x, n) | Medium | Fast exponentiation | [LeetCode](https://leetcode.com/problems/powx-n/) | ⬜ | | ⭐ Classic |
| 14 | 1922 · Count Good Numbers | Medium | Modular fast power | [LeetCode](https://leetcode.com/problems/count-good-numbers/) | ⬜ | | |
| 15 | 264 · Ugly Number II | Medium | Three pointers (DP on factors) | [LeetCode](https://leetcode.com/problems/ugly-number-ii/) | ⬜ | | |
| 16 | 365 · Water and Jug Problem | Medium | Bézout: multiples of gcd | [LeetCode](https://leetcode.com/problems/water-and-jug-problem/) | ⬜ | | |
| 17 | 372 · Super Pow | Medium | Mod power with a digit-array exponent | [LeetCode](https://leetcode.com/problems/super-pow/) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### N1 · Number crunching by hand

1. Run Euclid's algorithm for `gcd(252, 105)`, showing every step. What's `lcm(252, 105)`?
2. Compute `3¹³ mod 7` with fast exponentiation (write 13 in binary). Check it with Fermat's little theorem.
3. Find the inverse of 4 mod 11. Use it to compute `(7 / 4) mod 11`.
4. Run the sieve up to 30. Which numbers does 2 cross out first? Why does crossing out start at 9 for 3, and at 25 for 5? Why can you stop after 5?
5. How many trailing zeros does 100! have?

<details><summary>Answer</summary>

1. gcd(252, 105) → gcd(105, 42) → gcd(42, 21) → gcd(21, 0) = **21**. lcm = 252 / 21 × 105 = 12 × 105 = **1260**.
2. 13 = 1101₂ = 8 + 4 + 1, so 3¹³ = 3⁸ · 3⁴ · 3¹. Squares mod 7: 3¹ = 3, 3² = 2, 3⁴ = 4, 3⁸ = 16 mod 7 = 2. Result = 2 · 4 · 3 = 24 mod 7 = **3**.
   Fermat: 3⁶ ≡ 1 (mod 7), so 3¹³ = 3¹² · 3 = (3⁶)² · 3 ≡ 3. ✓
3. 4 × 3 = 12 ≡ 1 (mod 11), so 4⁻¹ = **3**. (7 / 4) mod 11 = 7 × 3 mod 11 = 21 mod 11 = **10**. Check: 4 × 10 = 40 = 3·11 + 7 ✓.
4. 2 crosses out 4, 6, 8, …, 30. For 3, the multiples 6 (= 2·3) were already crossed out by 2, so it starts at 3² = **9**. For 5, 10, 15 and 20 were already crossed by 2 and 3, so it starts at **25**. The next prime, 7, has 7² = 49 > 30, so nothing new can be crossed: stop once i² > n. Primes ≤ 30: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29 (**10 primes**).
5. 100 // 5 + 100 // 25 = 20 + 4 = **24**.
</details>

---

## Hints (open only when stuck)

<details><summary>3 · GCD of Strings</summary>

If `s + t != t + s`, there's no common divisor string. Otherwise, the answer is the prefix of length `gcd(len(s), len(t))`.
</details>

<details><summary>6 · Missing Number</summary>

`n(n+1)/2 - sum(nums)`. Or XOR all indices 0..n with all values: pairs cancel and the missing one remains.
</details>

<details><summary>8 · Happy Number</summary>

Repeatedly replace n with the sum of the squares of its digits. Either it reaches 1, or it loops. Detect the loop with a set, or with slow/fast pointers (topic 06).
</details>

<details><summary>9 · Excel Sheet Column Title</summary>

It's base 26, but the digits are 1..26 (no zero). Subtract 1 before each step: `n -= 1; ch = chr(ord('A') + n % 26); n //= 26`.
</details>

<details><summary>10 · Count Primes</summary>

Primes **strictly less than** n. Sieve with crossing-out starting at i², outer loop to √n. A `bytearray` plus slice assignment is much faster in Python than a nested loop.
</details>

<details><summary>11 · Factorial Trailing Zeroes</summary>

Each trailing zero needs a 2 × 5, and 2s are plentiful. Count the 5s: `n//5 + n//25 + n//125 + …`.
</details>

<details><summary>12 · Reverse Integer</summary>

Reverse the digits of `|x|`, restore the sign, and return 0 if the result is outside `[-2³¹, 2³¹ - 1]`.
</details>

<details><summary>13 · Pow(x, n)</summary>

If n < 0, use `1/x` and `-n`. Then repeated squaring: square x each step, and multiply it into the result when the low bit of n is 1. O(log n).
</details>

<details><summary>14 · Count Good Numbers</summary>

Even positions: 5 choices (even digits). Odd positions: 4 choices (primes 2, 3, 5, 7). Answer `5^⌈n/2⌉ × 4^⌊n/2⌋ mod (10⁹+7)` with `pow(base, exp, MOD)`. n is up to 10¹⁵, so fast power is required.
</details>

<details><summary>15 · Ugly Number II</summary>

Build the sequence in order. Keep three pointers into it for "next multiple of 2 / 3 / 5". Each step, take the minimum of the three candidates and advance **every** pointer that produced it (to avoid duplicates like 6 = 2·3 = 3·2).
</details>

<details><summary>16 · Water and Jug Problem</summary>

Bézout's identity: you can measure exactly the multiples of `gcd(x, y)`, up to `x + y`. The answer is `target <= x + y and target % gcd(x, y) == 0`.
</details>

<details><summary>17 · Super Pow</summary>

`a^[d₁d₂…dₖ] = (a^[d₁…dₖ₋₁])¹⁰ × a^dₖ`. Process the digits left to right: `result = pow(result, 10, 1337) * pow(a, d, 1337) % 1337`.
</details>
