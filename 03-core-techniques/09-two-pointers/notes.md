# 09 · Two Pointers

> **Stage:** 03 Core Techniques · **Importance:** 🔴 Critical · **Prerequisites:** Arrays, Strings
> **Status:** ✅ Content ready

[⬅ Stage overview](../README.md) · [Practice problems ➡](problems.md)

---

## 1. What is it?

**Two pointers** is a technique where you keep **two indices** (pointers) into a sequence and move them in a coordinated way, so you can solve a problem in **one pass**.
It often turns an **O(n²)** "check every pair" solution into **O(n)**, with **O(1)** extra space.

It's not a data structure but a *way of walking* through arrays, strings or linked lists. There are three main flavours:

| Flavour | Pointer movement | Typical use |
|---|---|---|
| **Opposite ends** | `left` starts at 0, `right` at n − 1, and they move toward each other | Pair sums in **sorted** arrays, palindromes, reversing, container problems |
| **Same direction (reader/writer)** | `fast` reads every element, `slow` marks where to write | In-place filtering, removing duplicates, partitioning |
| **Fast & slow (different speeds)** | One moves 1 step, the other 2 | Cycle detection, middle of a linked list (topic 06) |

There's also a fourth variant: **one pointer per sequence**, walking two arrays or strings at once (merging, subsequence checks).

## 2. Real-life example (daily things)

### 🎁 Spending a gift card exactly

You have a ₹1,000 gift card and a price list **sorted from cheapest to most expensive**. You want to buy **two items** that use the card exactly.
- Put your left finger on the **cheapest** item and your right finger on the **most expensive** one.
- Total **too high**? Move the right finger to a cheaper item.
- Total **too low**? Move the left finger to a pricier item.
- Total **exactly ₹1,000**? Done.

Each step rules out an item for good, so you scan the list **once** instead of trying every pair. That's the **opposite-ends** pattern, and it only works because the list is **sorted**.

### 📖 Checking a palindrome with two friends

To check whether "RACECAR" reads the same both ways, one friend reads from the **start** and the other from the **end**. They compare letters and step toward each other until they meet.

### 🧺 Sorting good apples from bad (reader / writer)

You go through a basket of apples one by one (**reader**). Each good apple goes on the shelf at the next free spot (**writer**). Bad ones are skipped. When you're done, the shelf's first slots hold only good apples, in their original order, and you never needed a second basket. That's in-place filtering.

### 👫 Merging two queues of students by height

Two lines of students, each already sorted by height, need to merge into one sorted line. A teacher stands at the front of each line, sends the shorter of the two front students forward, and repeats. That's **one pointer per sequence**.

### 🏃 Two runners on a circular track

A fast runner and a slow runner start together. On a **circular** track, the fast one eventually **laps** the slow one. On a straight track, the fast one just reaches the end. That's how fast & slow pointers detect a cycle.

## 3. How it works (internals)

### Why opposite ends works on sorted arrays

With a sorted array and the target sum `T`:
- If `a[l] + a[r] > T`, then `a[r]` is too big to pair with **any** element from `l` onwards, because they're all ≥ `a[l]`. So `r -= 1` safely discards `a[r]`.
- If `a[l] + a[r] < T`, then `a[l]` is too small to pair with anything up to `r`. So `l += 1` safely discards `a[l]`.

Each step removes one candidate, so there are at most n steps: **O(n)**. The real idea is **eliminating many pairs at once** without checking them.

### Why reader/writer works

**Invariant:** everything before `slow` is the "kept" output so far.
- `fast` examines each element once.
- When an element should be kept, write it at `slow` and advance `slow`.
- At the end, `a[:slow]` is the answer, and only O(1) extra space was used.

### Turning brute force into two pointers

1. Write the O(n²) double loop: `for i … for j > i …`.
2. Ask: **"After checking (i, j), can I rule out a whole row or column of pairs?"** That usually needs **sorted** data or a **monotonic** property.
3. If so, replace the inner loop with a pointer that never moves backwards.

### 3Sum and k-Sum

Sort, then **fix one element** and run opposite-ends two pointers on the rest. That's O(n²) instead of O(n³). For 4Sum, fix two elements → O(n³).

## 4. Operations & Complexity

