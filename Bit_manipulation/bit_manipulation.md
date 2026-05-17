# Bit Manipulation

**One-liner.** Treat ints as fixed-width vectors of booleans; operate in parallel with `& | ^ ~ << >>`.

## Visual
```
       bit:  7 6 5 4 3 2 1 0
        a:   0 1 1 0 1 1 0 1   = 109
        b:   0 0 1 1 1 0 0 1   =  57
       ────────────────────
       a&b:  0 0 1 0 1 0 0 1   =  41   (mask common bits)
       a|b:  0 1 1 1 1 1 0 1   = 125   (union)
       a^b:  0 1 0 1 0 1 0 0   =  84   (difference)

Isolate lowest set bit:        Clear lowest set bit:
   x:    0 0 1 0 1 1 0 0          x:    0 0 1 0 1 1 0 0
  -x:    1 1 0 1 0 1 0 0         x-1:   0 0 1 0 1 0 1 1
 x&-x:   0 0 0 0 0 1 0 0       x&(x-1): 0 0 1 0 1 0 0 0   ← Kernighan
```

## Mental model
Bits are how the **hardware actually sees state** — a single 64-bit int is the same shape as a CPU register, a bitmap index, a permissions mask in `chmod`, an MTU-sized network flag set, a bloom-filter bucket. When n is small (≤ 20), a bitmask DP is often the *fastest* solution because it fits in cache and rides ALU ops. The trick is recognizing when "set of options" can be encoded as bits instead of objects.

## How numbers are actually stored

### Signed integers: two's complement
Positive numbers are plain binary. To get a negative, **invert all bits and add 1**:
```
   5  =  0000 0101
  ~5  =  1111 1010   (invert)
  -5  =  1111 1011   (add 1)
```
The leading bit is *not* a separate sign flag — it carries **negative weight**. For 8 bits the top bit is worth −128:
```
  1111 1011  =  -128 + 64 + 32 + 16 + 8 + 0 + 2 + 1  =  -5
```
**Why this scheme**: addition Just Works with no special cases — `5 + (-5)` overflows cleanly to zero, and there's only **one representation of zero**. Range for `n` bits is `-2^(n-1)` to `2^(n-1) - 1` (asymmetric: one more negative than positive).

**Python caveat**: Python ints are arbitrary precision, so they aren't *literally* fixed-width two's complement. But the bitwise ops behave **as if negatives were infinite sign-extended two's complement**:
- `~0 == -1` (an "infinite" string of 1s).
- `-5 >> 1 == -3` (arithmetic right shift, sign-extending).
- `bin(-5)` returns `'-0b101'`, **not** a two's-complement string — surprising. To get a fixed-width two's-complement view, mask: `bin(-5 & 0xFF) == '0b11111011'`.

### Floats: IEEE 754 (totally different scheme)
A 64-bit double has three fields:
```
 [ sign : 1 ][ exponent : 11 ][ mantissa/fraction : 52 ]

 value  =  (-1)^sign  ×  1.mantissa(binary)  ×  2^(exponent - 1023)
```
- **Sign bit**: flipping just this bit negates the number. That's why `+0.0` and `-0.0` both exist (and compare equal, but `1/+0.0 == +inf` while `1/-0.0 == -inf`).
- **Exponent**: stored with a **bias** of 1023 (for doubles). A stored value of 1023 means actual exponent 0. Bias instead of two's complement so the bit patterns sort in roughly numeric order — useful for fast float comparison via int reinterpretation.
- **Mantissa**: 52 stored bits, plus an **implicit leading 1** (since normalized binary always starts with 1.). So you get 53 bits of effective precision (~15–17 decimal digits).

Example, `5.0 = 1.25 × 2²`:
```
  sign     = 0
  exponent = 2 + 1023 = 1025 = 100 0000 0001
  mantissa = .25 in binary  = 0100…0
```
`-5.0` is **the same bit pattern with the sign bit flipped** — single-bit difference.

### The key contrast (and why it matters in interviews)
- **Integers**: negation transforms the *whole* bit pattern (invert + 1). Sign emerges from weighted bits.
- **Floats**: negation flips *one* isolated sign bit. Magnitude bits untouched.
- Bit ops like `n >> 1`, `n & 1`, `n ^ k` are only meaningful on **integers**. Applying them to a float (via `struct.pack`/`unpack` reinterpretation) would manipulate exponent/mantissa fields — *not* divide by 2 or test parity.
- Special float values (`NaN`, `±inf`, denormals) live in reserved exponent patterns. `NaN != NaN` — use `math.isnan`, not `==`.

