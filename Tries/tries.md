# Tries (Prefix Trees)

**One-liner.** Tree keyed by characters; path from root to node spells a prefix.

## Visual
```
Insert "cat", "car", "card", "dog":

         (root)
         /    \
        c      d
        |      |
        a      o
       / \     |
      t   r    g●
      ●   |
          d●
                ● = end-of-word marker

Prefix "ca" → 5 descendants (cat, car, card, ...)
```

## Mental model
A trie is a **radix index over the alphabet** — exactly how DNS resolvers walk domain labels and how routers do longest-prefix-match on IPs. The path *is* the key; storage cost is shared across common prefixes. Tries beat hash sets the moment you need *prefix* queries or to enumerate completions.

## Recognize it
- "starts with prefix X"
- "auto-complete" / "search suggestions"
- "word search II" (multi-pattern grid search)
- "longest common prefix" across a stream of words
- "wildcard `.` match" / "design search" (`WordDictionary`)
- "replace word with shortest root" (compression)

## Pick this over...
| Instead of | Use a trie when |
|---|---|
| hash set of words | you need **prefix** queries, not just exact membership |
| sorted list + bisect | many queries on a fixed dictionary, prefix-shaped |
| naive substring search | searching N patterns in a string → Aho-Corasick variant of trie |
| storing word → DFS each query | doing DFS on a grid with **early-stop pruning** by current prefix |

## Skeleton
```python
class Trie:
    def __init__(self):
        self.children = {}        # char → Trie
        self.end = False

    def insert(self, w):
        node = self
        for c in w:
            node = node.children.setdefault(c, Trie())
        node.end = True

    def find(self, w, prefix=False):
        node = self
        for c in w:
            if c not in node.children: return False
            node = node.children[c]
        return True if prefix else node.end
```

## Variants (one line each)
- **`startsWith`** — same as `find(prefix=True)`.
- **Wildcard `.`** — recurse into all children when `c == '.'`.
- **Word Search II (grid + dictionary)** — insert all words; DFS the grid carrying current trie node; **prune** when `c not in node.children`; mark `node.word = w` at end-nodes for output.
- **Replace words (root replacement)** — walk trie char-by-char during sentence scan, stop at first `end`.
- **Longest word in dictionary** — BFS/DFS trie collecting words where every prefix is also a word.
- **Auto-complete top-K** — at each node, store heap or sorted list of best K completions.
- **Bit trie (XOR max)** — trie over 32-bit ints, MSB-first; at each level choose opposite bit when possible.

## Edge cases
- empty string insert/query — `end = True` at root (legal but easy to forget)
- duplicate inserts — idempotent, just re-sets `end = True`
- delete a word — only remove nodes that have no other `end` descendants (recursive)
- huge alphabet (e.g. unicode) — `dict` children, not fixed 26-array
- ASCII-only assumption → use `[None]*26` for 30–40% speedup
- in Word Search II: **remove word from trie** after finding to avoid duplicate results

## Complexity
Insert/search: O(L) where L = word length, independent of dictionary size.
Space: O(total chars) — can be huge for unrelated long strings (no sharing).

## Gotchas
- Don't store the whole word at every node — only at `end` nodes (or attach `word` only when terminating).
- For grid DFS + trie: passing the trie node *down* avoids re-walking the prefix from root each cell.
- "Search prefix" vs "search word" must distinguish — different boolean to check.
- For deletion, removing parent prematurely orphans sibling words.
