# Linked List

**One-liner.** Pointer manipulation; the hard part is **not losing the rest of the list** while rewiring.

## Visual
```
Reverse [1→2→3→null]:

  step 0:  prev=⊥   curr=[1]→[2]→[3]→⊥
  step 1:  prev=[1]→⊥        curr=[2]→[3]→⊥
  step 2:  prev=[2]→[1]→⊥    curr=[3]→⊥
  step 3:  prev=[3]→[2]→[1]→⊥   curr=⊥          ← return prev

Slow/fast for middle/cycle:
   [1] → [2] → [3] → [4] → [5]
    s     ·     ·     ·     ·
    sf    s             sf            slow at 3 when fast hits end
```

## Mental model
Linked lists are **what arrays would be without indexing** — cheap inserts/deletes, no random access. Same shape as filesystem block chains, kernel free-lists, version-control DAGs (linearized). The interview signal is always "can you rewire without dropping the rest of the chain on the floor?" — and the answer is always *save `next` before you overwrite it*.

## Recognize it
- "reverse / rotate / partition" a list
- "merge two/K sorted lists"
- "detect cycle" / "find cycle start"
- "remove N-th from end"
- "reorder / palindrome"
- "deep copy with random pointers"
- "LRU / LFU cache"
- explicit pointer surgery requested

## Pick this over...
| Instead of | Use a linked list when |
|---|---|
| array | constant-time insert/remove at known node (no shift) |
| array | unknown size, you only stream |
| hash map | order matters AND you need O(1) move-to-front (LRU) |
| stack of nodes | you can use prev pointers and avoid extra memory |

## Five tricks that solve 80% of problems
1. **Dummy head** — `dummy = ListNode(0, head)`; return `dummy.next`. Eliminates "head is special" cases.
2. **Two pointers (slow/fast)** — middle, cycle detection, k-from-end.
3. **Reverse in place** — three pointers: `prev, curr, nxt = None, head, None`.
4. **Save next before rewiring** — the universal rule. `nxt = curr.next` *before* `curr.next = something_else`.
5. **Length pass first** — when you need k-th, length, or alignment.

## Skeletons

**Reverse**:
```python
prev, curr = None, head
while curr:
    nxt = curr.next
    curr.next = prev
    prev, curr = curr, nxt
return prev
```

**Slow / fast (middle / cycle)**:
```python
slow = fast = head
while fast and fast.next:
    slow, fast = slow.next, fast.next.next
# slow is middle (for even length: 2nd middle)
# if fast meets slow → cycle exists
```

**Cycle start (Floyd)**:
```python
# after slow == fast inside cycle:
p = head
while p is not slow:
    p, slow = p.next, slow.next
return p
```

**Merge two sorted**:
```python
dummy = tail = ListNode(0)
while a and b:
    if a.val <= b.val: tail.next, a = a, a.next
    else:              tail.next, b = b, b.next
    tail = tail.next
tail.next = a or b
return dummy.next
```

## Variants (one line each)
- **Reverse in groups of k** — reverse k nodes, attach tail; if `< k` left, leave as-is (or reverse, per problem).
- **Reorder list (L0→Ln→L1→Ln-1)** — find middle, reverse second half, weave.
- **Palindrome list** — same as reorder; compare halves after reversal.
- **Remove N-th from end** — fast pointer N ahead; advance both till fast at end.
- **Merge K sorted lists** — heap of `(val, idx, node)`, or divide-and-conquer pairwise merge.
- **Copy list with random pointer** — hash map `old → new`, or interleave clones in original then split.
- **Find duplicate number (in [1..n])** — treat array as linked list `i → nums[i]`, run Floyd → cycle start = duplicate.
- **LRU cache** — `dict` + doubly linked list with sentinel head & tail.
- **LFU cache** — `dict` of freq → DLL, plus `dict` of key → node; track `minFreq`.

## Edge cases
- empty list (`head is None`)
- single node — middle is itself; reverse returns itself; cycle impossible (unless self-loop)
- **two nodes** — fast/slow off-by-ones often hide here
- cycle includes head — Floyd still works
- when "delete head" — without dummy, you need a special case
- duplicates of the value to remove — the *value* could appear at head AND in middle
- losing the tail pointer after rewiring — always save `nxt`

## Complexity
Traversal: O(n). Slow/fast: O(n). Merge K with heap: O(N log k). LRU ops: O(1).
Space: typically O(1) except merge-K-heap (O(k)) and copy-with-random (O(n)).

## Gotchas
- Forgetting `dummy.next = head` before the loop turns "remove from front" into a NPE.
- `tail.next = a or b` works because either `a` or `b` is `None` at that point — clean and idiomatic.
- For middle: even-length lists have two middles; clarify which you want.
- For "remove n-th from end" with `n == length`: dummy node is the savior.
- LRU: the **doubly** linked part is what makes O(1) deletion possible — singly fails.
