# Two Pointers

**One-liner.** Two indices walk a sequence; their movement rule encodes the invariant you care about.

## Visual
```
Opposite ends (sum/palindrome/container):
  [ 1  3  4  6  8  9 11 ]
    L→              ←R       move the side that's "wrong"

Same direction (slow/fast, dedupe):
  [ a  a  b  b  c  d  d ]
    s→f→                     write at s only on unique
```

## Mental model
Replace an O(n²) nested loop with a **single pass** by exploiting an invariant: each pointer move *strictly reduces the search space*. In interviews this is your go-to when "sorted" appears or O(n) is required.

## Recognize it
- "sorted array" + "pair / triplet / target sum"
- "palindrome" / "reverse in place"
- "partition" / "in-place dedupe" / "move zeros"
- "container / trapping water" — opposite ends
- "merge two sorted ..." — same-direction

## Pick this over...
| Instead of | Use two pointers when |
|---|---|
| hash map (O(n) space) | array is sorted **or** you can sort cheaply and don't need original indices |
| sliding window | both pointers don't move in same direction, OR window isn't contiguous |
| binary search | you need O(n) not O(n log n), AND a monotone pair-rule exists |
| nested loop O(n²) | the pair condition is monotone in pointer position |

## Three skeletons

**Opposite ends** (sorted, pair sum / palindrome / container):
```python
l, r = 0, len(a) - 1
while l < r:
    if cond(a[l], a[r]): ...
    elif move_left:  l += 1
    else:            r -= 1
```

**Same direction / fast-slow** (cycle, kth-from-end, dedupe):
```python
slow = 0
for fast in range(len(a)):
    if keep(a[fast]):
        a[slow] = a[fast]; slow += 1
```

**Merge two sequences**:
```python
i = j = 0
while i < n and j < m:
    if a[i] <= b[j]: out.append(a[i]); i += 1
    else:            out.append(b[j]); j += 1
out += a[i:] + b[j:]
```

## Variants (one line each)
- **3Sum** — sort, fix `i`, two-pointer on `i+1..n-1`; skip dup `i` and dup `l`/`r` after a hit.
- **Trap rainwater** — track `lmax`, `rmax`; move the smaller side.
- **Remove duplicates in place** — slow/fast, write at `slow` only when new.
- **Linked list cycle (Floyd)** — `slow=slow.next; fast=fast.next.next`; meet ⇒ cycle.
- **Sort colors (Dutch flag)** — three pointers `lo, mid, hi`.

## Edge cases
- `n < 2` — return early
- **duplicates** in 3Sum/kSum: skip while `a[l]==a[l+1]` after recording a hit (both sides!)
- empty / single element / all equal
- integer overflow on sum (not an issue in Python, but mention in interview)
- unsorted input when the technique requires sorted — sort first (costs O(n log n))
- "return indices of *original* array" — sorting destroys indices; use hash map instead

## Complexity
O(n) after sort; O(n log n) total if you must sort. O(1) extra space (no aux structures).

## Gotchas
- Opposite-ends only works when moving the chosen pointer is **provably non-decreasing/non-increasing** in objective (proof by contradiction = the interview question).
- `while l < r` vs `l <= r` — pair problems want strict `<` (no self-pair).
- For floyd's cycle: to find cycle *start*, reset one pointer to head, advance both by 1; meet = start.
