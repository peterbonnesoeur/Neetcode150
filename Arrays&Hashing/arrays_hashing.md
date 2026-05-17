# Arrays & Hashing

**One-liner.** Trade O(n) extra space for O(1) lookup; counting & grouping live here.

## Visual
```
Two Sum complement walk:
  nums:    [ 2,  7,  11,  15 ]      target = 9
  i=0:  seen = {2:0}                 need 7
  i=1:  7 in seen? → hit (0, 1) ✔   answer

Group anagrams by sorted-key:
  "eat" "tea" "ate"  → key="aet" → bucket A
  "tan" "nat"        → key="ant" → bucket B
```

## Mental model
A hash map is an in-memory **index**, the same idea as a DB hash index or a Bloom filter (without the false positives). Whenever the interviewer says "we have a bunch of X and need to answer questions about them fast" — your first thought is a hash map keyed by the right invariant.

## Recognize it
- "duplicate / unique / first non-repeating"
- "two sum" / "pair with sum / diff"
- "group anagrams" / "isomorphic" / "frequency"
- "top K frequent"
- "longest consecutive sequence" (without sorting)
- need to undo a sort to recover original positions

## Pick this over...
| Instead of | Use a hash map/set when |
|---|---|
| sort + scan | original indices matter, OR O(n) is required |
| two pointers | array is unsorted and you can't sort (indices needed) |
| trie | keys are full strings/ints, not sharing prefixes |
| array of counts | key space is sparse / non-integer / unbounded |

## Core skeletons
**Frequency map**:
```python
from collections import Counter
freq = Counter(nums)             # O(n)
top = freq.most_common(k)        # O(n log k)
```

**Two sum (complement)**:
```python
seen = {}                        # value → index
for i, x in enumerate(nums):
    if target - x in seen:
        return [seen[target - x], i]
    seen[x] = i
```

**Group anagrams**:
```python
groups = defaultdict(list)
for s in strs:
    key = tuple(sorted(s))       # or 26-tuple of counts (O(n) per word)
    groups[key].append(s)
```

**Longest consecutive sequence**:
```python
s = set(nums)
best = 0
for x in s:
    if x - 1 not in s:           # only start at sequence heads
        y = x
        while y + 1 in s: y += 1
        best = max(best, y - x + 1)
```

## Variants (one line each)
- **Contains duplicate** — `len(set(nums)) != len(nums)`.
- **Valid anagram** — `Counter(a) == Counter(b)`, or sort both.
- **Product of array except self** — prefix × suffix in two passes, O(1) extra.
- **Valid Sudoku** — 27 sets (9 rows, 9 cols, 9 boxes); key boxes by `(r//3, c//3)`.
- **Encode/decode strings** — length-prefix `f"{len(s)}#{s}"` to disambiguate delimiters.
- **Top K frequent** — bucket sort by count (O(n)) beats heap (O(n log k)) when counts are bounded.

## Edge cases
- empty array — return identity (0 / [] / True)
- single-element array — Two Sum: no pair possible; LCS: length 1
- duplicates in input that shouldn't pair with themselves (Two Sum with same value twice)
- negative numbers (rules out counting arrays indexed by value)
- huge value range with small n → hash; small value range → counting array
- **mutating dict while iterating** — iterate over `list(d.items())`
- string keys with unicode — `sorted(s)` works on codepoints, not graphemes

## Complexity
Lookups/insertions O(1) average, O(n) worst case (rare). Memory O(n).

## Gotchas
- `dict` ordered (insertion order) since Python 3.7 — useful, but don't rely on it for *sorted* order.
- `Counter` arithmetic: `c1 - c2` drops negatives (Counter subtraction is **clamped at zero**); use `c1 - c2` when intentional.
- Hashing a `list` fails (`TypeError`); use `tuple` for hashable keys.
- "Find original indices" forbids sorting — index map or hash.
- For sliding-window freq tracking: delete keys when count hits 0 if you use `len(freq)`.
