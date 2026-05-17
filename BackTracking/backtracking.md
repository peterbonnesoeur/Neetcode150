# Backtracking

**One-liner.** DFS over choices with **undo** — try, recurse, untry.

## Visual
```
Subsets of [1,2,3] (each element: in / out):

                       []
                  /          \
                [1]            []
              /    \         /    \
           [1,2]   [1]     [2]     []
           / \     / \     / \     / \
        [1,2,3] [1,2] [1,3] [1] [2,3] [2] [3] []

Each leaf = one subset; the recursion tree has 2³ = 8 leaves.

Pruning  (N-queens):
   col=0  col=1  col=2  col=3
     Q                              place
     ✗     ✗     Q                  next valid col
     ✗     Q     ✗                  diagonal check
   ...
   if no valid col → BACKTRACK (pop, try next at previous level)
```

## Mental model
Backtracking is **DFS with state mutation that you religiously undo**. In production, it's how SAT/SMT solvers, regex engines, and game-tree AIs explore configuration space. The art is in **pruning**: every constraint you check *before* recursing collapses a whole subtree. Without pruning, you're just brute-forcing slowly.

## Recognize it
- "**all** subsets / permutations / combinations"
- "find **all** paths / ways"
- "N-queens" / "Sudoku" / constraint puzzle
- "word search" on grid
- "partition into ..."
- "expression to reach target"

If the problem asks "**how many**" or "**is there one**", consider DP first — backtracking gives you everything, which is overkill.

## Pick this over...
| Instead of | Use backtracking when |
|---|---|
| DP | you need to **enumerate** solutions, not just count/check |
| BFS | search tree is deep & narrow, not wide |
| greedy | order of decisions matters AND must be revisited |
| brute force | pruning is possible (most cases) |

## Universal skeleton
```python
def backtrack(path, choices, state):
    if is_solution(path):
        out.append(path[:])         # COPY — path is mutated
        return                      # or continue, depending on problem
    for c in candidates(state):
        if not feasible(c, state): continue   # pruning
        path.append(c); apply(c, state)
        backtrack(path, choices, state)
        path.pop();    undo(c, state)         # the "back" in backtracking
```

## Subset / permutation / combination — the three patterns

**Subsets (each element: in or out)**:
```python
def dfs(i, path):
    if i == len(nums):
        out.append(path[:]); return
    path.append(nums[i]); dfs(i+1, path); path.pop()   # take
    dfs(i+1, path)                                      # skip
```

**Combinations (choose k, no order, no repeat)**:
```python
def dfs(start, path):
    if len(path) == k:
        out.append(path[:]); return
    for i in range(start, n):
        path.append(nums[i]); dfs(i+1, path); path.pop()
```

**Permutations (order matters)**:
```python
def dfs(path, used):
    if len(path) == n:
        out.append(path[:]); return
    for i in range(n):
        if used[i]: continue
        used[i] = True; path.append(nums[i])
        dfs(path, used)
        path.pop(); used[i] = False
```

## Skip-duplicates pattern (when input has duplicates)
```python
nums.sort()
# inside the for loop:
if i > start and nums[i] == nums[i-1]: continue
```
This keeps the **first** occurrence as the "representative" of a duplicate group at each depth.

## Variants (one line each)
- **Subsets II (with dups)** — sort + skip-duplicates pattern.
- **Permutations II (with dups)** — sort; `if used[i] or (i>0 and nums[i]==nums[i-1] and not used[i-1]): continue`.
- **Combination sum** — same `start` index allows reuse; advance `i` does not.
- **Combination sum II** — sort, skip-dup pattern, advance index.
- **Word search (grid)** — DFS with `visited` set or temporarily replace `g[r][c]` with `#`; restore on return.
- **N-Queens** — track `cols`, `diag1` (r-c), `diag2` (r+c) as sets for O(1) feasibility.
- **Sudoku** — pick the cell with fewest candidates (MRV); try each digit.
- **Palindrome partitioning** — at each index, try every prefix that's a palindrome.
- **Restore IP addresses** — depth = 4 parts, each ≤ 255, no leading zeros (except `0`).
- **Generate parentheses** — track open/close counts; constraint `open < n` and `close < open`.
- **Letter combinations of phone number** — straightforward DFS with mapping.

## Edge cases
- empty input — output `[[]]` (the empty subset) or `[]` depending on problem
- duplicates → sort + skip-dup pattern (above)
- "subset" vs "subsequence" vs "substring" — different problems!
- output collected as list of lists: **must copy `path[:]`** before appending
- grid backtracking: forgetting to restore the cell mark → wrong answers
- N-Queens: a queen can attack along **both** diagonals → two sets
- pruning bound is **mandatory** for N-Queens / Sudoku to be fast enough

## Complexity
Generally exponential — that's the cost of enumerating all solutions:
- Subsets: O(2ⁿ · n)
- Permutations: O(n! · n)
- Combinations C(n,k): O(C(n,k) · k)
- N-Queens: O(n!) worst case, much faster with pruning
- Word search: O(m·n·4^L) worst case

Memory: O(depth) on recursion stack plus output size.

## Gotchas
- **Copy the path** when appending to results — otherwise all entries point to the same mutating list.
- **Restore state** after every choice (`path.pop()`, `used[i] = False`, unmark grid cell). The "back" is the whole point.
- Subset duplicates need the **sorted + skip-dup** pattern; permutation duplicates need a slightly different skip rule (`not used[i-1]`).
- Increasing the recursion limit may be needed for deep search: `sys.setrecursionlimit(10**6)`.
- If you find yourself memoizing → it's DP, not backtracking. Don't fight the conversion.
