# 1-D Dynamic Programming

**One-liner.** State indexed by **one** parameter (position / value / count); transition reuses smaller subproblems.

## Visual
```
House Robber  nums = [2, 7, 9, 3, 1]

  i:     0   1   2   3   4
  nums:  2   7   9   3   1
  dp:    2   7  11  11  12       dp[i] = max(dp[i-1], dp[i-2]+nums[i])
              ↑↑↑              "skip i" vs "rob i + best up to i-2"

  Space-optimized: only prev2, prev1 kept → O(1) memory.

Recursion tree without memo (Fibonacci-style):
   f(5) ──┬── f(4) ──┬── f(3) ─── f(2) ─── f(1)
          │          └── f(2) ──┘  ← recomputed
          └── f(3) ─── f(2)        ← recomputed again
   ⇒ memoize and the tree becomes a chain (O(n))
```

## Mental model
DP is **brute force with a notebook**: write down each subproblem the first time you solve it, never compute it twice. The mental jump from recursion to DP is realizing the recursion tree has *overlap*. In real systems this is exactly what memoization, build caches, incremental computation, and query plan caches do — same shape, different vocabulary.

## Recognize it
- "min / max / count of ways" over a sequence
- "decisions per index", optimal substructure
- problem feels like backtracking but you only need **a number**, not the solutions
- overlapping subproblems (you'd recompute the same state in naive recursion)

## Pick DP over...
| Instead of | Use DP when |
|---|---|
| backtracking | you only need a count / min / max, not the solutions themselves |
| greedy | a local choice can hurt later (e.g. coin change with weird denominations) |
| math closed-form | recurrence doesn't simplify |
| BFS | states have weights, not unit cost |

## The 5-step recipe (do this on EVERY DP problem)
1. **State** — what does `dp[i]` mean in one sentence? (write it down)
2. **Transition** — how do `dp[i]` and smaller states relate? (the recurrence)
3. **Base case** — what's `dp[0]` (and maybe `dp[1]`)?
4. **Order** — bottom-up (tabulation) or top-down (memo)?
5. **Answer** — is it `dp[n]`, `dp[n-1]`, `max(dp)`, …?

## Top-down (memoization)
```python
from functools import cache

@cache
def f(i):
    if i <= 0: return base(i)
    return combine(f(i-1), f(i-2), ...)
```

## Bottom-up (tabulation)
```python
dp = [0] * (n + 1)
dp[0] = base
for i in range(1, n + 1):
    dp[i] = recurrence(dp[i-1], dp[i-2], ...)
return dp[n]
```

## Space-optimized (keep last-k window)
```python
prev2, prev1 = base0, base1
for i in range(2, n + 1):
    cur = recurrence(prev1, prev2)
    prev2, prev1 = prev1, cur
return prev1
```

## The 1-D pattern zoo

**Fibonacci / Climbing stairs** — `dp[i] = dp[i-1] + dp[i-2]`.

**House Robber** — `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`.

**House Robber II (circular)** — run rob on `nums[:-1]` and `nums[1:]`, take max.

**Min cost climbing stairs** — `dp[i] = min(dp[i-1], dp[i-2]) + cost[i]`.

**Decode ways** — `dp[i] = (dp[i-1] if s[i] != '0') + (dp[i-2] if 10 ≤ int(s[i-1:i+1]) ≤ 26)`.

**Word break** — `dp[i] = any(dp[j] and s[j:i] in dict for j < i)`.

**Coin change (min coins, unlimited)** — `dp[a] = min(dp[a - c] + 1 for c in coins)`; init `dp[0]=0`, others `inf`.

**Coin change 2 (count combinations)** — outer loop **coin**, inner loop **amount** (order matters for combinations not permutations!).

**Longest Increasing Subsequence (LIS)**:
- O(n²): `dp[i] = 1 + max(dp[j] for j<i if nums[j] < nums[i], default=0)`.
- O(n log n): `bisect_left` into a "tails" array — the array's **length** is the answer (its contents are not the actual LIS).

**Partition equal subset sum** — subset-sum DP: `dp[s] = True if dp[s - num] OR dp[s]`. Iterate amounts **backward** to avoid reuse.

**Maximum subarray (Kadane)** — `cur = max(x, cur + x)`; `best = max(best, cur)`.

**Maximum product subarray** — track `(min, max)` because negatives flip.

## Edge cases
- empty input — base case `dp[0] = 0` / `1` / problem-defined
- single element — make sure transitions don't out-of-bounds index
- `inf` sentinel for "unreachable" in min-DP (`coin change`); guard the final answer
- coin change with no solution → return `-1` (check `dp[amount] == inf`)
- LIS with duplicates: strict (`<`) vs non-strict (`≤`) → `bisect_left` vs `bisect_right`
- maximum product with all negatives / containing zeros — Kadane's track-both fixes this
- 0/1 vs unbounded knapsack — iterate amount **backward** for 0/1, **forward** for unbounded

## Complexity
- Linear transitions: O(n) time, O(n) or O(1) space.
- Knapsack-style: O(n · W).
- LIS O(n log n) via patience sorting.
- Coin change: O(amount · |coins|).

## Gotchas
- **State definition vague** → recurrence will be wrong. Pin down what `dp[i]` means *exactly* (inclusive? ending here? up to here?).
- For "ending at i" vs "up to i" — completely different recurrences for problems like max subarray.
- Iteration order matters for 0/1 vs unbounded — flip it and you've changed the problem.
- Use `@cache` (Python 3.9+) for trivial top-down, but watch out for unhashable args.
- Initialize `inf` only for **min** problems; `-inf` or `0` for max/count. Wrong sentinel breaks everything.
- LIS O(n log n) gives you the **length**, not the subsequence — reconstructing needs back-pointers.
