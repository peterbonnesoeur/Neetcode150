# Python Interview Idioms

Quick reference for the Python you actually need under interview pressure. Each section: idiom + the **edge case / gotcha** that bites.

---

## Comprehensions

```python
squares = [x*x for x in nums if x > 0]
freq    = {c: s.count(c) for c in set(s)}       # but O(n²)! see Counter
flat    = [x for row in matrix for x in row]    # flatten 2D
seen    = {x for x in nums}                     # set comprehension
```

**Gotchas**
- `{c: s.count(c) for c in set(s)}` is O(n²) — use `Counter(s)` for O(n).
- Comprehensions create a new scope; the loop var doesn't leak (unlike a `for` loop).
- Don't use comprehensions for side effects — use a plain loop.

---

## Counter / defaultdict / deque

```python
from collections import Counter, defaultdict, deque

c = Counter(nums)                     # {val: count}
c.most_common(3)                      # top 3 by count
c1 + c2                               # multiset union (keeps positives)
c1 - c2                               # CLAMPED at zero — surprising

adj = defaultdict(list)               # auto-init empty list
adj[u].append(v)                      # no KeyError
counts = defaultdict(int)             # auto-init 0

q = deque([1, 2, 3])
q.append(4); q.appendleft(0)          # O(1) both ends
q.pop();     q.popleft()              # O(1) both ends
q.rotate(1)                           # circular shift
```

**Gotchas**
- `Counter[x]` returns 0 for missing keys (no KeyError), but counts toward `len(c)` if you assign zero — delete zeros if `len(c)` matters.
- `defaultdict` factory must be a **callable**: `defaultdict(list)`, not `defaultdict([])`.
- Don't pickle `defaultdict` with a lambda factory.
- `deque` doesn't support slicing — convert to list if you need it.

---

## Sorting

```python
nums.sort()                                       # in place, returns None
sorted_nums = sorted(nums)                        # returns new list
nums.sort(key=lambda x: (x[1], -x[0]))            # by 2nd asc, 1st desc
sorted(items, key=lambda p: -p.score)             # numeric reverse via negation
sorted(words, key=lambda w: (len(w), w))          # length, then lex
sorted(strs, key=lambda s: ''.join(sorted(s)))    # group anagrams by sig

import functools
sorted(items, key=functools.cmp_to_key(custom_cmp))   # custom comparator
```

**Gotchas**
- `.sort()` returns `None`! `nums = nums.sort()` is a classic bug.
- Sort is **stable** — equal keys keep input order. Useful for multi-pass sorts.
- Negation for "reverse on one key" only works on numerics. For strings, use `reverse=True` only if *all* keys go reverse — else write a `cmp_to_key`.
- Python 3 has no `cmp=` parameter — use `cmp_to_key`.

---

## Enumerate / zip

```python
for i, x in enumerate(nums):           ...
for i, x in enumerate(nums, start=1):  ...        # 1-indexed
for a, b in zip(arrA, arrB):           ...        # stops at shortest
for a, b in zip(nums, nums[1:]):       ...        # adjacent pairs
for i, (a, b) in enumerate(zip(arrA, arrB)):  ...

from itertools import zip_longest
for a, b in zip_longest(A, B, fillvalue=0): ...   # pads to longest
```

**Gotchas**
- `zip` returns an **iterator** in Py3 — wrap in `list()` to materialize.
- `zip(*matrix)` transposes; but the result is tuples, not lists.
- Mismatched lengths silently truncate with `zip` — use `zip_longest` if that's wrong.

---

## Heap

```python
import heapq
h = []                                  # min-heap by default
heapq.heappush(h, (priority, item))     # tuple ordering
heapq.heappop(h)
heapq.heappushpop(h, x)                 # push then pop, faster than two ops
heapq.heapreplace(h, x)                 # pop then push (errors if empty)
heapq.heapify(arr)                      # O(n) in place
heapq.nsmallest(k, nums)                # O(n log k)
heapq.nlargest(k, nums)
heapq.merge(*iterables)                 # lazy merge of sorted inputs
```

**Gotchas**
- Only **min-heap**. For max, negate values or wrap `(-priority, item)`.
- Items must be comparable. If priorities tie and items aren't comparable, add a unique tiebreaker: `(priority, counter, item)` with `itertools.count()`.
- `h[0]` peeks at min in O(1).
- `nlargest/nsmallest` for **small k** beat `sorted(...)[:k]`; for **large k**, `sorted` is faster.

---

## Bisect (binary search on sorted)

