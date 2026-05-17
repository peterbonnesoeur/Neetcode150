# Binary Search

**One-liner.** Repeatedly halve a search space where a **monotone predicate** holds.

## Visual
```
predicate: [ F F F F F | T T T T T ]    ← lower-bound = first T
                       ^
                  the boundary you're hunting

each step:           lo─────────hi
                          mid
   if pred(mid): hi = mid       (boundary is ≤ mid)
   else:         lo = mid + 1   (boundary is > mid)
```

## Mental model
The trick isn't "sorted array" — it's **monotonicity**. Anywhere you can phrase "feasible(x) is monotone in x" (Koko speed, ship capacity, allocation size), you can binary search the *answer space*. In real systems this is how you binary-search a deployment rollout for the breakpoint, or scale a knob to find capacity limits.

## Recognize it
- sorted array + lookup / bound
- "minimum X such that feasible(X)" / "maximum X such that feasible(X)" (binary search **on the answer**)
- 2D matrix with sorted rows & cols
- rotated sorted array
- O(log n) demanded by constraints (n ≥ 10⁵, target O(log) hinted)

## Pick this over...
| Instead of | Use binary search when |
|---|---|
| linear scan | data is sorted **or** predicate is monotone |
| sort + scan | answer space is huge but predicate is cheap (e.g. Koko bananas) |
| two pointers | the move rule isn't monotone in a single direction |
| heap     | you want a single value, not k-smallest streaming |

## The one skeleton you should memorize (lower-bound)
```python
lo, hi = 0, len(a)              # half-open: hi = len(a), NOT len(a)-1
while lo < hi:
    mid = (lo + hi) // 2
    if pred(mid):   hi = mid    # pred true ⇒ answer is ≤ mid
    else:           lo = mid + 1
return lo                       # first index where pred is True (== len(a) if none)
```
Define `pred` so that the array (or value space) looks like `[F, F, F, T, T, T]`. The skeleton returns the **first T**. For "last F", return `lo - 1`.

## Binary search on the answer
```python
def feasible(x): ...            # monotone in x
lo, hi = lo_bound, hi_bound
while lo < hi:
    mid = (lo + hi) // 2
    if feasible(mid): hi = mid  # if you want the minimum feasible x
    else:             lo = mid + 1
return lo
```

## Variants (one line each)
- **`bisect_left` / `bisect_right`** — built-in; left = first `>= t`, right = first `> t`.
- **Search insert position** — `bisect_left(a, t)`.
- **First / last occurrence** — `bisect_left` / `bisect_right - 1`.
- **Rotated sorted** — at each step decide which half is sorted, then check if target lies in it.
- **2D matrix sorted both ways** — start top-right; go left if too big, down if too small (O(n+m)).
- **Find peak** — compare `a[mid]` with `a[mid+1]`; move toward larger side.
- **Median of two sorted arrays** — binary search the partition on the smaller array.
- **Koko bananas / ship within D days** — binary search on speed/capacity with feasibility check.

## Edge cases
- **off-by-one**: pick ONE template (half-open above) and never mix; mid overflow uses `lo + (hi-lo)//2` in C++/Java (Python is fine).
- empty array (`len == 0`) — skeleton returns 0 (treat as "insert at front").
- all equal / target less than min / greater than max
- duplicates: `bisect_left` vs `bisect_right` decides which boundary you get.
- **infinite loop**: forgetting `lo = mid + 1` when `lo == mid` (closed-interval bug).
- rotated array with duplicates → worst case O(n) (can't decide which half is sorted).
- "binary search on answer" requires **proving monotonicity** of `feasible` — write it down in the interview.

## Complexity
O(log n) per search; O(log A · cost(feasible)) for binary-on-answer where A = answer range.

## Gotchas
- The hardest part is **defining the predicate**, not the loop. Spend 80% of time on `feasible`.
- "Lower bound" returns `len(a)` when no element satisfies — don't index without a guard.
- Closed `[lo, hi]` vs half-open `[lo, hi)` — half-open is fewer bugs; stick with it.
