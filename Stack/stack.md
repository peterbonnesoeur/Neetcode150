# Stack

**One-liner.** LIFO buffer for problems where the **most recent unresolved item** is what matters.

## Visual
```
Monotonic-decreasing stack scanning [3, 1, 4, 1, 5, 9]:
  step 0:  push 3                stack ↓ : [3]
  step 1:  1 < 3, push           stack ↓ : [3, 1]
  step 2:  pop 1, pop 3 (4>both) stack ↑ : [4]   ← those popped have next-greater = 4
  step 3:  push 1                stack ↓ : [4, 1]
  step 4:  pop 1, push 5         stack ↓ : [5]
  step 5:  pop 5, push 9         stack ↓ : [9]
```
Each element pushed/popped at most once → O(n).

## Mental model
The stack is your **memory of unfinished business**. In compilers it's the call stack and operator-precedence parser; in interviews it solves "next greater" and bracket-matching for the same reason — both are "wait until I see X, then resolve everything pending up to here."

## Recognize it
- "matching pairs" (parentheses, tags)
- "next greater / smaller element", "daily temperatures"
- "previous smaller / larger" → histogram, max-rectangle
- "evaluate expression" (RPN, infix)
- "undo" / "back" semantics
- recursion you want to make iterative (explicit stack)

## Pick this over...
| Instead of | Use a stack when |
|---|---|
| nested loop O(n²) for "next greater" | monotonic stack gives O(n) |
| recursion | depth could blow Python's 1000-frame limit |
| queue / BFS | order is *most-recent-first* |
| sorting | the input order itself carries the structure (parentheses, expression) |

## Monotonic stack skeleton (next greater element)
```python
stack, ans = [], [-1] * n            # stack stores INDICES
for i, x in enumerate(nums):
    while stack and nums[stack[-1]] < x:
        ans[stack.pop()] = x         # x is the next greater for popped index
    stack.append(i)
return ans
```
Rules:
- Want **next greater** → stack stays *decreasing* (pop while top `<` current).
- Want **next smaller** → stack stays *increasing* (pop while top `>` current).
- Want **previous** variant → same logic, but answer is what's *under* the new element when you push.

## Matching skeleton (valid parentheses)
```python
pairs = {')':'(', ']':'[', '}':'{'}
st = []
for c in s:
    if c in pairs:
        if not st or st.pop() != pairs[c]: return False
    else:
        st.append(c)
return not st
```

## Variants (one line each)
- **Daily temperatures** — monotonic decreasing stack of indices; pop when warmer day arrives.
- **Largest rectangle in histogram** — monotonic increasing stack; on pop, width = `i - stack[-1] - 1`; sentinel: append `0` to heights or use `i = n` at end.
- **Trap rain water (stack flavor)** — pop on rising bar, compute trapped slab.
- **Car fleet** — sort by position desc, push time-to-target; pop if behind merges into fleet ahead.
- **Min stack** — second stack of running minima, or store `(val, min_so_far)` tuples.
- **Eval RPN** — push numbers, on operator pop two (mind order!).
- **Decode string `3[a2[c]]`** — stack of `(prev_string, k)`.
- **Asteroid collision** — push positives, on negative pop while colliding.

## Edge cases
- empty input — return identity (empty / 0 / True)
- unmatched closer at index 0 (no opener to pop)
- unmatched opener at end (stack not empty after loop) — common forget
- ints in stack vs tuples — pick one and stick with it
- histogram: **forget the sentinel** → last bars never get popped
- RPN: `a - b` is `pop right, pop left` (order matters)
- monotonic stack with **duplicates**: `<` vs `<=` decides whether equal elements pop each other (depends on whether you want "strict next greater" or ">=").

## Complexity
O(n) amortized — each element pushed and popped at most once.

## Gotchas
- Store **indices**, not values, when you need positions (rectangles, daily temps).
- Sentinel trick: append `-inf` / `0` to inputs to flush remaining stack at the end.
- Don't confuse "next greater" (look right) with "previous greater" (look left) — both use a stack, but the answer-write step is different.
