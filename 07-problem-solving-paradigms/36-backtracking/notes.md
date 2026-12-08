# 36 · Backtracking

> **Stage:** 07 Problem-Solving Paradigms · **Importance:** 🟠 High · **Prerequisites:** Recursion
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Backtracking** builds a solution **one choice at a time**. After each choice it checks whether the partial solution can still work. If it can't, it **undoes the last choice** (backtracks) and tries the next option. It systematically explores every possibility, while **pruning** branches that can't lead anywhere.

```
choose → explore → un-choose

                         []
            ┌────────────┼────────────┐
           [1]          [2]          [3]          ← choice 1
         ┌──┴──┐      ┌──┴──┐      ┌──┴──┐
      [1,2] [1,3]  [2,1] [2,3]  [3,1] [3,2]       ← choice 2
        │     │      │     │      │     │
    [1,2,3] [1,3,2] ...                           ← complete: record it
           (permutations of [1, 2, 3])
```

It's DFS over a **decision tree** (the "state-space tree"). Every root-to-leaf path is one candidate solution.

Backtracking is the go-to for problems that ask for **all** solutions (all subsets, all permutations, all valid boards), or **any one** valid configuration (Sudoku, N-Queens). It's usually exponential, so the constraints are small (n ≤ 10–20).

## 2. Real-life example (daily things)

**Trying keys on a big key ring.** You try key 1. It doesn't fit, so you take it out (undo) and try key 2. No need to try key 1 again in combination with anything: one failed check ends that whole branch.

**Solving a Sudoku with a pencil.** Put a 4 in the first empty box. Move to the next box and try digits. If you hit a box where no digit 1–9 fits, **erase** back to the last box where you had other options and try the next digit there. The pencil and eraser are backtracking. Noticing early that "this row already has a 4" is pruning.

**Packing a suitcase.** You put items in one by one. When the zip won't close, you take out the last item and try a different one. You don't empty the whole bag and start over.

**Choosing an outfit from your wardrobe.** Shirt → trousers → shoes. If the trousers clash with the shirt, you skip every shoe option for that combo (pruning) and try other trousers. Listing every outfit that "works" is exactly what backtracking does.

**Walking a maze.** At each junction, pick a path. At a dead end, walk back to the last junction and take the next path (DFS with undo, as in topic 27).

## 3. How it works (internals)

**The universal template:**

```
def backtrack(state, choices):
    if state is a complete solution:
        record a COPY of state
        return
    for choice in choices:
        if not valid(choice):  continue        ← pruning
        make(choice)                           ← choose
        backtrack(state, next_choices)         ← explore
        undo(choice)                           ← un-choose
```

Three things decide every backtracking problem:
1. **What's a choice at each step?** (include/exclude an element, which number to place next, which cell to move to)
2. **When is the state complete?** (length n, target sum reached, the board filled)
3. **What's invalid?** (sum exceeded, number already used, queen attacked)

**The three classic shapes:**

| Shape | Choice at each level | Size of the answer | Key trick |
|---|---|---|---|
| **Subsets** | Pick the next element from index `start` onwards | 2ⁿ | Pass `i + 1` so you never look back |
| **Combinations** (size k / sum target) | Same as subsets, stop at size k or target | C(n, k) | Prune when remaining elements are too few / the sum is too big |
| **Permutations** | Any **unused** element | n! | A `used[]` array (or swapping) |

