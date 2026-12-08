# 07 · Stacks

> **Stage:** 02 Linear Data Structures · **Importance:** 🟠 High · **Prerequisites:** Arrays, Linked Lists
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

A **stack** is a collection where you can only add and remove items **at one end**, called the **top**.
It follows **LIFO: Last In, First Out**. The most recently added item is the first one removed.

Core operations:
- **push(x):** put `x` on top.
- **pop():** remove and return the top item.
- **peek() / top():** look at the top item without removing it.
- **is_empty():** check whether the stack is empty.

All of them are **O(1)**.

A stack is an **abstract data type (ADT)**: it describes *behaviour*, not storage. You can build one from an array (a Python `list`) or a linked list.

## 2. Real-life example (daily things)

### 🍽️ A stack of plates

You wash plates and put each one **on top** of the pile. When you need a plate, you take it **from the top**. The plate you put down last is the first one you use. You can't pull out the bottom plate without lifting everything above it.

### 🧦 Getting dressed and undressed

You put on **socks → shoes**. To undress you must reverse that: **shoes off first → then socks**. Whatever went on last comes off first. This is exactly how **matching brackets** works: `( [ { } ] )`. The most recently opened bracket must be the first one closed.

### 🥫 A tube of chips (Pringles)

You can only reach the chip at the open end. To get the bottom one, you have to eat (pop) all the ones above it.

### 🧳 Packing a suitcase

The things you pack last (on top) are the first things you take out. Pack your toothbrush last if you need it first.

### 📚 A pile of library books to return

New books go on top of the pile and you return them from the top down. The book at the bottom is the one you've had longest.

## 3. How it works (internals)

### Array-based stack (Python `list`)

```
push 3, push 7, push 1:

index:  0   1   2
       [3,  7,  1]   ← top is the END of the list (index -1)

pop() → 1          [3, 7]
```

- Use the **end** of the list as the top: `append` = push, `pop()` = pop. Both are O(1) (append is amortized).
- **Never** use the front (`insert(0, x)` / `pop(0)`), which is O(n).

### Linked-list-based stack

Push = insert at the head, pop = remove the head. Every operation is O(1) worst case (no resizing spikes), but each node costs more memory.

### The call stack: stacks inside every program

When a function calls another function, the computer **pushes a stack frame** (local variables and the return address). When the function returns, the frame is **popped**. That's why:
- **Recursion** uses O(depth) memory.
- Infinite recursion gives a **stack overflow** (in Python, `RecursionError` at a depth of about 1000).
- Any recursive algorithm can be rewritten **iteratively with an explicit stack**, for example DFS (topic 27).

### Python options

