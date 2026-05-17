# Graphs

**One-liner.** Vertices + edges; almost every problem is "traverse" or "shortest path" or "connectivity".

## Visual
```
BFS from A (unweighted):                DFS from A:
                                         visits A, then dives:
         A                                 A → B → D → E → C → F
        / \      level 0: A
       B   C     level 1: B, C
      / \   \    level 2: D, E, F     dist[D] = 2 in BFS,
     D   E   F                        but might be deeper in DFS

Adjacency list                Adjacency matrix
  A: [B, C]                     A  B  C  D  E  F
  B: [A, D, E]                A 0  1  1  0  0  0
  C: [A, F]                   B 1  0  0  1  1  0       O(V²) space —
  ...                         ...                        use only when dense
```

## Mental model
A graph is a **relation drawn as dots-and-lines**. Almost any "things connected to other things" — friend network, build dependencies, web links, transit map, FSM, dependency-injection wiring — is a graph problem in disguise. Your first interview move: clarify *directed?* *weighted?* *cycles?* — those three answers pick your algorithm.

## Recognize it
- "grid" / "island" / "matrix region" → implicit graph
- "shortest path" / "fewest steps"
- "can you reach" / "connected components"
- "course schedule" / "dependency" → topo sort
- "redundant connection" / "accounts merge" → Union-Find
- "clone graph" / "valid tree"

## Pick the right algorithm
| You need... | Use |
|---|---|
| reach all / cycle / components | DFS or BFS |
| **shortest path in unweighted** | BFS |
| shortest path, non-negative weights | Dijkstra (heap) |
| shortest path, negative weights allowed | Bellman-Ford |
| all-pairs shortest | Floyd-Warshall (O(V³)) |
| order with prerequisites | Topological sort (Kahn or DFS) |
| dynamic connectivity, merge components | Union-Find |
| MST | Prim (heap) or Kruskal (sort edges + UF) |
| 0/1 edges (weights 0 or 1) | 0-1 BFS with deque |
| multi-source shortest | multi-source BFS (push all sources at start) |

## Representations
| Form | When |
|---|---|
| `adj = defaultdict(list)` | sparse, most cases |
| edge list `[(u,v,w)]` | Kruskal, Bellman-Ford |
| matrix `g[u][v]` | dense, Floyd-Warshall, V ≤ 500 |
| grid → neighbors via `(dr, dc) in [(-1,0),(1,0),(0,-1),(0,1)]` | implicit |

## Skeletons

**DFS (iterative)**:
```python
seen = {src}
stack = [src]
while stack:
    u = stack.pop()
    for v in adj[u]:
        if v not in seen:
            seen.add(v); stack.append(v)
```

**BFS (shortest path, unweighted)**:
```python
from collections import deque
dist = {src: 0}
q = deque([src])
while q:
    u = q.popleft()
    for v in adj[u]:
        if v not in dist:
            dist[v] = dist[u] + 1
            q.append(v)
```

**Dijkstra**:
```python
import heapq
dist = {src: 0}
h = [(0, src)]
while h:
    d, u = heapq.heappop(h)
    if d > dist[u]: continue            # stale
    for v, w in adj[u]:
        nd = d + w
        if nd < dist.get(v, float('inf')):
            dist[v] = nd
            heapq.heappush(h, (nd, v))
```

**Topological sort (Kahn / BFS)**:
```python
from collections import deque
indeg = [0]*n
for u in range(n):
    for v in adj[u]: indeg[v] += 1
q = deque(u for u in range(n) if indeg[u] == 0)
order = []
while q:
    u = q.popleft(); order.append(u)
    for v in adj[u]:
        indeg[v] -= 1
        if indeg[v] == 0: q.append(v)
# if len(order) != n → cycle
```

**Union-Find (path compression + union by rank)**:
```python
parent = list(range(n))
rank = [0]*n
def find(x):
    while parent[x] != x:
        parent[x] = parent[parent[x]]   # path compression (halving)
        x = parent[x]
    return x
def union(a, b):
    ra, rb = find(a), find(b)
    if ra == rb: return False
    if rank[ra] < rank[rb]: ra, rb = rb, ra
    parent[rb] = ra
    if rank[ra] == rank[rb]: rank[ra] += 1
    return True
```

## Grid-as-graph helpers
```python
ROWS, COLS = len(g), len(g[0])
def neigh(r, c):
    for dr, dc in ((-1,0),(1,0),(0,-1),(0,1)):
        nr, nc = r+dr, c+dc
        if 0 <= nr < ROWS and 0 <= nc < COLS:
            yield nr, nc
```

## Variants (one line each)
- **Number of islands** — DFS/BFS from each unvisited '1'; sink while visiting.
- **Max area island** — same, return max size.
- **Rotting oranges** — multi-source BFS from all rotten cells.
- **Walls and gates** — multi-source BFS from gates.
- **Pacific Atlantic** — two BFS/DFS from each ocean, intersect.
- **Surrounded regions** — flood-fill borders first; everything else flips.
- **Course schedule I/II** — topo sort; II returns the order.
- **Redundant connection** — Union-Find; first edge that fails union is the answer.
- **Network delay time** — Dijkstra from source, return max dist.
- **Cheapest flights K stops** — Bellman-Ford with K+1 relaxations, or Dijkstra with state `(cost, node, stops)`.
- **Word ladder** — BFS on words; precompute generic patterns (`h*t`) for O(L·N) neighbors.

## Edge cases
- empty graph / single node — connected? distance? clarify
- disconnected graph — loop `for src in nodes` to handle every component
- self-loops and parallel edges
- BFS without `visited` check → infinite loop in cyclic graphs
- Dijkstra with **negative edges** is wrong — use Bellman-Ford
- topo sort with **cycle** — Kahn yields `len(order) < n`
- grid bounds — `0 <= nr < ROWS and 0 <= nc < COLS` *before* accessing `g[nr][nc]`
- mutating `seen` while iterating neighbors — mark **on push**, not on pop, to avoid double-enqueue in BFS

## Complexity
- BFS/DFS: O(V + E)
- Dijkstra (binary heap): O((V+E) log V)
- Bellman-Ford: O(V·E)
- Floyd-Warshall: O(V³)
- Topo sort: O(V + E)
- Union-Find: ~O(α(n)) per op, effectively O(1)
- Kruskal: O(E log E); Prim with heap: O(E log V)

## Gotchas
- Mark visited **on push to queue** in BFS, not on pop — otherwise nodes get enqueued multiple times.
- For shortest path, BFS only works if all edges have **equal** weight; otherwise Dijkstra.
- "Edges 0 or 1" → 0-1 BFS: `appendleft` for 0-weight, `append` for 1-weight.
- Cycle detection in **directed** graph: 3-color DFS (white/gray/black) — gray-on-stack means back edge.
- Cycle detection in **undirected** graph: DFS with parent skip, or Union-Find.
- Union-Find with path compression alone is O(log n); add union-by-rank for ~O(α(n)).
