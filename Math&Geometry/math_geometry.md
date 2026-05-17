# Math & Geometry

**One-liner.** When the trick is an arithmetic observation or a coordinate transform, not a data structure.

## Visual
```
Rotate 90° CW = transpose + reverse each row

   1 2 3      transpose      1 4 7    reverse rows    7 4 1
   4 5 6  ─────────────→     2 5 8  ───────────────→  8 5 2
   7 8 9                     3 6 9                    9 6 3

Spiral order (peel layers):
       → → → →
       ↑     ↓
       ↑  →↓ ↓     direction order: right, down, left, up
       ↑ ↑ ← ↓     shrink the box: top++, right--, bot--, left++
       ↑ ← ← ←

Fast power: 13 = 1101₂ → x¹³ = x⁸·x⁴·x¹    (log₂(n) multiplies)
```

## Mental model
Most "math" interview problems aren't math — they're **representation tricks**. Storing digits as an array, slopes as `(dy/gcd, dx/gcd)` pairs, rotation as transpose+reverse: each one converts a fiddly arithmetic problem into a structural one. In production, this is the same instinct behind fixed-point arithmetic for currency, quaternion rotations in graphics, and prefix-sum-style aggregations.

## Recognize it
- "rotate / transpose / spiral" a matrix
- "set matrix zeroes" with O(1) extra space
- "happy number" / digit chains
- "pow(x, n)" / large exponent
- "multiply strings" / "plus one"
- "detect squares / rectangles" from points
- "GCD / LCM" / "count primes"
- "max points on a line" / collinearity
- "valid number" / parsing

## Common transforms (memorize)
```python
# Rotate 90° clockwise:  transpose then reverse each row
g = list(zip(*g))[::-1]                # or in-place: see below
# Rotate 90° counter-clockwise: reverse each row then transpose
# Rotate 180°: reverse the whole thing twice (rows then cols)

# In-place transpose (square matrix):
for i in range(n):
    for j in range(i+1, n):
        g[i][j], g[j][i] = g[j][i], g[i][j]

# Then reverse each row for CW rotation:
for row in g: row.reverse()
```

## Skeletons

**Fast power** (binary exponentiation):
```python
def my_pow(x, n):
    if n < 0: x, n = 1/x, -n
    ans = 1.0
    while n:
        if n & 1: ans *= x
        x *= x
        n >>= 1
    return ans
```

**Spiral order**:
```python
top, bot, left, right = 0, m-1, 0, n-1
out = []
while top <= bot and left <= right:
    for j in range(left, right+1): out.append(g[top][j])
    top += 1
    for i in range(top, bot+1):    out.append(g[i][right])
    right -= 1
    if top <= bot:
        for j in range(right, left-1, -1): out.append(g[bot][j])
        bot -= 1
    if left <= right:
        for i in range(bot, top-1, -1): out.append(g[i][left])
        left += 1
```

**Set matrix zeros (O(1) space)**:
- Use first row & col as markers; track first-row/first-col separately with two booleans.
- Two passes: mark, then zero.

**Happy number** (cycle detection on digit-square chain):
```python
def is_happy(n):
    seen = set()                       # or Floyd's cycle detection
    while n != 1 and n not in seen:
        seen.add(n)
        n = sum(int(d)**2 for d in str(n))
    return n == 1
```

**Plus one** (digit array + 1):
```python
for i in range(len(d)-1, -1, -1):
    if d[i] < 9: d[i] += 1; return d
    d[i] = 0
return [1] + d
```

**Multiply strings** (no big-int): standard schoolbook; `res[i+j+1] += n1[i] * n2[j]`; carry afterwards.

**Detect squares** — store point counts; for each diagonal pair `(p, q)`, the other two corners are deterministic.

**Max points on a line** — for each point, count slopes to all others; tiebreak with vertical / duplicate-point counts. Use `gcd` to canonicalize slope.

## Variants (one line each)
- **Pow(x, n)** — binary exponentiation; handle negative n.
- **Sqrt(x)** — binary search on `mid*mid ≤ x`.
- **GCD** — `from math import gcd`; `lcm = a // gcd(a,b) * b`.
- **Count primes** — Sieve of Eratosthenes; mark composites starting from `i*i`.
- **Reverse integer** — repeated `%10` and `//10`; check 32-bit overflow.
- **Palindrome number** — reverse half the digits; compare.
- **Excel column** — base-26 with no zero (1-indexed).
- **Robot bounded in circle** — after 1 cycle, robot must face a different direction OR be at origin.

## Edge cases
- **integer overflow** — Python is safe, but reverse-int problems specify 32-bit; check `[-2³¹, 2³¹-1]`.
- division by zero in slope problems → handle vertical lines as special key (e.g. `"inf"`).
- duplicate points in "max points on a line" — count separately, add to every line through that point.
- `0**0` — Python returns `1`, but problem may define it differently.
- negative modulo: Python's `%` is non-negative for positive modulus (different from C).
- empty matrix / 1×1 matrix — special-case spiral and rotation.
- pow with negative exponent + fractional base — watch precision.
- floating-point comparison: never `==` floats; use tolerance or rational arithmetic via `gcd`.

## Complexity
- Fast power: O(log n).
- Spiral / rotate: O(m·n).
- Set zeros O(1) space: O(m·n).
- Sieve of Eratosthenes: O(n log log n).
- Max points on a line: O(n²) with hash of slopes.

## Gotchas
- **Slope as a key**: don't use `float` — use `(dy/g, dx/g)` after dividing by `gcd`, with a sign convention (e.g. force `dx ≥ 0`).
- "Rotate 90° in place" is *transpose + reverse each row*; the order matters.
- Modular arithmetic: `(a * b) % m == ((a % m) * (b % m)) % m`; useful for `pow(a, b, m)` (Python built-in!).
- `math.isqrt(x)` (Py 3.8+) is the exact integer sqrt — prefer over `int(math.sqrt(x))`.
- "Plus one" propagating all 9s to add a leading `1` is the classic test case.
