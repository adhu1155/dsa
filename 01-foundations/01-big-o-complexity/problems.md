# 01 · Time & Space Complexity (Big-O) — Practice Problems

> **Stage:** 01 Foundations · **Importance:** 🔴 Critical
> **Status:** ✅ Content ready

[⬅ Notes](notes.md) · [Stage overview](../README.md)

---

Big-O is a skill you practise by **analysing code**, not by solving LeetCode problems. Work through the exercises below.
For each one, write the **time** and **space** complexity before opening the answer.

| # | Problem | Difficulty | Pattern | Link | Status | Date | Notes |
|---|---|---|---|---|---|---|---|
| 1 | E1 · Sum and product | Easy | Sequential loops | [↓](#e1--sum-and-product) | ⬜ | | |
| 2 | E2 · Nested pairs | Easy | Nested loops | [↓](#e2--nested-pairs) | ⬜ | | |
| 3 | E3 · Two different arrays | Easy | Multiple inputs | [↓](#e3--two-different-arrays) | ⬜ | | |
| 4 | E4 · Halving loop | Easy | Logarithmic | [↓](#e4--halving-loop) | ⬜ | | |
| 5 | E5 · Hidden linear scan | Medium | Hidden loops | [↓](#e5--hidden-linear-scan) | ⬜ | | |
| 6 | E6 · Doubling inner loop | Medium | n log n | [↓](#e6--doubling-inner-loop) | ⬜ | | |
| 7 | E7 · Square-root loop | Medium | √n | [↓](#e7--square-root-loop) | ⬜ | | |
| 8 | E8 · Recursion with slicing | Medium | Recursion + copies | [↓](#e8--recursion-with-slicing) | ⬜ | | |
| 9 | E9 · Branching recursion | Medium | Exponential | [↓](#e9--branching-recursion) | ⬜ | | |
| 10 | E10 · String building | Medium | Immutable strings | [↓](#e10--string-building) | ⬜ | | |
| 11 | E11 · Constraint reading | Medium | Choosing complexity | [↓](#e11--constraint-reading) | ⬜ | | |
| 12 | E12 · Rewrite to be faster | Hard | Optimisation | [↓](#e12--rewrite-to-be-faster) | ⬜ | | |

**Legend:** ⬜ Todo · 🟨 Attempted · ✅ Solved · 🔁 Revisit

---

## Exercises

### E1 · Sum and product

```python
def sum_and_product(nums):
    total = 0
    for x in nums:
        total += x
    product = 1
    for x in nums:
        product *= x
    return total, product
```

<details><summary>Answer</summary>

**Time O(n), Space O(1).** Two sequential loops: O(n) + O(n) = O(2n) = O(n).
</details>

### E2 · Nested pairs

```python
def print_pairs(nums):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            print(nums[i], nums[j])
```

<details><summary>Answer</summary>

**Time O(n²), Space O(1).** The inner loop runs (n−1) + (n−2) + … + 1 = n(n−1)/2 times. Dropping constants still gives O(n²).
</details>

### E3 · Two different arrays

```python
def common_count(a, b):
    count = 0
    for x in a:
        for y in b:
            if x == y:
                count += 1
    return count
```

<details><summary>Answer</summary>

**Time O(a · b), Space O(1).** The inputs are different sizes, so this is **not** O(n²). Keep both variables.
</details>

### E4 · Halving loop

```python
def halve(n):
    count = 0
    while n > 0:
        n //= 2
        count += 1
    return count
```

<details><summary>Answer</summary>

**Time O(log n), Space O(1).** `n` halves each iteration, so it takes about log₂(n) steps to reach 0.
</details>

### E5 · Hidden linear scan

```python
def unique(nums):
    result = []
    for x in nums:
        if x not in result:
            result.append(x)
    return result
```

<details><summary>Answer</summary>

**Time O(n²), Space O(n).** `x not in result` is a linear scan of a list, so it hides an inner loop. Using a `set` to track seen items makes it O(n) (topic 05).
</details>

### E6 · Doubling inner loop

```python
def f(n):
    count = 0
    for i in range(n):
        j = 1
        while j < n:
            j *= 2
            count += 1
    return count
```

<details><summary>Answer</summary>

**Time O(n log n), Space O(1).** The outer loop runs n times. The inner loop doubles `j`, so it runs about log₂(n) times.
</details>

### E7 · Square-root loop

```python
def is_prime(n):
    if n < 2:
        return False
    i = 2
    while i * i <= n:
        if n % i == 0:
            return False
        i += 1
    return True
```

<details><summary>Answer</summary>

**Time O(√n), Space O(1).** The loop stops once `i` exceeds √n.
</details>

### E8 · Recursion with slicing

```python
def rec_sum(nums):
    if not nums:
        return 0
    return nums[0] + rec_sum(nums[1:])
```

<details><summary>Answer</summary>

**Time O(n²), Space O(n²).** There are n calls, and each `nums[1:]` copies up to n elements. Copy sizes n + (n−1) + … = O(n²). Space: the call stack is n deep, and all the slices are alive at once, so O(n²) total.
Passing an index instead of slicing (`rec_sum(nums, i + 1)`) makes it O(n) time and O(n) stack space.
</details>

### E9 · Branching recursion

```python
def count_paths(n):
    if n <= 1:
        return 1
    return count_paths(n - 1) + count_paths(n - 2)
```

<details><summary>Answer</summary>

**Time O(2ⁿ), Space O(n).** Each call branches into two, giving a recursion tree of about 2ⁿ nodes. (The tight bound is about O(1.618ⁿ), but O(2ⁿ) is the accepted answer.) The deepest path is n calls, so the stack is O(n). Memoization (topic 38) makes it O(n) time.
</details>

### E10 · String building

```python
def build_a(n):
    s = ""
    for i in range(n):
        s = s + str(i)
    return s

def build_b(n):
    parts = []
    for i in range(n):
        parts.append(str(i))
    return "".join(parts)
```

<details><summary>Answer</summary>

**build_a: O(n²) time** in the worst case. Strings are immutable, so each `+` copies the whole string built so far. (CPython sometimes optimises `s += x` in place, but you can't rely on that.)
**build_b: O(n) time.** Appends are O(1) amortized and `join` copies everything once. Both use O(n) space for the result.
</details>

### E11 · Constraint reading

A problem says `1 ≤ n ≤ 10⁵`. Which of these approaches are likely to pass in about 1 second?
(a) O(n²) (b) O(n log n) (c) O(n) (d) O(2ⁿ)

<details><summary>Answer</summary>

**(b) and (c).** (10⁵)² = 10¹⁰ operations is too slow. n log n ≈ 1.7 × 10⁶ is fine. Rule of thumb: n ≤ 20 → exponential is OK, n ≤ 10³ → n² is OK, n ≤ 10⁶ → n log n or n.
</details>

### E12 · Rewrite to be faster

This function checks whether any two numbers in `nums` add up to `target`. State its complexity, then write an O(n log n) version and an O(n) version.

```python
def has_pair(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return True
    return False
```

<details><summary>Answer</summary>

**Original: O(n²) time, O(1) space.**
- **O(n log n):** sort, then move two pointers inward from both ends (you'll learn this in topic 09).
- **O(n) time, O(n) space:** keep a `set` of numbers seen so far and check whether `target - x` is in it (topic 05).

This is the classic time–space trade-off: extra memory buys speed.
</details>