**Handling duplicates** (input like `[1, 2, 2]`): **sort first**, then at the same level skip `nums[i]` if it equals `nums[i-1]` (and, for permutations, if `nums[i-1]` isn't currently used). This avoids generating the same subset or permutation twice.

**Reuse allowed (Combination Sum):** recurse with `i` instead of `i + 1`, so the same element can be picked again.

**Pruning makes the difference.** Without pruning, N-Queens tries nⁿ placements. With "one queen per row" plus column and diagonal checks, it's closer to n! and much less in practice.

**Copy when recording.** `result.append(path)` stores a reference to a list that keeps changing. Use `path[:]` (or `list(path)`).

## 4. Operations & Complexity

| Problem | Time | Space (recursion + path) |
|---|---|---|
| All subsets | O(n · 2ⁿ) (2ⁿ subsets × copy cost n) | O(n) |
| Combinations of size k | O(k · C(n, k)) | O(k) |
| All permutations | O(n · n!) | O(n) |
| Combination Sum (target T, smallest value m) | Exponential, about O(n^(T/m)) | O(T/m) |
| N-Queens | O(n!) roughly | O(n) |
| Sudoku | Up to 9^(empty cells), tiny in practice with pruning | O(81) |
| Word Search (grid R·C, word L) | O(R · C · 3^L) | O(L) |

Rule of thumb: **n ≤ 20** suggests 2ⁿ subsets, **n ≤ 10** suggests n! permutations.

## 5. When to use / When not to

✅ **Use backtracking when:**
- The problem asks for **all** solutions: "return all subsets / permutations / combinations / partitions / valid IP addresses".
- You need **any one valid configuration** under constraints: Sudoku, N-Queens, word search.
- The constraints are **small** (n ≤ 15 or so), which hints that exponential time is expected.
- Choices are made in sequence and invalid partial solutions can be detected early.

❌ **Don't use it when:**
- You only need the **count** or the **best** value and subproblems repeat. That's **DP** (topics 38–39), which turns exponential into polynomial.
- A **greedy** choice is provably optimal (topic 37).
- n is large (like 10⁵). Exponential search won't finish.
- The search is over a graph's shortest path: BFS/Dijkstra.

## 6. Common patterns

| Pattern | Idea | Example problems |
|---|---|---|
| **Subsets** | Record at every node, recurse from `i + 1` | 78, 90 (duplicates) |
| **Combinations** | Stop at size k | 77, 216 |
| **Combination sum** | Reuse: recurse with `i`; no reuse: `i + 1` + skip duplicates | 39, 40 |
| **Permutations** | `used[]`, record at depth n | 46, 47 (duplicates) |
| **Partitioning a string** | Choose the end of the next piece, check it's valid | 131 Palindrome Partitioning, 93 IP Addresses |
| **Build a string with rules** | Track counts so far | 22 Generate Parentheses, 17 Phone Letters |
| **Grid search** | Mark the cell, recurse 4 ways, unmark | 79 Word Search |
| **Constraint placement** | Sets for columns / diagonals / boxes | 51 N-Queens, 37 Sudoku |
| **Partition into k groups** | Fill buckets, prune with sorting + symmetry | 698 |
| **Bitmask instead of `used[]`** | `used` as an int when n ≤ 16 | 698, 526 |

## 7. Code template (Python)

```python
# ---------- 1. Subsets (LC 78) ----------
def subsets(nums):
    res, path = [], []

    def bt(start):
        res.append(path[:])                 # every node is a valid subset
        for i in range(start, len(nums)):
            path.append(nums[i])            # choose
            bt(i + 1)                       # explore (never look back)
            path.pop()                      # un-choose

    bt(0)
    return res


# ---------- 2. Subsets with duplicates (LC 90): sort + skip ----------
def subsets_with_dup(nums):
    nums = sorted(nums)
    res, path = [], []

    def bt(start):
        res.append(path[:])
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i - 1]:
                continue                    # same value at the same level → duplicate branch
            path.append(nums[i])
            bt(i + 1)
            path.pop()

    bt(0)
    return res


# ---------- 3. Combination Sum (LC 39): reuse allowed ----------
def combination_sum(candidates, target):
    candidates = sorted(candidates)
    res, path = [], []

    def bt(start, remaining):
        if remaining == 0:
            res.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                break                       # sorted → everything after is too big too
            path.append(candidates[i])
            bt(i, remaining - candidates[i])   # i, not i + 1: reuse allowed
            path.pop()

    bt(0, target)
    return res


# ---------- 4. Permutations (LC 46) with used[] ----------
def permutations(nums):
    res, path, used = [], [], [False] * len(nums)

    def bt():
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True
            path.append(nums[i])
            bt()
            path.pop()
            used[i] = False

    bt()
    return res


# ---------- 5. Permutations with duplicates (LC 47) ----------
def permute_unique(nums):
    nums = sorted(nums)
    res, path, used = [], [], [False] * len(nums)

    def bt():
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue                    # use equal values only in left-to-right order
            used[i] = True
            path.append(nums[i])
            bt()
            path.pop()
            used[i] = False

    bt()
    return res


# ---------- 6. Generate Parentheses (LC 22): counts as constraints ----------
def generate_parenthesis(n):
    res = []

    def bt(s, opened, closed):
        if len(s) == 2 * n:
            res.append(s)
            return
        if opened < n:
            bt(s + "(", opened + 1, closed)
        if closed < opened:                 # only close what's open
            bt(s + ")", opened, closed + 1)

    bt("", 0, 0)
    return res


# ---------- 7. Palindrome Partitioning (LC 131) ----------
def partition(s):
    res, path = [], []

    def bt(start):
        if start == len(s):
            res.append(path[:])
            return
        for end in range(start + 1, len(s) + 1):
            piece = s[start:end]
            if piece == piece[::-1]:        # prune non-palindromes
                path.append(piece)
                bt(end)
                path.pop()

    bt(0)
    return res


# ---------- 8. N-Queens (LC 51): sets for columns and diagonals ----------
def solve_n_queens(n):
    res, cols, diag, anti = [], set(), set(), set()
    board = [["."] * n for _ in range(n)]

    def bt(r):
        if r == n:
            res.append(["".join(row) for row in board])
            return
        for c in range(n):
            if c in cols or (r - c) in diag or (r + c) in anti:
                continue                    # attacked
            cols.add(c); diag.add(r - c); anti.add(r + c)
            board[r][c] = "Q"
            bt(r + 1)
            board[r][c] = "."
            cols.remove(c); diag.remove(r - c); anti.remove(r + c)

    bt(0)
    return res


# ---------- 9. Word Search (LC 79): grid backtracking ----------
def exist(board, word):
    rows, cols = len(board), len(board[0])
    board = [row[:] for row in board]

    def bt(r, c, i):
        if i == len(word):
            return True
        if not (0 <= r < rows and 0 <= c < cols) or board[r][c] != word[i]:
            return False
        saved, board[r][c] = board[r][c], "#"      # mark as used
        found = any(bt(r + dr, c + dc, i + 1) for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)))
        board[r][c] = saved                          # unmark
        return found

    return any(bt(r, c, 0) for r in range(rows) for c in range(cols))


if __name__ == "__main__":
    assert sorted(subsets([1, 2, 3])) == sorted([[], [1], [2], [3], [1, 2], [1, 3], [2, 3], [1, 2, 3]])
    assert len(subsets(list(range(10)))) == 1024
    assert sorted(subsets_with_dup([1, 2, 2])) == [[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]
    assert combination_sum([2, 3, 6, 7], 7) == [[2, 2, 3], [7]]
    assert combination_sum([2], 1) == []
    assert len(permutations([1, 2, 3])) == 6 and [3, 2, 1] in permutations([1, 2, 3])
    assert permute_unique([1, 1, 2]) == [[1, 1, 2], [1, 2, 1], [2, 1, 1]]
    assert generate_parenthesis(3) == ["((()))", "(()())", "(())()", "()(())", "()()()"]
    assert partition("aab") == [["a", "a", "b"], ["aa", "b"]]
    assert len(solve_n_queens(4)) == 2 and len(solve_n_queens(8)) == 92
    assert solve_n_queens(4)[0] == [".Q..", "...Q", "Q...", "..Q."]
    grid = [list("ABCE"), list("SFCS"), list("ADEE")]
    assert exist(grid, "ABCCED") and exist(grid, "SEE") and not exist(grid, "ABCB")
    print("all backtracking examples passed")
```

## 8. Pitfalls & edge cases

- **Appending the path itself.** `res.append(path)` stores one shared list, so every answer ends up as the final (empty) state. Append `path[:]`.
- **Forgetting to undo.** Every `append` / `add` / mark needs a matching `pop` / `remove` / unmark **after** the recursive call, on every path, including early returns.
- **Duplicates.** Without sorting + the "same value at the same level" skip, `[1, 2, 2]` produces `[1, 2]` twice. For permutations the extra condition is `not used[i-1]`.
- **`i` vs `i + 1`.** Recursing with `i` allows reusing an element (Combination Sum). `i + 1` doesn't (Combination Sum II, subsets). Using `0` generates permutations of combinations (duplicates in different orders).
- **Pruning with `break` vs `continue`.** `break` is only safe when the candidates are **sorted** and everything after is also invalid.
- **Strings vs lists.** Building strings with `s + ch` creates a new string each call, so there's nothing to undo, but it costs O(L) per step. Lists with append/pop are cheaper for long paths.
- **Grid search: restore the cell** even when the search succeeds, if the board is reused afterwards.
- **Exponential blow-up.** Check the constraints. If n is 30+ and you only need a count or an optimum, you likely want DP or greedy.
- **Empty input.** Subsets of `[]` is `[[]]` (one empty subset), not `[]`.

## 9. Quick revision (cheat sheet)

```
choose → explore → un-choose  (DFS over the decision tree)

def bt(start, ...):
    if complete: res.append(path[:]); return
    for i in range(start, n):
        if invalid: continue / break (sorted)
        path.append(x[i]); bt(i + 1 ...); path.pop()

Subsets:      record at EVERY node, recurse i+1          O(n·2ⁿ)
Combinations: stop at size k / target                      O(k·C(n,k))
Permutations: used[], record at depth n                    O(n·n!)
Reuse allowed → recurse with i
Duplicates → sort + skip nums[i] == nums[i-1] at same level (perms: and not used[i-1])
Constraint placement → sets (cols, r-c, r+c, boxes)
Only need count/best + overlapping subproblems → DP instead
```
