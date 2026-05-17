# Intervals

**One-liner.** Sort first; then sweep — most interval problems reduce to a one-pass scan after sorting.

## Visual
```
Merge overlapping (sort by start):
  input:   [1,3]  [2,6]    [8,10]  [9,12]
  sorted:  ━━━━
                ━━━━━━              ← overlaps [1,3] → merge
                                ━━━━
                                  ━━━━━━           ← overlaps [8,10] → merge
  output:  [1,6]            [8,12]

Min rooms = max concurrent:
  events:  + + - + - + -
  active:  1 2 1 2 1 2 1    ← peak = 2 rooms
```

## Mental model
"Interval sweep" is the same idea as a **calendar layout engine** or a **scheduler with non-preemptive jobs**: walk events in time order, maintain "what's open right now." If the problem is offline (you have all intervals upfront), sort wins; if it's online (intervals arrive over time), reach for a `SortedList` / balanced BST.

## Recognize it
- "merge / insert / remove overlapping intervals"
- "meeting rooms" (need to attend / minimum rooms)
- "non-overlapping intervals" (max keep / min remove)
- "free time" / "employee free time"
- "minimum number of arrows / platforms"
- "calendar booking" (single / double / triple)

## Pick this over...
| Instead of | Use the interval sweep when |
|---|---|
| segment tree | offline (you have all intervals upfront) |
| brute O(n²) overlap check | you can sort once and scan |
| heap alone | a sort + linear scan suffices |
| BST of intervals | no online inserts needed |

## Overlap test
Two intervals `[a, b]` and `[c, d]` overlap iff `a <= d and c <= b`.
For **closed-touching** (e.g. `[1,2]` and `[2,3]` count as overlap): use `<=`.
For **half-open** (e.g. meeting rooms where ending == starting is OK): use `<`.

## Skeletons

**Merge overlapping**:
```python
intervals.sort(key=lambda x: x[0])
out = [intervals[0]]
for s, e in intervals[1:]:
    if s <= out[-1][1]:                  # overlaps last merged
        out[-1][1] = max(out[-1][1], e)
    else:
        out.append([s, e])
```

**Insert into sorted non-overlapping**:
```python
out, i, n = [], 0, len(intervals)
while i < n and intervals[i][1] < new[0]: out.append(intervals[i]); i += 1
while i < n and intervals[i][0] <= new[1]:
    new = [min(new[0], intervals[i][0]), max(new[1], intervals[i][1])]
    i += 1
out.append(new)
out.extend(intervals[i:])
```

**Minimum rooms / max concurrent — heap of end-times**:
```python
intervals.sort(key=lambda x: x[0])
heap = []                                # min-heap of end times
for s, e in intervals:
    if heap and heap[0] <= s:
        heapq.heappop(heap)              # reuse the room that ended
    heapq.heappush(heap, e)
rooms = len(heap)
```

**Minimum rooms — event sweep (often simpler)**:
```python
starts = sorted(s for s, _ in intervals)
ends   = sorted(e for _, e in intervals)
i = j = active = best = 0
while i < len(starts):
    if starts[i] < ends[j]: active += 1; best = max(best, active); i += 1
    else:                    active -= 1; j += 1
```

## Variants (one line each)
- **Merge** — sort by start; merge consecutive overlapping.
- **Insert** — three-phase scan (before, overlapping, after).
- **Non-overlapping (min removals)** — sort by **end**; greedy keep earliest end; count conflicts.
- **Meeting rooms I (can attend all?)** — sort by start; if any `next.start < prev.end` → False.
- **Meeting rooms II (min rooms)** — heap of ends, or event sweep.
- **Minimum arrows to burst balloons** — sort by end; shoot at end of first, skip all that start ≤ shot.
- **Employee free time** — merge all schedules, output gaps.
- **My calendar I/II/III** — `SortedList` of intervals (Python `sortedcontainers`), or boundary sweep with `defaultdict(int)` increments.
- **Skyline** — events `(x, -h, end)` for start, `(x, 0, 0)` for end; max-heap with lazy deletion.

## Edge cases
- empty list — return `[]` / 0
- single interval — trivially non-overlapping
- intervals with `start == end` (zero length) — does "touching" count as overlap? clarify
- duplicate intervals
- already sorted vs not — don't assume; sort defensively (cheap)
- closed `[a,b]` vs half-open `[a,b)` — every test changes by one `=`
- huge coordinate range with few intervals → coordinate compression for sweep arrays

## Complexity
Sort + scan: O(n log n) time, O(n) space (or O(1) if in-place).
Heap of ends: O(n log n). Event sweep: O(n log n) for sort, O(n) for scan.

## Gotchas
- Sort key matters: by **start** for merging, by **end** for greedy "non-overlap" / arrows.
- Tuple comparison `(start, end)` breaks ties by end — sometimes you want `(end, start)` instead.
- When merging, mutate the **last** element of `out`, not the input.
- "Can attend all meetings" is `O(n log n)` (sort); "how many rooms" is the harder problem.