## Recognize it
- "find unique" / "single number" with constraint "every other appears twice / thrice"
- "count set bits" / "Hamming distance"
- "power of 2 / 4"
- "sum of two ints without `+`"
- "reverse bits"
- "subsets" via bitmask (small n, e.g. n ≤ 20)
- "DP over subsets" (bitmask DP, TSP)
- "flip / toggle / set / clear specific bit"

## Pick bit tricks over arrays when...
| Instead of | Use bits when |
|---|---|
| `set` / `dict` of small ints | n ≤ 32 (or 64): a single int is your set, O(1) ops |
| iterating `True/False` flags | a bitmask packs 32 flags into one register |
| string/array hash for state | bitmask DP — fast and cache-friendly |
| `count` on list of bools | `bin(x).count('1')` or `x.bit_count()` (Py 3.10+) |

## Operator cheat sheet
| Op | Symbol | Meaning |
|---|---|---|
| AND | `&` | mask out / test bit |
| OR  | `\|` | set bit |
| XOR | `^` | flip bit / pairwise difference |
| NOT | `~` | invert (Python: signed, infinite-precision) |
| Shift | `<<`, `>>` | multiply / divide by powers of 2 |

## The 10 tricks worth memorizing
```python
# 1. Test bit i:          x & (1 << i)
# 2. Set bit i:           x | (1 << i)
# 3. Clear bit i:         x & ~(1 << i)
# 4. Toggle bit i:        x ^ (1 << i)
# 5. Lowest set bit:      x & -x                    # isolates lowest 1
# 6. Clear lowest set:    x & (x - 1)               # Brian Kernighan
# 7. Count set bits:      x.bit_count()             # Py 3.10+; else bin(x).count('1')
# 8. Power of 2:          x > 0 and x & (x - 1) == 0
# 9. Swap without temp:   a ^= b; b ^= a; a ^= b
# 10. Iterate subsets of mask m:
#       sub = m
#       while sub:
#           use(sub); sub = (sub - 1) & m
```

## Variants (one line each)
- **Single number (others appear twice)** — XOR all → answer (`a^a=0`, `a^0=a`).
- **Single number II (others thrice)** — bitwise sum mod 3 per bit, or two-state machine `(ones, twos)`.
- **Single number III (two unique)** — XOR all = `a^b`; pick any set bit, partition by that bit, XOR each half.
- **Missing number in `[0..n]`** — XOR indices and values.
- **Hamming weight (count 1s)** — `x.bit_count()` or Kernighan loop.
- **Reverse bits (32-bit)** — loop 32 times: `ans = (ans << 1) | (x & 1); x >>= 1`.
- **Sum of two ints without `+`** — `while b: a, b = (a ^ b) & MASK, ((a & b) << 1) & MASK`.
- **Power of 2** — `x & (x-1) == 0` (and `x > 0`).
- **Count bits 0..n** — `dp[i] = dp[i >> 1] + (i & 1)`.
- **Subsets via bitmask** — for `mask in range(1<<n)`: `[nums[i] for i in range(n) if mask>>i & 1]`.
- **Bitmask DP (TSP)** — `dp[mask][i]` = best ending at i having visited `mask`.

## Edge cases
- **negative numbers in Python** — Python ints are infinite-precision; `~x = -x-1`. For 32-bit semantics, mask with `0xFFFFFFFF` and re-sign:
  ```python
  MASK = 0xFFFFFFFF
  ans = (...) & MASK
  if ans >= 0x80000000: ans -= 0x100000000   # back to signed
  ```
- **operator precedence**: `&` and `|` bind *looser* than `==`! Always parenthesize: `(x & 1) == 0`, not `x & 1 == 0` (which is `x & (1 == 0)`).
- shifting by ≥ word size — defined in Python (just keeps growing), but UB in C/C++.
- `~0 == -1` in Python (two's complement, infinite precision).
- XOR-tricks fail if any element appears an even number of times when you needed odd, or vice versa.
- iterating subsets includes the **empty** subset only if you add `use(0)` at the end (the loop above stops before zero).

## Complexity
Bit ops are O(1) on machine words (O(word_size / 64) for big ints).
- "Iterate subsets of a mask of size k" → O(2^k).
- "Iterate subsets of subsets across all masks of n" → O(3^n) (classic identity).

## Gotchas
- Python `~x` is **not** what C gives — Python has no fixed width. Mask explicitly.
- `int.bit_length()` returns position of highest set bit + 1; `(1 << x.bit_length()) - 1` gives "all ones up to MSB".
- `bin(-3)` returns `'-0b11'`, not a two's-complement string — don't `bin(x).count('1')` for negatives.
- `&` vs `and`: `&` is bitwise, `and` is short-circuit boolean. Different things.
- Bitmask DP only viable for n ≲ 20 (2^20 ≈ 10⁶ masks).