```python
import bisect
i = bisect.bisect_left(a, t)     # first index where a[i] >= t (insertion point, left)
i = bisect.bisect_right(a, t)    # first index where a[i] > t
bisect.insort(a, t)              # O(log n) search + O(n) insert
```

**Gotchas**
- `bisect_left` returns `len(a)` when `t` exceeds all — don't index without bounds check.
- For LIS pattern: `bisect_left` (strict increasing) vs `bisect_right` (non-decreasing).
- `bisect` needs **sorted** list — no error if it's not, just wrong answers.

---

## Slicing tricks

```python
arr[::-1]               # reverse (NEW list — O(n) memory)
arr.reverse()           # in place
arr[::2]                # every other from index 0
arr[1::2]               # every other from index 1
arr[a:b]                # safe even if b > len(arr); just clamps
arr[:0] = [1,2]         # insert at front (yes, this works)
arr[len(arr):] = [1,2]  # equivalent to extend
"".join(chars)          # build string from iterable of chars
text.split()            # whitespace split, handles multiple/leading/trailing
text.split(',')         # explicit delimiter — no whitespace coalescing
text.rsplit(',', 1)     # split from the right, max 1 split
```

**Gotchas**
- `s[::-1]` builds a new string (Python strings are immutable). For lists, prefer `.reverse()` if you don't need a copy.
- `arr[a:b]` never raises IndexError; out-of-range just yields empty.
- `"a,b,,c".split(',')` = `['a','b','','c']` (keeps empties); `"a b  c".split()` = `['a','b','c']` (drops them).

---

## Sets

```python
common = set(a) & set(b)           # intersection
union  = set(a) | set(b)
diff   = set(a) - set(b)
sym    = set(a) ^ set(b)           # symmetric difference (XOR)
'x' in s                           # O(1) average
frozenset(...)                     # hashable set (use as dict key)
```

**Gotchas**
- Sets are unordered — don't rely on iteration order.
- Can't have unhashable elements (no lists; use tuples).
- `set.update(iter)` is the in-place version of `|=`.

---

## Unpacking

```python
a, b = b, a                       # swap, no temp
a, b, *rest = lst                 # rest is a list
first, *middle, last = lst        # middle is a list
*init, last = lst                 # split off last
x, y = point                      # tuple unpack
for i, (a, b) in enumerate(pairs): ...
```

**Gotchas**
- Only **one** starred target per unpack.
- Starred target collects into a `list`, not a tuple.
- `a, b = some_iterable` fails if length doesn't match — use `*rest` if size varies.

---

## Itertools

```python
from itertools import (
    accumulate, combinations, combinations_with_replacement,
    permutations, product, chain, groupby, count, cycle,
    repeat, islice, takewhile, dropwhile, starmap, tee
)

prefix = list(accumulate(nums))                    # prefix sums
running_max = list(accumulate(nums, max))          # running max
list(combinations([1,2,3], 2))                     # (1,2)(1,3)(2,3)
list(permutations([1,2,3]))                        # 6 perms
list(product(range(rows), range(cols)))            # cartesian product
list(chain([1,2], [3,4]))                          # flatten 2 iterables
list(islice(it, 5))                                # take first 5 from iter

# groupby: consecutive grouping — sort first if you want global grouping
for key, grp in groupby(sorted(items), key=keyfn):
    items_with_key = list(grp)
```

**Gotchas**
- `groupby` groups **consecutive** equal keys only. Sort first for global grouping.
- `chain`, `islice`, etc. return iterators — consume once, wrap in `list()` if you'll iterate twice.
- `product(range(r), range(c))` is concise for grid iteration.
- `accumulate(nums, max)` is a tidy running-max — also has `min`, `operator.mul`, etc.

---

## Walrus operator (3.8+)

```python
while (line := f.readline()):                      # assign + test
    process(line)

if (n := len(data)) > 10:                          # bind and compare
    use(n)

[y for x in data if (y := transform(x)) is not None]   # filter on transform
```

**Gotchas**
- Walrus has lower precedence than most operators; parenthesize liberally.
- Can't use at the **top level** of an expression statement (`x := 1` alone is a syntax error).

---

## String helpers