| Problem shape | Brute force | Two pointers | Extra space |
|---|---|---|---|
| Pair with target sum (sorted) | O(n²) | **O(n)** | O(1) |
| Pair with target sum (unsorted) | O(n²) | O(n log n) sort + O(n) | O(1)* (a hash map gives O(n) time, O(n) space) |
| Palindrome check | — | **O(n)** | O(1) |
| Remove duplicates / filter in place | O(n²) with shifting | **O(n)** | O(1) |
| Merge two sorted arrays | O((n+m) log(n+m)) re-sort | **O(n + m)** | O(n + m) output |
| 3Sum | O(n³) | **O(n²)** | O(1)* |
| Container With Most Water | O(n²) | **O(n)** | O(1) |
| Trapping Rain Water | O(n²) | **O(n)** | O(1) |
| Linked list cycle | O(n) with a set | **O(n)** | **O(1)** |

\* Not counting the space Python's sort uses or the output list.

## 5. When to use / When not to

**Strong signals for two pointers:**
- The input is **sorted**, or sorting it doesn't break the problem.
- "Find a **pair / triplet** with sum, difference or product X."
- "Do it **in place** with **O(1) extra space**."
- Palindromes, reversing, comparing from both ends.
- Two sorted sequences to merge, intersect or compare.
- Linked list: middle, cycle, k-th from end.

**Use something else when:**
- The data is **unsorted** and you need the **original indices** → a hash map (Two Sum, topic 05).
- You need a **contiguous subarray** with some property → **sliding window** (topic 10), which is a specialised same-direction two-pointer technique.
- The subarray sum condition involves **negative numbers** → prefix sums + hash map (topic 11).

## 6. Common patterns

| Pattern | Template idea | Example problems |
|---|---|---|
| **Opposite ends: pair sum** | `while l < r`: compare the sum, move one side | Two Sum II, 3Sum, 3Sum Closest, 4Sum, Boats to Save People |
| **Opposite ends: symmetric check** | Compare `a[l]` and `a[r]`, move both | Valid Palindrome, Valid Palindrome II, Reverse String |
| **Opposite ends: greedy area** | Always move the **shorter** side | Container With Most Water, Trapping Rain Water |
| **Opposite ends: fill from the back** | Bigger magnitudes sit at the ends | Squares of a Sorted Array |
| **Reader / writer** | `slow` writes the elements you keep | Remove Duplicates (I & II), Move Zeroes, Remove Element |
| **Partition (Dutch national flag)** | Three pointers: `low`, `mid`, `high` | Sort Colors, Sort Array By Parity |
| **One pointer per sequence** | Advance the pointer of the smaller element | Merge Sorted Array, Is Subsequence, Intersection II |
| **Fast & slow** | 1 step vs 2 steps | Linked List Cycle, Find the Duplicate Number, Happy Number |

## 7. Code template (Python)

