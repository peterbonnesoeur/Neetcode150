# Greedy

**One-liner.** At each step, take the **locally best** choice — and *prove* it stays globally optimal.

## Visual
```
Interval scheduling (sort by END):
  ━━━━━                            ●  pick — earliest end
       ──────                       ●  skip — overlaps the chosen
            ━━━━━━                  ●  pick
                  ━━━              ●  pick
  → max non-overlapping = 3

Exchange argument (proof sketch):
  Suppose OPT picks X instead of greedy's Y where end(Y) ≤ end(X).
  Swap Y in for X — still valid, same count. ⇒ greedy is ≥ OPT.
```

## Mental model
Greedy is **myopia that happens to work** — it works *only* when local choices can't paint you into a corner. Real systems use greedy where re-planning is expensive: page-replacement (LRU), TCP congestion control, autoscaler decisions. The interviewer trap is offering a problem that *looks* greedy but isn't (coin change with weird denominations, 0/1 knapsack) — always sanity-check with a counter-example before committing.

## Recognize it
- "maximum / minimum number of X without violating Y"
- "earliest / latest" something
- "can you reach the end" / "minimum jumps"
- "schedule / select non-conflicting"
- "buy/sell stock" (basic, unlimited tx)
- "gas station / circular tour"
- "partition into smallest number of pieces"

## Pick this over DP / brute force when...
| Greedy works if... |
|---|
| **exchange argument**: swapping any non-greedy pair into a greedy pick doesn't make solution worse |
| **matroid structure** (rare, formal): MST, scheduling-with-deadlines |
| problem has **optimal substructure** AND the greedy choice property |
| sorting reveals a clear "always pick X first" rule |

If you can't articulate *why* greedy is optimal, it probably isn't — fall back to DP.

## Common greedy templates

**Sort + scan (most common)**:
```python
items.sort(key=lambda x: ...)        # the magic is the key
ans = 0
for x in items:
    if compatible(x, state):
        ans += 1; state = update(state, x)
```

**Priority queue (regret / re-pick)**:
```python
h = []
for item in stream:
    do_something(item); heapq.heappush(h, item)
    while infeasible():
        worst = heapq.heappop(h)     # "regret" the worst pick
        undo(worst)
```

**Single-pass running optimum**:
```python
best, running = 0, 0
for x in arr:
    running = max(0, running + x)    # or some recurrence
    best = max(best, running)
```

## Classic problems (one line each)
- **Interval scheduling (max non-overlap)** — sort by **end**, pick if `start ≥ last_end`.
- **Min arrows to burst balloons** — sort by end; shoot at end of first uncovered.
- **Non-overlapping intervals (min removals)** — same as above; removals = n − kept.
- **Jump game I** — track `max_reach`; fail if `i > max_reach`.
- **Jump game II (min jumps)** — BFS-like: extend `current_end` greedily.
- **Gas station** — if total gas ≥ total cost, answer exists; reset start when tank < 0.
- **Best time to buy/sell stock II** — sum of every positive `prices[i+1] - prices[i]`.
- **Hand of straights / divide into k consecutive** — `Counter` + pop smallest, decrement run of k.
- **Task scheduler (cooldown)** — `(max_freq - 1) * (n+1) + count_of_max` (formula), or heap simulation.
- **Reorganize string** — heap; pop top two; hold most-frequent until cooldown.
- **Partition labels** — last-occurrence map; extend current partition until `i == end`.
- **Two city scheduling** — sort by `cost_A - cost_B`; first half to A.
- **Boats to save people** — sort, two pointers from ends.
- **Merge triplets** — only keep triplets with no coordinate > target; OR-merge.
- **Valid parenthesis string** — track `low` and `high` open-counts.

## Edge cases
- empty input — usually 0 or trivially satisfied
- single element — does it "schedule itself"? clarify
- all elements equal — does sorting tie-break matter?
- **counter-examples**: try "what if greedy picks A, but B+C is better?" — if you find one, greedy is wrong
- floating-point keys — use a tiebreaker to avoid unstable sort behavior
- negative numbers in jump / gas — can break the assumption
- "stock with cooldown / fee" — DP, NOT greedy

## Complexity
Usually O(n log n) (the sort) + O(n) scan. Heap-based: O(n log n).

## Gotchas
- **Always justify greedy** — in interviews, state the exchange argument out loud.
- Sort key matters enormously: by **start**? **end**? **end − start**? Try multiple if not obvious.
- "Greedy + DP hybrid": some problems greedy a slice, DP the rest (e.g. stock with K transactions is DP, not greedy).
- Confusing "interval scheduling" (max count) with "interval partitioning" (min rooms — that's heap, not pure greedy).
- "0/1 Knapsack" is **NOT** greedy (must use DP); only **fractional** knapsack is greedy.
