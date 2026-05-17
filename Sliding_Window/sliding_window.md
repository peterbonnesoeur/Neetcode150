# Sliding Window

**One-liner.** Maintain `[left, right]` over contiguous elements; expand right, shrink left while invalid.

## Visual
```
expand →                           shrink ←
[ a  b  c  a  b  c  b  b ]
  L─────────────R                  add s[R] each step
        L───────R                  while invalid, L++ removing s[L]
```
Each index enters and leaves at most once → O(n) amortized.

## Mental model
Two synchronized scans that *together* visit each element O(1) times. Think of it as a **streaming filter**: as data flows in, you maintain a "currently valid prefix" by evicting the oldest item until the invariant holds again — same idea as TCP windowing or rate-limit buckets.

## Recognize it
- "contiguous subarray/substring" + "longest/shortest/sum/count"
- "at most K distinct" / "exactly K distinct"
- fixed window of size K

## Pick this over...
| Instead of | Use sliding window when |
|---|---|
| brute O(n²)      | the validity check is monotone in window size |
| prefix sum      | condition isn't simple additive (e.g. distinct-count) |
| two pointers    | both pointers advance only forward, same direction |
| monotonic stack | you don't need "next greater", just a contiguous range |

## Variable-size skeleton
```python
left, best = 0, 0
for right in range(n):
    add(arr[right])
    while invalid():
        remove(arr[left]); left += 1
    best = max(best, right - left + 1)
```

## Fixed-size skeleton (size k)
```python
win = sum(arr[:k]); best = win
for r in range(k, n):
    win += arr[r] - arr[r-k]
    best = max(best, win)
```

## Variants (one line each)
- **Longest valid**        — update answer *after* shrink.
- **Shortest valid**       — update answer *inside* the while-shrink loop.
- **At-most-K distinct**   — shrink while `len(freq) > K`.
- **Exactly-K distinct**   — `atMost(K) - atMost(K-1)`.
- **Window max/min**       — monotonic `deque` of indices (front = answer).
- **String anagram match** — fixed window + `Counter` equality, or "matched chars" counter.
- **Min window substring** — variable + need-counter + matched-count.

## Edge cases
- `n < k` for fixed window           → return None / 0 / skip
- empty array / empty string
- **negative numbers** break "shrink while sum ≥ S" — monotonicity gone, use prefix-sum + deque instead
- duplicates: `freq[c] -= 1; if freq[c]==0: del freq[c]` to keep `len(freq)` honest
- window of size 1: usually trivially valid — don't forget to count it
- "exactly K" must subtract `atMost(K-1)`, not `atMost(K)-atMost(K)`

## Complexity
O(n) amortized (each index enters & leaves once), O(Σ) space for freq map.

## Gotchas
- Non-monotone validity → sliding window is wrong; fall back to prefix-sum, DP, or segment tree.
- `Counter` vs `dict`: `Counter()[k]` returns 0 (no KeyError), but `len(Counter)` counts zeros — delete on hit zero.
- Deque max: pop from back while `arr[back] <= arr[r]`; popleft when `dq[0] <= r - k`.
