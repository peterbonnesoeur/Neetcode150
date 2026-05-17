# 2-D Dynamic Programming

**One-liner.** State indexed by **two** parameters — grid cells, two-sequence positions, or `(index, capacity)`.

## Visual
```
LCS table for "abcde" vs "ace":

           ""  a  c  e
       ""   0  0  0  0
       a    0  1  1  1            on match (s1[i]==s2[j]): take diag + 1
       b    0  1  1  1            else:                      max(up, left)
       c    0  1  2  2
       d    0  1  2  2            answer = bottom-right = 3
       e    0  1  2  3

Grid min-path (top-left → bottom-right):
        3 → 4 → 5         dp[i][j] = grid[i][j] + min(up, left)
        ↓   ↓   ↓
        7 → 6 → 8         only DOWN or RIGHT moves
        ↓   ↓   ↓
       12 → 9 →12         ← answer

Interval DP fill order (length-major):
   len=1  diag
   len=2  next-to-diag
   len=3  next-next-to-diag    ← each cell needs shorter intervals first
```

## Mental model
2-D DP is the workhorse of **sequence alignment** (bioinformatics, diff tools), **edit-distance scoring** (search autocorrect), and **resource-constrained planning** (knapsack = budget vs. picks). When you can name two "axes of progress," there's a `dp[i][j]` waiting. The clue is "what changes between subproblems?" — two things changing means 2-D.

## Recognize it
- two sequences / strings ("LCS", "edit distance", "interleave")
- grid path / matrix region
- knapsack family (`(item_index, remaining_capacity)`)
- interval DP (`dp[l][r]` = answer on substring `[l..r]`)
- game theory (`dp[i][j]` for two-player optimal)
- "longest palindrome" (interval) / "burst balloons"

## Pick 2-D DP over 1-D when...
| Need | Reason |
|---|---|
| two pointers' worth of state | one parameter is insufficient |
| pairing two sequences | both indices vary independently |
| capacity + index | knapsack (can't compress to 1-D without losing correctness on 0/1) |
| range `[l..r]` problems | left and right endpoints both matter |

## Family templates

### Two-sequence DP (LCS / Edit Distance / Distinct Subsequences)
```python
dp = [[0] * (m + 1) for _ in range(n + 1)]
for i in range(1, n + 1):
    for j in range(1, m + 1):
        if a[i-1] == b[j-1]:
            dp[i][j] = dp[i-1][j-1] + 1                  # LCS
        else:
            dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```
Space optimization: only `dp[i-1]` and `dp[i]` matter → rolling 1-D array (or two arrays).

### Grid path DP
```python
dp = [[0]*n for _ in range(m)]
dp[0][0] = grid[0][0]
for i in range(m):
    for j in range(n):
        if i == 0 and j == 0: continue
        up = dp[i-1][j] if i else inf
        left = dp[i][j-1] if j else inf
        dp[i][j] = grid[i][j] + min(up, left)            # min path sum
```
Optimization: a single row, updated in place.

### 0/1 Knapsack (item-by-item)
```python
dp = [0] * (W + 1)
for w, v in items:
    for cap in range(W, w - 1, -1):                      # BACKWARDS
        dp[cap] = max(dp[cap], dp[cap - w] + v)
```
**Backwards** loop because each item used at most once.
**Unbounded knapsack**: forward loop.

### Interval DP (palindrome / matrix chain / burst balloons)
```python
for length in range(2, n + 1):
    for l in range(n - length + 1):
        r = l + length - 1
        dp[l][r] = min(                                  # or max, depending on problem
            dp[l][k] + dp[k+1][r] + cost(l, k, r)
            for k in range(l, r)
        )
```
Fill by **increasing interval length** so subintervals are ready.

## Variants (one line each)
- **Longest Common Subsequence (LCS)** — equal → diag+1, else max(up, left).
- **Edit distance** — equal → diag, else `1 + min(insert, delete, replace)`.
- **Distinct subsequences** — equal → `dp[i-1][j-1] + dp[i-1][j]`, else `dp[i-1][j]`.
- **Interleaving string** — `dp[i][j]` = can `s1[:i] + s2[:j]` form `s3[:i+j]`.
- **Longest palindromic subsequence** — LCS of `s` and `s[::-1]`.
- **Longest palindromic substring** — interval DP `dp[i][j] = (s[i]==s[j]) and (j-i<2 or dp[i+1][j-1])`; or expand-around-center (O(n²) no extra space).
- **Unique paths** — `dp[i][j] = dp[i-1][j] + dp[i][j-1]`.
- **Unique paths II (obstacles)** — same but `0` on blocked cells.
- **Min path sum** — see grid template above.
- **Maximal square** — `dp[i][j] = min(up, left, diag) + 1` if cell is 1.
- **Maximal rectangle** — per row, build histogram heights; apply largest-rectangle stack solution.
- **Coin change 2 (count combos)** — outer coin loop, inner amount loop, `dp[a] += dp[a-c]`.
- **Target sum** — reduce to subset sum: `count subsets with sum (S + target) / 2`.
- **Burst balloons** — interval DP, `k` is the **last** balloon burst in `(l, r)`.
- **Longest increasing path in matrix** — DFS + memo per cell (DAG of monotone moves).
- **Regex matching `.` & `*`** — `dp[i][j]` on prefixes; `*` either drops the pair or repeats.
- **Wildcard matching `?` & `*`** — similar, `*` matches empty or one-more-char.
- **Best time to buy/sell stock with cooldown** — 3 states per day: hold / sold / rest.

## Edge cases
- empty string / empty grid — base row & column matter; off-by-ones live here
- 1-row or 1-col grid — make sure your `if i==0 / j==0` guards work
- knapsack with capacity 0 → answer 0; with item heavier than W → skip
- target sum: `S + target` must be **even and non-negative** else 0
- regex / wildcard: empty pattern matches empty string only; `*` at index 0 needs careful base
- interval DP must fill in **length order**, not row order
- coin change 2: swap loop order and you'll count permutations instead of combinations

## Complexity
- Two-sequence DP: O(n·m).
- Grid: O(m·n).
- 0/1 knapsack: O(n·W); space O(W) with 1-D trick.
- Interval DP: O(n³) typical (n² states × n split point).
- LIP in matrix: O(m·n) with memo.

## Gotchas
- "Subsequence" vs "substring" — different recurrences (substring requires contiguous match).
- Space optimization breaks if you need the **path**, not just the value — keep 2-D in that case.
- Interval DP's loop order is `length` outer, `left` inner — easy to write wrong row-major.
- Coin change 2's loop order: **coin outer, amount inner** for combinations.
- Stock-with-state problems are easier as `(day, state)` DP than as a single array.
- Regex DP with `*`: `dp[i][j] = dp[i][j-2] or (match(p[j-2], s[i-1]) and dp[i-1][j])` — read carefully.
