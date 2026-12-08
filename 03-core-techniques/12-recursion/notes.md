# 12 · Recursion

> **Stage:** 03 Core Techniques · **Importance:** 🔴 Critical · **Prerequisites:** Stacks
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Recursion** is when a function **calls itself** to solve a **smaller version of the same problem**.

Every correct recursive function has two parts:
1. **Base case:** the smallest input, answered directly without recursing. This is what makes the recursion **stop**.
2. **Recursive case:** break the problem into smaller sub-problems, call yourself on them, and **combine** the results.

```python
def factorial(n):
    if n <= 1:                     # base case
        return 1
    return n * factorial(n - 1)    # recursive case: a smaller problem + combine
```

Recursion is the foundation for **trees** (topic 20), **divide & conquer** (topics 15, 16, 19), **DFS** (topic 27), **backtracking** (topic 36) and **dynamic programming** (topic 38). Getting comfortable with it now pays off for the rest of the roadmap.

## 2. Real-life example (daily things)

### 🪆 Russian nesting dolls (Matryoshka)

To find the tiniest doll, you **open a doll**, and inside is a **smaller doll of the same kind**. You repeat the same action on it. When you reach a doll that **doesn't open**, you stop. That's the **base case**.

### 🎬 "What row am I sitting in?" at the cinema

It's dark and you can't count the rows. So you ask the person in front: *"What row are you in?"* They don't know either, so they ask the person in front of *them*, and so on.
- The person in the **front row** knows the answer: "Row 1". That's the **base case**.
- They answer the person behind them, who says "then I'm row 2", and so on back to you.

Two phases happen:
- **Going down** (asking forward): each person *waits* for an answer. These are the frames piling up on the **call stack**.
- **Coming back up** (answers passed backward): each person **adds 1** to the answer. That's the **combine** step.

If nobody were in the front row, the questions would never end. That's **infinite recursion → stack overflow**.

### 🪞 Two mirrors facing each other

You see a reflection of a reflection of a reflection… forever. That's recursion **without a base case**. In code, Python stops it with a `RecursionError`.

### 📁 Cleaning out a cupboard with boxes inside boxes

"To empty a box: take out each item. If an item is itself a box, **empty that box the same way**." You don't need a separate rule for boxes at each depth. One rule handles any amount of nesting.

## 3. How it works (internals)

### The call stack

Each call gets its own **stack frame** with its own local variables and the place to return to. Frames are **pushed** on a call and **popped** on return (topic 07).

```
factorial(4)
 └─ 4 * factorial(3)
         └─ 3 * factorial(2)
                 └─ 2 * factorial(1)
                         └─ returns 1          ← base case
                 └─ returns 2 * 1 = 2
         └─ returns 3 * 2 = 6
 └─ returns 4 * 6 = 24
```

The maximum number of frames alive at once is the **recursion depth**, and that's your **space complexity** (O(depth)), even if you allocate nothing else.

### Python specifics

- The default recursion limit is about **1000** frames (`sys.getrecursionlimit()`). Going deeper raises `RecursionError`.
- `sys.setrecursionlimit(10**6)` raises the limit, but a very deep recursion can still **crash the interpreter** (C stack overflow). Prefer an **iterative** solution for very deep inputs (for example a linked list with 10⁵ nodes).
- Python does **not** do **tail-call optimisation**. Even tail-recursive functions use O(depth) stack.
- `functools.lru_cache` / `functools.cache` add **memoization** with a single decorator.

### How to think recursively: the "leap of faith"

1. **Define what the function returns** in one sentence ("`height(node)` returns the height of the subtree rooted at `node`").
2. **Trust** that the recursive call returns the correct answer for the smaller input. Don't trace it all the way down.
3. Ask: **"Given the answers for the smaller pieces, how do I build the answer for this input?"**
4. Handle the **base case(s)**, the inputs that can't be made smaller.

### The recursion tree and its cost

Draw each call as a node and its sub-calls as children.
- **Time** ≈ (number of nodes in the tree) × (work done in each call).
- **Space** ≈ the **height** of the tree (the max depth), plus any data you allocate.

```
fib(5) with naive recursion → about 2ⁿ calls, because the same values are recomputed again and again:
                fib(5)
            /           \
        fib(4)          fib(3)
        /    \          /    \
    fib(3) fib(2)   fib(2) fib(1)
     ...
```

**Memoization** (caching results) collapses the tree to **n distinct calls**, so O(2ⁿ) becomes **O(n)**. That's the bridge to dynamic programming (topic 38).

### Head vs tail recursion

- **Head (post-order) processing:** recurse first, then do the work. It runs on the way **back up** (for example printing a list in reverse).
- **Tail (pre-order) processing:** do the work first, then recurse. It runs on the way **down**.

