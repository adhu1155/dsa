# 01 · Time & Space Complexity (Big-O)

> **Stage:** 01 Foundations · **Importance:** 🔴 Critical · **Prerequisites:** None
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Big-O notation** describes how the **running time** (time complexity) or **memory use** (space complexity) of an algorithm **grows as the input size `n` grows**.

It doesn't measure seconds. It measures the **growth rate**: "If I double the input, what happens to the work?"

- **Time complexity:** how many basic steps the algorithm takes, as a function of `n`.
- **Space complexity:** how much *extra* memory the algorithm needs, as a function of `n`. Memory for the input itself is usually not counted. That extra memory is called *auxiliary space*.

There are three related notations:

| Notation | Meaning | Informally |
|---|---|---|
| **O(f(n))** (Big-O) | Upper bound | "At most this fast-growing" |
| **Ω(f(n))** (Omega) | Lower bound | "At least this fast-growing" |
| **Θ(f(n))** (Theta) | Tight bound | "Exactly this growth rate" |

In everyday engineering and interviews, people say "Big-O" and usually mean the tight worst-case bound.

## 2. Real-life example (daily things)

Imagine different ways of doing everyday tasks as the "input" grows:

| Growth | Daily-life example | What happens when `n` doubles |
|---|---|---|
| **O(1)** constant | Flipping a light switch. One flick, no matter how big the room is. Or taking the top plate off a stack. | Same effort |
| **O(log n)** logarithmic | Finding a word in a **paper dictionary**: open in the middle, decide "left half or right half", repeat. A 1,000-page dictionary takes about 10 splits; 2,000 pages takes about 11. | One extra step |
| **O(n)** linear | Looking for your **keys by checking every pocket** of every jacket. Twice the jackets, twice the checking. | Twice the effort |
| **O(n log n)** | Sorting a big pile of **exam papers by roll number**: split the pile among friends, each sorts a small pile, then you merge the sorted piles. | A bit more than twice |
| **O(n²)** quadratic | At a party, **everyone shakes hands with everyone else**. 10 people need 45 handshakes; 20 people need 190. | Four times the effort |
| **O(2ⁿ)** exponential | Trying **every possible combination of pizza toppings** to find your favourite. Each new topping doubles the combinations. | Effort squares. Quickly impossible |

**Space complexity in daily life:** solving a maths problem in your head uses O(1) space. Writing every intermediate result on a separate sheet of paper uses O(n) space.

The lesson: when something is small, any method works. When `n` is large (millions of users, records, requests), the growth rate decides whether a task takes milliseconds or years.

## 3. How it works (internals)

### Counting steps

You count the **basic operations** (comparison, assignment, arithmetic, array access), each treated as O(1), and express the total in terms of `n`.

```python
def total(nums):          # n = len(nums)
    s = 0                 # 1 step
    for x in nums:        # loop runs n times
        s += x            #   1 step each → n steps
    return s              # 1 step
# Total = n + 2  →  O(n)
```

### Simplification rules

1. **Drop constants:** `O(3n)` → `O(n)`, `O(500)` → `O(1)`.
2. **Keep only the dominant term:** `O(n² + n + 100)` → `O(n²)`.
3. **Different inputs get different variables:** looping over `a` then `b` is `O(a + b)`. A nested loop over `a` and `b` is `O(a · b)`, **not** `O(n²)`.
4. **Sequential steps add:** `O(n) + O(n²)` = `O(n²)`.
5. **Nested steps multiply:** a loop of `n` inside a loop of `n` = `O(n²)`.

### Best, average and worst case

- **Worst case:** the maximum work over all inputs of size `n`. This is the usual default.
- **Average case:** the expected work over typical or random inputs. Hash maps are O(1) average.
- **Best case:** rarely useful. A linear search that finds the item at index 0 is O(1), but that tells you little.

### Common growth rates (best to worst: slowest-growing first)

```
O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```

Roughly how far each one can scale, at about 10⁸ simple operations per second (a common rule of thumb):

| Complexity | Max `n` in ~1 second |
|---|---|
| O(n!) | ~11 |
| O(2ⁿ) | ~25 |
| O(n³) | ~500 |
| O(n²) | ~10⁴ |
| O(n log n) | ~10⁶ – 10⁷ |
| O(n) | ~10⁸ |
| O(log n), O(1) | Practically unlimited |

> Python is slower than C++, so in Python divide those limits by about 10–50. The *ordering* still holds.

### Space complexity: what counts?

- New lists, dicts, sets or strings you create that grow with `n`.
- **The recursion call stack:** recursion depth `d` costs O(d) space even if you allocate nothing else.
- Fixed-size variables (counters, pointers) are O(1).

## 4. Operations & Complexity

Common Python operations you must know by heart:

| Operation | Time | Notes |
|---|---|---|
| `lst[i]`, `lst[i] = x` | O(1) | Index access |
| `lst.append(x)` | O(1) amortized | See topic 02 |
| `lst.pop()` | O(1) | Pop from end |
| `lst.pop(0)`, `lst.insert(0, x)` | **O(n)** | Shifts every element |
| `x in lst` | **O(n)** | Linear scan |
| `lst.sort()`, `sorted(lst)` | O(n log n) | Timsort |
| `lst[a:b]` | O(b − a) | Slicing **copies** |
| `len(lst)` | O(1) | Length is stored |
| `x in set` / `x in dict` | O(1) average | Hashing (topic 05) |
| `dict[k] = v` | O(1) average | |
| `s1 + s2` (strings) | O(len(s1) + len(s2)) | Strings are immutable (topic 04) |
| `"".join(parts)` | O(total length) | The right way to build strings |
| `min(lst)`, `max(lst)`, `sum(lst)` | O(n) | They look like one step but scan everything |

