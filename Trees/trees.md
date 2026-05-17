# Trees

**One-liner.** Recursive structure — most problems are "do X to root, recurse on children, combine".

## Visual
```
            4
          /   \
         2     6        Pre-order : 4 2 1 3 6 5 7     (root, L, R)
        / \   / \       In-order  : 1 2 3 4 5 6 7     (L, root, R)  ← sorted for BST
       1   3 5   7      Post-order: 1 3 2 5 7 6 4     (L, R, root)
                        BFS level : 4 | 2 6 | 1 3 5 7
```
Height *h* is what matters: balanced ⇒ h ≈ log n, skewed ⇒ h = n (everything degenerates to a list).

## Mental model
Trees are **recursive containers**: every subtree is itself a tree with the same shape of question. The interview pattern is "compute a value for me from values computed for my children" (post-order). Real systems mirror this: filesystems, DOM, database B-trees, AST — same recursive walks, just bigger fanout.

## Recognize it
- "binary tree" / "BST" / "n-ary tree"
- "depth / height / diameter"
- "lowest common ancestor"
- "serialize / deserialize"
- "validate" / "check property"
- "build tree from traversals"

## Pick the right traversal
| You need... | Use |
|---|---|
| sorted order from BST | **in-order** (L, root, R) |
| copy / serialize / pre-compute parent first | **pre-order** (root, L, R) |
| delete / aggregate from children | **post-order** (L, R, root) |
| level-by-level / shortest path in tree | **BFS** (queue) |
| bounded depth, want to avoid recursion limit | iterative DFS with stack |
| O(1) extra space on binary tree | **Morris traversal** |

## Skeletons

**Recursive DFS (post-order — most common in "compute on subtree")**:
```python
def dfs(node):
    if not node: return base_value
    L = dfs(node.left)
    R = dfs(node.right)
    return combine(node.val, L, R)
```

**Iterative in-order (BST sorted scan)**:
```python
st, cur = [], root
while cur or st:
    while cur:
        st.append(cur); cur = cur.left
    cur = st.pop()
    yield cur.val
    cur = cur.right
```

**Level-order BFS**:
```python
from collections import deque
q = deque([root]) if root else deque()
while q:
    sz = len(q)                      # snapshot one level
    for _ in range(sz):
        n = q.popleft()
        if n.left:  q.append(n.left)
        if n.right: q.append(n.right)
```

**BST insert / search / delete** — navigate by `val < node.val`. Delete with two children: replace with in-order successor (`min(right)`), then delete from right subtree.

## Morris traversal (O(1) space, in-order)

**Why it exists.** Recursive in-order uses O(h) stack; iterative uses an explicit stack of size O(h). Morris does it with **zero auxiliary memory** by temporarily reusing the tree's own `null` right-pointers as "threads" back to the in-order successor.

**Visual** — at any node `cur`, the trick is the **rightmost node of the left subtree (= the in-order predecessor of `cur`)**:
```
        cur                              cur
       /   \                            /   \
      L     R       step 1:            L     R
       \                                \
        ...P                             ...P
            \_________ thread ___________↗

We thread P.right → cur. Then go left to process the whole left subtree.
When we eventually walk back through P.right, we find ourselves at `cur` again,
visit it, undo the thread, and go right.
```

**Algorithm** (in-order):
```python
def morris_inorder(root):
    cur = root
    while cur:
        if cur.left is None:
            yield cur.val            # no left → visit, go right
            cur = cur.right
        else:
            # find in-order predecessor (rightmost in left subtree)
            pre = cur.left
            while pre.right and pre.right is not cur:
                pre = pre.right

            if pre.right is None:    # first time here → thread & descend left
                pre.right = cur
                cur = cur.left
            else:                    # second time → unthread, visit, go right
                pre.right = None
                yield cur.val
                cur = cur.right
```

**Why each node is visited at most O(1) times overall**: each edge is traversed at most 3 times (once down, once up via thread, once to detect & remove the thread). Total work = O(n).

**Pre-order Morris** — same skeleton, but `yield cur.val` **before** going left the first time (when you create the thread), not when you remove it.

**Post-order Morris** — harder; usually done via *reverse pre-order* of a mirrored tree, then reverse the output. Most interviews don't expect this version.

### Edge cases & gotchas specific to Morris
- The tree is **temporarily mutated** during the walk. If another thread reads it mid-traversal, it sees the threads — Morris is *not* concurrency-safe.
- If the traversal is **aborted mid-loop** (exception, break), threads remain → tree is corrupted. Wrap in try/finally and clean up if that's a concern.
- "Predecessor lookup is O(h)" — but amortized, the whole traversal is still O(n).
- For BSTs specifically, Morris gives you **sorted iteration in O(1) space** — the textbook win.
- **When to actually use it in an interview**: only if asked "can you do this without recursion *and* without a stack?" Otherwise the iterative-stack version is shorter and clearer.

## Variants (one line each)
- **Diameter** — post-order returning depth; track `max(L+R)` globally.
- **Balanced** — post-order returning depth or `-1` (sentinel for unbalanced).
- **Max path sum** — at each node, gain = `max(0, L) + max(0, R) + val`; return only one side up.
- **LCA in BST** — first node where `p.val ≤ node.val ≤ q.val`.
- **LCA in binary tree** — post-order; if both sides non-null, this node is LCA.
- **Validate BST** — pass down `(low, high)` bounds; check `low < val < high`.
- **Build from preorder + inorder** — root is `preorder[0]`; split inorder by it; recurse with index map.
- **Serialize/deserialize** — pre-order with `#` for null; deserialize with iterator.
- **Right side view** — BFS, take last of each level (or DFS pre-order tracking depth).
- **K-th smallest in BST** — in-order, stop at k.

## Edge cases
- empty tree (`root is None`) — return identity (0 / True / [] / None)
- single node — height = 0 or 1 (clarify the convention!)
- skewed tree → recursion depth = n → Python `RecursionError` at ~1000 (raise limit or go iterative)
- nodes with duplicate values — affects BST definition (`<` vs `<=`)
- "balanced" definition varies (every node vs root only)
- negative values in "max path sum" — `max(0, side)` to drop negative branches
- LCA where p or q is itself an ancestor — base case `node == p or node == q` returns node

## Complexity
DFS/BFS: O(n) time, O(h) space (h = height). Balanced h = log n, skewed h = n.
BST ops: O(log n) balanced, O(n) worst (skewed).

## Gotchas
- `sys.setrecursionlimit(10**6)` for skewed trees in interview environment.
- BFS by level: snapshot `len(q)` *before* the inner loop, not after.
- Morris traversal: re-links the tree temporarily — restore links on second visit.
- "Path sum" problems: clarify root-to-leaf vs any-to-any path.
- BST property holds for the *whole subtree*, not just immediate children — always pass bounds.
