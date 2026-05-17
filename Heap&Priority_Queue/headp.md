# Heap / Priority Queue

**One-liner.** Always-fast access to the min (or max) of a changing multiset — `O(log n)` push/pop.

## Visual
```
Min-heap (array  [1, 3, 2, 7, 8, 5, 4]):

             1                   parent(i) = (i-1)//2
           /   \                 left(i)   = 2i+1
          3     2                right(i)  = 2i+2
         / \   / \
        7   8 5   4

push(x):  put at end → bubble UP   while < parent
pop():    swap root with last → bubble DOWN while > child
```
Heapify a whole array: O(n). Sorted scan: O(n log n) (= heap-sort).

## Mental model
A heap is a **partial order** — only the min/max is fully known; the rest is "good enough." That's the right tool when you only need *the next thing*: OS schedulers, Dijkstra frontier, event loops, task queues with priorities. If you ever need *all* sorted, a heap and a full sort are O(n log n) — but the heap wins when items arrive over time.

## Recognize it
- "k-th largest / smallest"
- "top K" / "most frequent"
- "merge K sorted lists / streams"
- "schedule with priorities" / "task cooldown"
- "median from data stream" (two heaps)
- "min cost to ..." with greedy + ordering (Dijkstra, Prim)
- "next event in time" simulation

## Pick this over...
| Instead of | Use a heap when |
|---|---|
| `sort + slice` | data **streams** — you can't sort upfront |
| `nlargest`/`nsmallest` once | repeated push/pop interleaved |
| BST (`SortedList`) | you only need the min/max, not arbitrary access |
| array + scan for max | you push/pop many times — heap is O(log n) vs O(n) |
| brute scan | k ≪ n — keep a heap of size k, total O(n log k) |

## Skeleton (Python `heapq` — min-heap)
```python
import heapq
h = []                                  # min-heap
heapq.heappush(h, x)
mn = heapq.heappop(h)                   # smallest
heapq.heapify(arr)                      # in-place, O(n)

# max-heap → push negatives, or wrap in (-priority, item)
heapq.heappush(h, -x); -heapq.heappop(h)

# k largest / smallest (when k is fixed and small)
top_k = heapq.nlargest(k, nums)         # O(n log k)
```

## Top-K skeleton (size-K min-heap to track largest)
```python
h = []
for x in stream:
    if len(h) < k:    heapq.heappush(h, x)
    elif x > h[0]:    heapq.heapreplace(h, x)   # one op, no extra alloc
# h now holds the k largest; h[0] is the k-th largest
```

## Two-heap skeleton (running median)
```python
lo, hi = [], []                         # lo = max-heap (negated), hi = min-heap
def add(x):
    heapq.heappush(lo, -heapq.heappushpop(hi, x))   # push to hi, smallest goes to lo
    if len(lo) > len(hi):
        heapq.heappush(hi, -heapq.heappop(lo))      # rebalance
def median():
    return hi[0] if len(hi) > len(lo) else (hi[0] - lo[0]) / 2
```

## Variants (one line each)
- **K-th largest** — size-k min-heap; answer is `h[0]`.
- **K closest points to origin** — heap of `(-dist, point)` size k (so root is the *worst* kept).
- **Merge K sorted lists** — push `(value, list_idx, node)`; on pop, push next from same list.
- **Reorganize string / task scheduler** — max-heap of counts; pop two, decrement, push back; or cycle through cooldown queue.
- **Last stone weight** — max-heap, pop two, push `|diff|`.
- **IPO / max profit with capital** — min-heap on capital to unlock, max-heap on profit to pick.
- **Dijkstra / Prim** — heap of `(dist, node)`; lazy deletion (skip stale entries on pop).
- **Find median in stream** — two heaps (above).

## Edge cases
- empty heap pop → `IndexError`
- duplicates with **non-comparable** secondary fields → tuple `(priority, counter, item)` to break ties (otherwise heapq tries to compare items)
- max-heap via negation: be careful with floats (`-0.0`) and `inf` semantics
- stale entries in lazy-deletion Dijkstra → check `if dist > dist_so_far[node]: continue` on pop
- ties in "top K frequent" — secondary key on the item itself (string lex, etc.)
- `heappushpop` vs `heapreplace`: `pushpop` returns the smaller of new and current min; `replace` pops first then pushes (errors on empty heap).

## Complexity
push/pop: O(log n). heapify: O(n). top-k from stream: O(n log k).
Two-heap median: O(log n) per insert, O(1) query.

## Gotchas
- Python only has min-heap. Max-heap = negate values **or** push `(-priority, item)`.
- Tuples compare lexicographically — if your "item" isn't comparable, add a monotonic tiebreaker: `(priority, next(counter), item)`.
- `heapq.merge(*iterables)` is a generator that merges sorted iterables — handy for "merge K".
- Don't mutate items already in the heap and expect order to update — remove + reinsert (or use lazy deletion).
- For Dijkstra: don't decrease-key; push duplicates and skip stale ones — O(E log E).