```python
s.lower()  s.upper()  s.title()  s.swapcase()
s.isalpha() s.isdigit() s.isalnum() s.isspace()
s.strip()  s.lstrip()  s.rstrip()                  # trim whitespace (or specific chars)
s.replace(old, new, count=-1)
s.startswith(p)  s.endswith(p)
s.count(sub)                                       # non-overlapping count
s.find(sub)                                        # returns -1 if not found (vs .index which raises)
ord('a') == 97        chr(97) == 'a'
'a' <= c <= 'z'                                    # range check, works because chars compare by codepoint

import string
string.ascii_lowercase    # 'abcdefghijklmnopqrstuvwxyz'
string.ascii_uppercase
string.digits
```

**Gotchas**
- `str` is immutable — every `s += x` allocates. Use `''.join(parts)` to build.
- `s.count(sub)` is non-overlapping: `"aaaa".count("aa") == 2`, not 3.
- `'a' in s` is O(n) substring search, not character-only.

---

## Numbers & math

```python
import math
math.inf  math.nan  math.pi
math.gcd(a, b)  math.lcm(a, b)              # lcm in 3.9+
math.isqrt(x)                               # exact integer sqrt
math.comb(n, k)  math.perm(n, k)            # 3.8+
math.log(x, base)  math.log2(x)  math.log10(x)
math.floor(x)  math.ceil(x)
divmod(a, b)                                # (q, r) in one call
pow(a, b, m)                                # (a^b) % m efficiently
abs(x)
round(x, ndigits)
float('inf')   float('-inf')                # works without math.inf
```

**Gotchas**
- `int / int` is float (`5 / 2 == 2.5`); use `//` for integer division.
- `-7 // 2 == -4` (floor, not truncation). For "toward zero", use `int(-7/2) == -3`.
- `-7 % 2 == 1` in Python (sign of result follows divisor). Different from C/Java.
- `float('inf') - float('inf') == nan`; comparing `nan == nan` is False.

---

## Iteration patterns

```python
# Pairwise (3.10+) — adjacent pairs
from itertools import pairwise
for a, b in pairwise(nums): ...

# Pre-3.10:
for a, b in zip(nums, nums[1:]): ...

# Sliding window of size k
from collections import deque
window = deque(maxlen=k)         # auto-evicts oldest when over capacity
for x in stream:
    window.append(x)

# Reverse iterate
for x in reversed(arr): ...

# Index from end
arr[-1]   arr[-2]                # last, second-last
```

**Gotchas**
- `reversed(arr)` returns an iterator — wrap in `list()` if needed twice.
- `deque(maxlen=k)` auto-evicts — great for fixed sliding windows.
- `nums[1:]` copies; for very large arrays, prefer `pairwise` or `zip(islice(...), ...)`.

---

## Functions & data classes

```python
from functools import lru_cache, cache, reduce
from operator import add, mul, itemgetter, attrgetter

@cache                                # 3.9+; unbounded memo
def f(i, j): ...

@lru_cache(maxsize=None)              # pre-3.9 equivalent
def f(i, j): ...

reduce(add, nums, 0)                  # functional sum (use `sum()` IRL)
items.sort(key=itemgetter(1))         # equivalent to lambda x: x[1], faster
```

**Gotchas**
- `@cache` keys on arguments — they must be **hashable** (no lists/dicts).
- Cached recursion may need higher recursion limit: `sys.setrecursionlimit(10**6)`.
- For LeetCode-style problems with `Solution` class methods, `@cache` works on methods but caches **self** too — usually fine because there's one instance.

---

## Common one-liners that show fluency

```python
# Transpose matrix
list(zip(*matrix))

# Rotate 90° clockwise
list(zip(*matrix[::-1]))

# All anagrams grouped
defaultdict(list)  # then key by sorted(word)

# Count distinct in window
len({...}) in O(k)

# Build adjacency list from edge list
adj = defaultdict(list)
for u, v in edges:
    adj[u].append(v); adj[v].append(u)

# 2D grid neighbors
DIRS = ((-1,0),(1,0),(0,-1),(0,1))
for dr, dc in DIRS: ...

# Prefix sum on the fly
from itertools import accumulate
pre = [0] + list(accumulate(nums))    # pre[i:j] sum = pre[j] - pre[i]

# Frequency tie-breaker sort
nums.sort(key=lambda x: (-counts[x], x))
```

---

## Recursion limit & input parsing

```python
import sys
sys.setrecursionlimit(10**6)            # for deep DFS / tree problems

# Read whole input fast (competitive programming)
data = sys.stdin.buffer.read().split()
it = iter(data)
n = int(next(it))
```

**Gotchas**
- Default Python recursion limit is ~1000 — easy to hit on skewed trees / linked lists.
- `sys.stdin.readline` is faster than `input()` in tight loops.