## 4. Operations & Complexity

| Recursion shape | Example | Time | Space (stack) |
|---|---|---|---|
| One call, n − 1 each step | factorial, sum of a list | O(n) | O(n) |
| One call, n / 2 each step | fast power, binary search | O(log n) | O(log n) |
| Two calls, n − 1 each step | naive Fibonacci, Tower of Hanoi | O(2ⁿ) | O(n) |
| Two calls, n / 2 each, plus O(n) work | merge sort | O(n log n) | O(n) |
| Two calls, n − 1, **memoized** | Fibonacci with a cache | O(n) | O(n) |
| Branch over every element: include or exclude | subsets | O(2ⁿ · n) | O(n) |
| Branch over the remaining elements | permutations | O(n! · n) | O(n) |

**The Master Theorem** (for `T(n) = a·T(n/b) + O(nᵈ)`) gives divide & conquer costs quickly. It's covered in topic 19.

## 5. When to use / When not to

**Use recursion when:**
- The problem is **self-similar**: trees, nested lists, nested folders, JSON, expression parsing (`3[a2[c]]`).
- You're doing **divide & conquer**: split, solve the halves, combine (merge sort, quicksort).
- You need to **explore all possibilities**: subsets, permutations, combinations, puzzles (backtracking, topic 36).
- The definition is naturally recursive: Fibonacci, factorial, the GCD `gcd(a, b) = gcd(b, a % b)`.
- It makes the code **much clearer** than the iterative version, as with tree traversals.

**Prefer iteration when:**
- A simple loop does the job (summing an array, iterating a linked list in production code).
- **The depth can be very large** (more than about 1000 in Python): long linked lists, deep chains, huge n.
- Performance is critical. Function calls have overhead in Python.
- There are overlapping sub-problems and you can't memoize. Use bottom-up DP (topic 38).

Any recursion can be converted to iteration with an **explicit stack** (topic 07).

## 6. Common patterns