| Choice | Use when |
|---|---|
| `list` (`append` / `pop`) | ✅ The default. Simple and fast |
| `collections.deque` | You also need O(1) operations at the other end |
| `queue.LifoQueue` | Multiple **threads** share the stack (it's thread-safe but slower) |

## 4. Operations & Complexity

| Operation | Python (`list`) | Time |
|---|---|---|
| Push | `st.append(x)` | O(1) amortized |
| Pop | `st.pop()` | O(1) |
| Peek | `st[-1]` | O(1) |
| Is empty | `not st` | O(1) |
| Size | `len(st)` | O(1) |
| Search (not a stack operation) | `x in st` | O(n) |

**Space:** O(n) for n items.

**Monotonic stack algorithms:** each element is pushed once and popped at most once, so the whole pass is **O(n)** even though there's a `while` loop inside a `for` loop (amortized, see topic 02).

## 5. When to use / When not to

**Use a stack when:**
- The problem has a **nesting** or **matching** structure: brackets, HTML/XML tags, nested expressions such as `3[a2[c]]`.
- You need to **undo** or **backtrack** to the most recent state: undo history, maze solving, DFS.
- You process items and need the **most recent unresolved** one: "next greater element", "previous smaller element".
- You're **evaluating expressions**: postfix (RPN) or infix with operator precedence.
- You want to **reverse** something.
- You're converting recursion into iteration.

**Use something else when:**
- You need **FIFO** (first come, first served) → queue (topic 08).
- You need access to arbitrary elements → array.
- You need the **min or max of everything**, not just the most recent item → heap (topic 23). A *min-stack* only gives the min of what's currently in the stack.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Matching pairs** | Push openers. On a closer, pop and check that they match | Valid Parentheses |
| **Cancel adjacent items** | Compare with the top. Pop if they cancel, otherwise push | Remove Adjacent Duplicates, Backspace Compare, Asteroid Collision |
| **Expression evaluation** | Push operands. On an operator, pop two, compute, push the result | Evaluate RPN, Basic Calculator II |
| **Auxiliary min/max stack** | Store `(value, current_min)` pairs | Min Stack |
| **Monotonic stack (decreasing)** | Pop while the top is smaller than the current value; each pop finds that element's *next greater* | Daily Temperatures, Next Greater Element, Online Stock Span |
| **Monotonic stack (increasing)** | Pop while the top is larger; each pop finds that bar's left and right boundaries | Largest Rectangle in Histogram |
| **Nested decoding** | Push `(prev_string, count)` on `[`, pop and combine on `]` | Decode String |
| **Path simplification** | Split on `/`. `..` pops, `.` is ignored, names are pushed | Simplify Path |
| **Iterative DFS** | Replace recursion with an explicit stack | Tree and graph traversal (topics 20, 27) |

### Monotonic stack: the key idea

To find, for each element, the **next element to its right that is greater**:
- Keep a stack of **indices whose answer isn't known yet**. Their values are decreasing from bottom to top.
- When a new value is bigger than the value at the top index, **the new value is that index's answer**. Pop it and record the answer. Repeat.
- Push the current index.

## 7. Code template (Python)

```python
class Stack:
    """Thin wrapper around list to show the ADT. In real code, just use a list."""

    def __init__(self):
        self._items = []

    def push(self, x):
        self._items.append(x)

    def pop(self):
        if not self._items:
            raise IndexError("pop from empty stack")
        return self._items.pop()

    def peek(self):
        if not self._items:
            raise IndexError("peek from empty stack")
        return self._items[-1]

    def __len__(self):
        return len(self._items)

    def is_empty(self):
        return not self._items


# ---------- Matching pairs ----------
def is_valid_brackets(s):
    pairs = {")": "(", "]": "[", "}": "{"}
    st = []
    for c in s:
        if c in pairs:
            if not st or st.pop() != pairs[c]:
                return False
        else:
            st.append(c)
    return not st                     # leftover openers mean invalid


# ---------- Cancel adjacent items ----------
def remove_adjacent_duplicates(s):
    st = []
    for c in s:
        if st and st[-1] == c:
            st.pop()
        else:
            st.append(c)
    return "".join(st)


# ---------- Expression evaluation (postfix / RPN) ----------
def eval_rpn(tokens):
    st = []
    for t in tokens:
        if t in {"+", "-", "*", "/"}:
            b, a = st.pop(), st.pop()             # order matters: a is the left operand
            if t == "+": st.append(a + b)
            elif t == "-": st.append(a - b)
            elif t == "*": st.append(a * b)
            else: st.append(int(a / b))           # truncate toward zero (not //)
        else:
            st.append(int(t))
    return st[-1]


# ---------- Auxiliary min stack ----------
class MinStack:
    def __init__(self):
        self._st = []                  # (value, min_so_far)

    def push(self, x):
        current_min = min(x, self._st[-1][1]) if self._st else x
        self._st.append((x, current_min))

    def pop(self):
        return self._st.pop()[0]

    def top(self):
        return self._st[-1][0]

    def get_min(self):
        return self._st[-1][1]


# ---------- Monotonic decreasing stack: next greater ----------
def daily_temperatures(temps):
    """For each day, how many days until a warmer one? O(n)."""
    answer = [0] * len(temps)
    st = []                                    # indices with no warmer day found yet
    for i, t in enumerate(temps):
        while st and temps[st[-1]] < t:
            j = st.pop()
            answer[j] = i - j
        st.append(i)
    return answer


# ---------- Monotonic increasing stack: largest rectangle ----------
def largest_rectangle(heights):
    st = []                                    # indices with increasing heights
    best = 0
    for i, h in enumerate(heights + [0]):      # a sentinel 0 flushes the stack at the end
        while st and heights[st[-1]] >= h:
            height = heights[st.pop()]
            left = st[-1] + 1 if st else 0
            best = max(best, height * (i - left))
        st.append(i)
    return best


# ---------- Nested decoding ----------
def decode_string(s):
    """'3[a2[c]]' → 'accaccacc'"""
    st, cur, num = [], [], 0
    for c in s:
        if c.isdigit():
            num = num * 10 + int(c)
        elif c == "[":
            st.append((cur, num))
            cur, num = [], 0
        elif c == "]":
            prev, k = st.pop()
            cur = prev + cur * k
        else:
            cur.append(c)
    return "".join(cur)


# ---------- Path simplification ----------
def simplify_path(path):
    st = []
    for part in path.split("/"):
        if part == "..":
            if st:
                st.pop()
        elif part and part != ".":
            st.append(part)
    return "/" + "/".join(st)


if __name__ == "__main__":
    s = Stack()
    s.push(1); s.push(2)
    assert s.pop() == 2 and s.peek() == 1 and len(s) == 1

    assert is_valid_brackets("([{}])") and not is_valid_brackets("(]") and not is_valid_brackets("((")
    assert remove_adjacent_duplicates("abbaca") == "ca"
    assert eval_rpn(["2", "1", "+", "3", "*"]) == 9
    assert eval_rpn(["4", "13", "5", "/", "+"]) == 6
    assert eval_rpn(["-7", "2", "/"]) == -3          # truncates toward zero

    ms = MinStack()
    for x in [5, 3, 7, 2]:
        ms.push(x)
    assert ms.get_min() == 2
    ms.pop()
    assert ms.get_min() == 3 and ms.top() == 7

    assert daily_temperatures([73, 74, 75, 71, 69, 72, 76, 73]) == [1, 1, 4, 2, 1, 1, 0, 0]
    assert largest_rectangle([2, 1, 5, 6, 2, 3]) == 10
    assert decode_string("3[a2[c]]") == "accaccacc"
    assert decode_string("2[abc]3[cd]ef") == "abcabccdcdcdef"
    assert simplify_path("/a/./b/../../c/") == "/c"
    assert simplify_path("/../") == "/"
    print("all stack examples passed")
```

## 8. Pitfalls & edge cases

- **Popping or peeking an empty stack** raises `IndexError` in Python. Always check `if st` first.
- **Leftover items at the end.** In bracket matching, `"(("` never fails during the loop. You must check `not st` at the end.
- **Operand order.** In RPN, the first value popped is the **right** operand: `b, a = pop(), pop()`, then compute `a - b`.
- **Integer division.** `-7 // 2 == -4` in Python (floor division), but most problems want truncation toward zero, which is `int(-7 / 2) == -3`.
- **Multi-digit numbers** when parsing: build them with `num = num * 10 + digit`.
- **Strict vs non-strict comparison** in monotonic stacks (`<` vs `<=`) changes how equal values are handled. Decide deliberately.
- **Store indices, not values,** in monotonic stacks when you need distances or widths.
- **A sentinel at the end** (for example appending `0` in Largest Rectangle) flushes the remaining stack. Without it you need a second cleanup loop.
- **Recursion depth.** A deeply recursive solution can hit `RecursionError`. An explicit stack has no such limit.
- **Using `list.pop(0)` by mistake** turns your stack into a slow queue.

## 9. Quick revision (cheat sheet)

- **LIFO:** push, pop and peek are all **O(1)**.
- In Python, `list` is the stack: `append`, `pop()`, `st[-1]`, `not st`.
- Use a stack for **nesting / matching**, **undo / backtracking**, **most recent unresolved item**, **expression evaluation** and **reversal**.
- **Monotonic stack:** each element is pushed and popped once → O(n). Use it for next or previous greater or smaller elements, spans and histograms.
- **Min stack:** store `(value, min_so_far)`.
- The **call stack** is why recursion costs O(depth) space. Any recursion can become a loop with an explicit stack.
- Edge cases: empty stack, leftovers at the end, operand order, truncating division, equal values.