```python
# ---------- Opposite ends: pair with target sum in a sorted array ----------
def pair_sum_sorted(nums, target):
    l, r = 0, len(nums) - 1
    while l < r:
        s = nums[l] + nums[r]
        if s == target:
            return [l, r]
        if s < target:
            l += 1          # need a bigger sum
        else:
            r -= 1          # need a smaller sum
    return []


# ---------- Opposite ends: 3Sum (sort + fix one + two pointers) ----------
def three_sum(nums):
    nums = sorted(nums)
    res = []
    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue                            # skip duplicate anchors
        if nums[i] > 0:
            break                               # every remaining number is positive
        l, r = i + 1, len(nums) - 1
        while l < r:
            s = nums[i] + nums[l] + nums[r]
            if s < 0:
                l += 1
            elif s > 0:
                r -= 1
            else:
                res.append([nums[i], nums[l], nums[r]])
                l, r = l + 1, r - 1
                while l < r and nums[l] == nums[l - 1]:
                    l += 1                      # skip duplicate second numbers
    return res


# ---------- Opposite ends: greedy area ----------
def max_area(height):
    l, r, best = 0, len(height) - 1, 0
    while l < r:
        best = max(best, (r - l) * min(height[l], height[r]))
        if height[l] < height[r]:
            l += 1          # the shorter wall limits the area, so move it
        else:
            r -= 1
    return best


def trap_rain_water(height):
    l, r = 0, len(height) - 1
    left_max = right_max = water = 0
    while l < r:
        if height[l] < height[r]:
            left_max = max(left_max, height[l])
            water += left_max - height[l]
            l += 1
        else:
            right_max = max(right_max, height[r])
            water += right_max - height[r]
            r -= 1
    return water


# ---------- Opposite ends: fill output from the back ----------
def sorted_squares(nums):
    n = len(nums)
    out = [0] * n
    l, r = 0, n - 1
    for k in range(n - 1, -1, -1):
        if abs(nums[l]) > abs(nums[r]):
            out[k] = nums[l] ** 2
            l += 1
        else:
            out[k] = nums[r] ** 2
            r -= 1
    return out


# ---------- Reader / writer: keep at most 2 copies of each value (sorted input) ----------
def remove_duplicates_keep_k(nums, k=2):
    slow = 0
    for x in nums:
        if slow < k or nums[slow - k] != x:
            nums[slow] = x
            slow += 1
    return slow                                  # nums[:slow] is the answer


# ---------- Partition: Dutch national flag (0s, 1s, 2s) ----------
def sort_colors(nums):
    low, mid, high = 0, 0, len(nums) - 1
    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1                            # don't advance mid: the swapped-in value is unchecked
    return nums


# ---------- One pointer per sequence ----------
def is_subsequence(s, t):
    i = 0
    for c in t:
        if i < len(s) and s[i] == c:
            i += 1
    return i == len(s)


# ---------- Fast & slow on an array (Floyd): find the duplicate in 1..n ----------
def find_duplicate(nums):
    slow = fast = nums[0]
    while True:
        slow, fast = nums[slow], nums[nums[fast]]
        if slow == fast:
            break
    slow = nums[0]
    while slow != fast:
        slow, fast = nums[slow], nums[fast]
    return slow


if __name__ == "__main__":
    assert pair_sum_sorted([2, 7, 11, 15], 9) == [0, 1]
    assert pair_sum_sorted([1, 2], 10) == []
    assert three_sum([-1, 0, 1, 2, -1, -4]) == [[-1, -1, 2], [-1, 0, 1]]
    assert three_sum([0, 0, 0, 0]) == [[0, 0, 0]]
    assert max_area([1, 8, 6, 2, 5, 4, 8, 3, 7]) == 49
    assert trap_rain_water([0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]) == 6
    assert sorted_squares([-4, -1, 0, 3, 10]) == [0, 1, 9, 16, 100]
    arr = [0, 0, 1, 1, 1, 1, 2, 3, 3]
    k = remove_duplicates_keep_k(arr)
    assert arr[:k] == [0, 0, 1, 1, 2, 3, 3]
    assert sort_colors([2, 0, 2, 1, 1, 0]) == [0, 0, 1, 1, 2, 2]
    assert is_subsequence("ace", "abcde") and not is_subsequence("aec", "abcde")
    assert find_duplicate([1, 3, 4, 2, 2]) == 2 and find_duplicate([3, 1, 3, 4, 2]) == 3
    print("all two-pointer examples passed")
```

## 8. Pitfalls & edge cases

- **Opposite ends needs sorted data** for pair-sum problems. Sorting destroys the original indices, so store `(value, index)` pairs if you need them.
- **`l < r` vs `l <= r`.** For pairs, use `l < r` (an element can't pair with itself). Use `<=` when a single middle element still needs processing, as in the Dutch flag's `mid <= high`.
- **Infinite loops.** Every branch must move at least one pointer.
- **Duplicates in 3Sum and 4Sum.** Skip equal anchors and equal second values, or you'll return repeated triplets.
- **The Dutch flag swap with `high`:** don't advance `mid` after swapping with `high`, because the swapped-in value hasn't been examined yet.
- **Empty and single-element inputs.** `len(nums) - 1` is −1 for an empty array, and the loop simply doesn't run. Check that's the behaviour you want.
- **Greedy move direction.** In Container With Most Water, moving the *taller* wall can never help. Be able to explain why.
- **Off-by-one when returning a length** from reader/writer: `slow` is the *count* of kept items, not the last index.
- **Modifying the input.** Many interview problems expect in-place changes, but in production code, mutating the caller's list can surprise them.

## 9. Quick revision (cheat sheet)

- Two indices moving in a coordinated way → usually **O(n) time, O(1) space**.
- **Opposite ends** (sorted): sum too big → `r -= 1`, too small → `l += 1`.
- **Reader/writer:** `fast` scans, `slow` writes what you keep. The answer is `a[:slow]`.
- **Dutch flag:** `low/mid/high` for three-way partitioning. Don't advance `mid` after swapping with `high`.
- **One pointer per sequence:** merge, intersect, subsequence.
- **Fast & slow:** cycles and middles (Floyd).
- **k-Sum:** sort, fix k − 2 elements, then two pointers → O(n^(k−1)).
- **Container / rain water:** move the **shorter** side.
- Need original indices with unsorted data? Use a **hash map**. Contiguous subarray? Use a **sliding window**.
