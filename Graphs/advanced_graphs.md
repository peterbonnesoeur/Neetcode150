# Advanced Graphs

**One-liner.** When basic BFS/DFS/Dijkstra aren't enough: SCCs, shortest paths with negatives, MSTs, network flow, and Eulerian paths.

## Visual
```
SCC (strongly connected components):       MST:
                                              ●━2━●
   A ─→ B ─→ C                                ┃   ┃
   ↑    ↓    ↓                                3   1     keep edges that
   F ←─ E ←─ D                                ┃   ┃     don't form a cycle
                                              ●━━━●     (Kruskal: sort by w, union)
   SCCs: {A,B,E,F},  {C,D}
   condensation graph:    {A,B,E,F} → {C,D}    ← always a DAG

Topological sort = linearization of a DAG (build/dep order)
```

## Mental model
These algorithms are the **production-grade graph toolkit**: SCCs power compiler optimizers and dataflow analysis; topo sort runs every build system and Airflow DAG; MST underlies network design; max-flow underlies bipartite matching, image segmentation, and traffic routing. The interview question is usually "I gave you a weird graph problem — recognize which classical reduction it is."

## Recognize it
- "strongly connected components", "compress directed graph into a DAG"
- "shortest path with negative weights" / "detect negative cycle"
- "all-pairs shortest path", V ≤ ~500
- "minimum spanning tree" / "connect all cities with min cost"
- "max bipartite matching" / "max flow"
- "must use every edge exactly once" → Eulerian
- "swim in rising water" / "minimum effort path" → modified Dijkstra
- "alien dictionary" → topo sort on inferred edges

## Choose by problem
| Need | Algorithm | Time |
|---|---|---|
| SCCs (directed) | Tarjan or Kosaraju | O(V+E) |
| shortest path, negatives allowed | Bellman-Ford | O(V·E) |
| detect negative cycle | Bellman-Ford (extra relaxation) | O(V·E) |
| all-pairs shortest | Floyd-Warshall | O(V³) |
| MST sparse | Kruskal (sort + UF) | O(E log E) |
| MST dense | Prim with heap | O(E log V) |
| max flow | Dinic | O(V²·E) |
| bipartite matching | Hopcroft-Karp | O(E·√V) |
| Eulerian path/circuit | Hierholzer | O(E) |
| 2nd-shortest, k-shortest | Yen / modified Dijkstra | O(K·E log V) |

## Skeletons (sketches, not full implementations)

**Bellman-Ford**:
```python
dist = [inf]*n; dist[src] = 0
for _ in range(n - 1):
    for u, v, w in edges:
        if dist[u] + w < dist[v]:
            dist[v] = dist[u] + w
# one more pass: any relaxation = negative cycle exists
```

**Floyd-Warshall**:
```python
for k in range(n):
    for i in range(n):
        for j in range(n):
            dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])
```

**Kruskal (MST)**:
```python
edges.sort(key=lambda e: e[2])
uf = UnionFind(n); cost = 0
for u, v, w in edges:
    if uf.union(u, v): cost += w
```

**Tarjan SCC (skeleton — DFS w/ low-link)**:
- DFS with discovery time `disc[u]`, low-link `low[u]`, stack of "open" nodes.
- On backtrack, if `low[u] == disc[u]`, pop stack down to `u` — that's one SCC.

**Modified Dijkstra (path-weight = max edge / effort)**:
```python
# instead of dist[v] = dist[u] + w
# use   dist[v] = min(dist[v], max(dist[u], w))
# heap pops by current "max edge so far"
```

## Variants (one line each)
- **Swim in rising water** — Dijkstra where path cost = max cell value seen.
- **Path with min effort** — Dijkstra with `effort = max(effort, |diff|)`.
- **Cheapest flights within K stops** — Bellman-Ford limited to K+1 relaxations.
- **Reconstruct itinerary** — Hierholzer's algorithm; DFS with sorted neighbors, append on backtrack.
- **Alien dictionary** — build edges from adjacent word pairs at first differing char; topo sort.
- **Min cost to connect points** — Prim on complete graph using Manhattan distance.
- **Network delay time** — plain Dijkstra; answer = `max(dist)`.
- **Critical connections (bridges)** — Tarjan; edge is a bridge if `low[v] > disc[u]`.
- **Word ladder II** — BFS to build level layers, then DFS the layers backward to enumerate paths.

## Edge cases
- disconnected graph in shortest-path problems — return `inf` / `-1` for unreachable
- negative cycle reachable from source → no finite shortest path (must detect & report)
- Floyd-Warshall: diagonal init to 0, missing edges to `inf`; watch `inf + w` overflow in non-Python langs
- MST on disconnected graph → minimum spanning **forest**
- multigraphs (parallel edges) — keep all in adjacency list; matters for Eulerian
- Hierholzer needs the graph to be Eulerian — check degree parity (undirected) or in/out (directed) first
- Tarjan with **self-loops** — handle `disc[v] != -1 and v on stack` correctly

## Complexity recap
- Bellman-Ford: O(V·E) — fine up to V·E ~ 10⁷
- Floyd-Warshall: O(V³) — only viable for V ≤ ~500
- Tarjan/Kosaraju: O(V+E)
- Dinic: ~O(V²·E) (much better on unit-capacity bipartite: O(E·√V))

## Gotchas
- Dijkstra **fails on negative edges** even if no negative cycle — use Bellman-Ford.
- Tarjan recursion can exceed Python's recursion limit on large V — `sys.setrecursionlimit` or iterative.
- For "k stops" problems, naive Dijkstra is wrong (a shorter prefix may have more stops); use state `(cost, node, stops_left)`.
- Kruskal needs Union-Find with **path compression**; without it, you're at O(E·V).
- For shortest path in DAG, **topo sort + relax in order** is O(V+E) — beats Dijkstra.