| Pattern | Shape | Example problems |
|---|---|---|
| **Linear reduction** | `f(n) = combine(n, f(n − 1))` | Factorial, sum, Climbing Stairs (with memo) |
| **Index-based recursion** | `f(arr, i)` instead of slicing | Sum of an array, palindrome check |
| **Halving** | `f(n) = combine(f(n / 2))` | Pow(x, n), Count Good Numbers |
| **Binary / multi-branch** | `f(n) = f(n − 1) + f(n − 2)` | Fibonacci, Tribonacci, Climbing Stairs |
| **Memoized recursion** | Cache `f(args)` | Fibonacci, Climbing Stairs (leads into topic 38) |
| **Recursion on linked lists** | `f(head) = combine(head, f(head.next))` | Reverse List, Merge Lists, Swap Nodes in Pairs |
| **Recursion on structure** | Recurse into nested items | Flatten a nested list, Decode String |
| **Divide by an operator** | Split the expression at each operator | Different Ways to Add Parentheses |
| **Generate all (choose / don't choose)** | Two branches per element | Subsets, Generate Parentheses (preview of topic 36) |
| **Recursive pattern / grammar** | Relate row n to row n − 1 | K-th Symbol in Grammar, Tower of Hanoi |

## 7. Code template (Python)

```python
from functools import lru_cache


# ---------- Linear recursion ----------
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)


def array_sum(nums, i=0):
    """Index-based: no slicing, so O(n) time and O(n) stack."""
    if i == len(nums):
        return 0
    return nums[i] + array_sum(nums, i + 1)


def is_palindrome(s, lo=0, hi=None):
    if hi is None:
        hi = len(s) - 1
    if lo >= hi:
        return True
    return s[lo] == s[hi] and is_palindrome(s, lo + 1, hi - 1)


# ---------- Halving: fast power, O(log n) ----------
def power(x, n):
    if n < 0:
        return 1 / power(x, -n)
    if n == 0:
        return 1
    half = power(x, n // 2)          # compute once and reuse
    return half * half if n % 2 == 0 else half * half * x


# ---------- Binary recursion: naive vs memoized ----------
def fib_naive(n):                    # O(2^n)
    return n if n < 2 else fib_naive(n - 1) + fib_naive(n - 2)


@lru_cache(maxsize=None)
def fib_memo(n):                     # O(n)
    return n if n < 2 else fib_memo(n - 1) + fib_memo(n - 2)


# ---------- Recursion on linked lists ----------
class ListNode:
    def __init__(self, val=0, next=None):
        self.val, self.next = val, next


def reverse_list(head):
    if head is None or head.next is None:
        return head                  # base case: 0 or 1 nodes
    new_head = reverse_list(head.next)
    head.next.next = head            # the next node now points back to me
    head.next = None
    return new_head


# ---------- Recursion on structure ----------
def flatten(nested):
    """[1, [2, [3, 4]], 5] → [1, 2, 3, 4, 5]"""
    out = []
    for item in nested:
        if isinstance(item, list):
            out.extend(flatten(item))
        else:
            out.append(item)
    return out


# ---------- Generate all: choose / don't choose ----------
def subsets(nums):
    result, path = [], []

    def go(i):
        if i == len(nums):
            result.append(path[:])   # copy, because path keeps changing
            return
        go(i + 1)                    # don't take nums[i]
        path.append(nums[i])         # take nums[i]
        go(i + 1)
        path.pop()                   # undo: this is backtracking

    go(0)
    return result


# ---------- Recursive pattern: Tower of Hanoi ----------
def hanoi(n, src="A", dst="C", via="B", moves=None):
    if moves is None:
        moves = []
    if n == 0:
        return moves
    hanoi(n - 1, src, via, dst, moves)   # move n-1 disks out of the way
    moves.append((src, dst))             # move the biggest disk
    hanoi(n - 1, via, dst, src, moves)   # move n-1 disks on top of it
    return moves


# ---------- Converting recursion to iteration with an explicit stack ----------
def flatten_iterative(nested):
    out, stack = [], [iter(nested)]
    while stack:
        for item in stack[-1]:
            if isinstance(item, list):
                stack.append(iter(item))
                break
            out.append(item)
        else:
            stack.pop()                  # the current list is exhausted
    return out


if __name__ == "__main__":
    assert factorial(5) == 120 and factorial(0) == 1
    assert array_sum([1, 2, 3, 4]) == 10 and array_sum([]) == 0
    assert is_palindrome("racecar") and not is_palindrome("abca") and is_palindrome("")
    assert power(2, 10) == 1024 and power(2, -2) == 0.25 and power(5, 0) == 1
    assert fib_naive(15) == fib_memo(15) == 610
    assert fib_memo(200) == 280571172992510140037611932413038677189525

    head = ListNode(1, ListNode(2, ListNode(3)))
    r = reverse_list(head)
    assert [r.val, r.next.val, r.next.next.val] == [3, 2, 1] and r.next.next.next is None

    assert flatten([1, [2, [3, 4]], 5]) == [1, 2, 3, 4, 5]
    assert flatten_iterative([1, [2, [3, [4]]], [], 5]) == [1, 2, 3, 4, 5]
    assert sorted(subsets([1, 2, 3])) == [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
    assert len(hanoi(3)) == 7 and hanoi(1) == [("A", "C")]
    print("all recursion examples passed")
```

## 8. Pitfalls & edge cases

- **A missing or wrong base case** → infinite recursion → `RecursionError`. Make sure **every** path reaches a base case. Check n = 0, n = 1, negative n, an empty list and `None`.
- **Not making progress.** The recursive call must get closer to the base case (`n - 1`, `i + 1`, `node.left`).
- **Slicing in recursive calls** (`f(nums[1:])`) copies the data each time → O(n²) time and space. Pass indices instead.
- **Forgetting to `return` the recursive result.** Writing `f(n - 1)` instead of `return f(n - 1)` makes the function return `None`.
- **Recomputing the same thing.** Naive Fibonacci is O(2ⁿ). Memoize, or store `half = power(x, n // 2)` once instead of calling it twice.
- **Shared mutable state.** When collecting results, append a **copy** (`path[:]`), not `path` itself.
- **Mutable default arguments.** `def f(x, acc=[])` reuses the *same* list across calls. Use `None` and create the list inside, as `hanoi` does.
- **Depth limits.** Python's limit is about 1000. For long linked lists or deep inputs, use iteration.
- **`lru_cache` with unhashable arguments** (lists, dicts) raises `TypeError`. Pass tuples or indices instead.
- **Stack space counts.** Always include O(depth) in your space-complexity answer.

## 9. Quick revision (cheat sheet)

- Recursion = **base case** + **recursive case** (a smaller problem, then combine).
- **Leap of faith:** define what f returns, trust the smaller call, combine.
- Each call is a **stack frame** → space = O(max depth). Python's limit is about **1000** and there's no tail-call optimisation.
- Time ≈ number of calls × work per call. Draw the **recursion tree**.
- Two branches with depth n → **O(2ⁿ)**. Memoize with `@lru_cache` → usually polynomial.
- Halving (`n // 2`) → **O(log n)** depth.
- Pass **indices**, not slices. Append **copies** of paths. Never use mutable default arguments.
- Any recursion can be turned into a loop with an **explicit stack**.
- Leads into trees (20), divide & conquer (19), DFS (27), backtracking (36) and DP (38).