## 5. When to use / When not to

**Use Big-O analysis:**
- Before writing code, to choose between approaches ("O(n²) brute force vs O(n) with a hash map").
- In code reviews, to spot hidden quadratic behaviour (for example `x in list` inside a loop).
- In interviews. You'll always be asked "What's the time and space complexity?"
- When estimating whether a solution fits the input constraints (`n ≤ 10⁵` usually means O(n log n) or better is needed).

**Don't over-rely on it:**
- For **small inputs**, constants matter more than growth. An O(n²) insertion sort beats O(n log n) merge sort for about 10 elements.
- Big-O ignores **real-world factors** like cache locality, I/O and network latency. A "slower" algorithm with sequential memory access can beat a "faster" one in practice.
- **Readability first:** don't make simple code complex to save microseconds on tiny data.

## 6. Common patterns

How to recognise a complexity from the code's shape:

| Code shape | Typical complexity |
|---|---|
| Fixed number of statements, no loops | O(1) |
| Halving the problem each step (`n //= 2`, binary search) | O(log n) |
| Single loop over the input | O(n) |
| Loop with a halving inner loop | O(n log n) |
| Sorting, then a linear pass | O(n log n) |
| Two nested loops over the input | O(n²) |
| Nested loop where `j` starts at `i + 1` | Still O(n²): n(n−1)/2 |
| Recursion that branches twice per call with depth `n` | O(2ⁿ) |
| Generating all permutations | O(n!) |
| Loop `i = 1, 2, 4, 8, …` up to `n` | O(log n) |
| Loop `i` while `i * i <= n` | O(√n) |

**Space patterns:**
- Building an output list the size of the input: O(n).
- A fixed-size count array (for example 26 letters): O(1).
- Recursion of depth `n`: O(n) stack.
- A 2D grid or table of `n × m`: O(n · m).

## 7. Code template (Python)

Examples of each common complexity, plus a tiny timing helper to see growth for yourself.

```python
import time


def constant(nums):            # O(1) time, O(1) space
    return nums[0] if nums else None


def logarithmic(n):            # O(log n): count how many times n can be halved
    steps = 0
    while n > 1:
        n //= 2
        steps += 1
    return steps


def linear(nums):              # O(n) time, O(1) space
    best = float("-inf")
    for x in nums:
        best = max(best, x)
    return best


def linearithmic(nums):        # O(n log n): sort dominates
    return sorted(nums)


def quadratic(nums):           # O(n^2): compare every pair
    count = 0
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] == nums[j]:
                count += 1
    return count


def exponential(n):            # O(2^n): naive Fibonacci
    if n < 2:
        return n
    return exponential(n - 1) + exponential(n - 2)


def linear_space(nums):        # O(n) extra space: builds a new list
    return [x * 2 for x in nums]


def recursion_space(n):        # O(n) space from the call stack
    if n == 0:
        return 0
    return 1 + recursion_space(n - 1)


def measure(fn, arg):
    """Rough timing helper: watch how time grows when the input doubles."""
    start = time.perf_counter()
    fn(arg)
    return time.perf_counter() - start


if __name__ == "__main__":
    for n in (1_000, 2_000, 4_000):
        data = list(range(n))
        print(f"n={n:>5}  linear={measure(linear, data):.5f}s  "
              f"quadratic={measure(quadratic, data):.5f}s")
    # Doubling n: linear time roughly x2, quadratic time roughly x4.

    assert logarithmic(1024) == 10
    assert exponential(10) == 55
    assert recursion_space(100) == 100
```

## 8. Pitfalls & edge cases

- **Hidden loops.** `x in list`, `list.index()`, `list.remove()`, `min()`, `max()`, `sum()`, slicing and `str.replace()` are all O(n). One of them inside a loop makes the whole thing O(n²).
- **`a + b` is not `a × b`.** Two separate loops over different arrays is `O(a + b)`. Don't write `O(n²)` unless the loops are nested.
- **String concatenation in a loop.** `s += ch` in a loop can be O(n²) because strings are immutable. Use `"".join()`.
- **Slicing copies.** `nums[1:]` in recursion creates a new list each call. That adds O(n) time and space per call.
- **Recursion uses space.** Even "no extra variables" recursion costs O(depth) stack space. Python's default recursion limit is about 1000.
- **Average vs worst case.** Hash maps are O(1) *average* and O(n) worst case. Quicksort is O(n log n) average and O(n²) worst case. Say which one you mean.
- **Dropping terms too early.** With two inputs `n` and `m` of unknown relative size, keep both: `O(n + m)`, `O(n log m)`.
- **Input space.** Clarify whether the interviewer counts input and output space. Usually only *auxiliary* space counts.

## 9. Quick revision (cheat sheet)

- Big-O = **growth rate** as `n → ∞`, not seconds.
- **Drop constants** and **keep the dominant term**.
- Sequential steps **add**; nested steps **multiply**.
- Halving each step → **log n**.
- Order: `1 < log n < n < n log n < n² < 2ⁿ < n!`
- Constraint hints: `n ≤ 20` → exponential is OK; `n ≤ 10³` → O(n²) is OK; `n ≤ 10⁵–10⁶` → you need O(n log n) or O(n).
- Space includes **new data structures** and the **recursion stack**.
- Python traps: `x in list` O(n), `pop(0)` O(n), slicing copies, `s += c` in a loop.
- Always state **both** time and space complexity.
