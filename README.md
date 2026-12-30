# brainstorm-dag

Pure, O(V + E) immutable Directed Acyclic Graph (DAG) library for [Brainstorm](https://github.com/James-Danforth/brainstorm), backed by flat `IntBuf` and `BitSet` storage.

## Installation

Add `dag` under `[dependencies]` in your `brainstorm.toml`:

```toml
[dependencies]
dag = { git = "https://github.com/James-Danforth/brainstorm-dag", tag = "v0.1.0" }
```

Or pin the compressed `.bspkg` release asset with SHA-256 (zero-git):

```toml
[dependencies]
dag = { url = "https://github.com/James-Danforth/brainstorm-dag/releases/download/v0.1.0/brainstorm-dag.bspkg", sha256 = "<sha256-from-release>" }
```

Then resolve and lock dependencies:

```bash
brainstorm --project . deps
```

## Quickstart

```brainstorm
boundary allow { Cli }
use dag.graph.{dag_new, dag_add_node_full, dag_add_edge}
use dag.algo.{dag_waves, dag_critical_path, dag_affected, dag_subgraph}
use dag.render.{dag_to_ascii, dag_to_mermaid}

pub fn main() -> int {
  let mut g = dag_new()
  g = dag_add_node_full(g, "a", "Node A", "task", 2, Map.new())
  g = dag_add_node_full(g, "b", "Node B", "task", 5, Map.new())
  g = dag_add_node_full(g, "c", "Node C", "task", 10, Map.new())
  g = dag_add_node_full(g, "d", "Node D", "task", 3, Map.new())

  g = dag_add_edge(g, "a", "b")?
  g = dag_add_edge(g, "a", "c")?
  g = dag_add_edge(g, "b", "d")?
  g = dag_add_edge(g, "c", "d")?

  Cli.print(dag_to_ascii(g))
  Cli.print(dag_to_mermaid(g))

  match dag_critical_path(g) {
    Result.Ok(cp) => {
      let path = cp.path.join(" -> ")
      let w = cp.total_weight
      Cli.print("Critical path (weight={w}): {path}")
    },
    Result.Err(e) => Cli.print("Cycle: {e}"),
  }

  let blast = dag_affected(g, ["b"]).join(" -> ")
  Cli.print("Affected by 'b': {blast}")
  0
}
```

## Edge Semantics

`dag_add_edge(g, from, to)` means **`to` depends on `from`** (`from` runs before `to`):
- `dag_deps(g, to)` includes `from` (upstream dependencies)
- `dag_rdeps(g, from)` includes `to` (downstream dependents)

## API Reference

### `dag.graph`
Types:
- `DagNode { id: str, label: str, kind: str, weight: int, meta: Map<str, str> }`
- `DagEdge { from: str, to: str, label: str }`
- `Dag { nodes, node_order, node_idx, edges, deps, rdeps }`

| Function | Signature | Description |
| :--- | :--- | :--- |
| `dag_new` | `() -> Dag` | Create an empty DAG |
| `dag_add_node` | `(g: Dag, id: str, label: str) -> Dag` | Add/update a node (`kind="task"`, `weight=1`) |
| `dag_add_node_full` | `(g: Dag, id: str, label: str, kind: str, weight: int, meta: Map<str, str>) -> Dag` | Add/update a node with metadata & non-negative weight |
| `dag_add_edge` | `(g: Dag, from: str, to: str) -> Result<Dag, str>` | Add dependency edge `from -> to` (rejects unknown nodes & self-loops) |
| `dag_add_edge_labeled` | `(g: Dag, from: str, to: str, label: str) -> Result<Dag, str>` | Add labeled dependency edge |
| `dag_remove_node` | `(g: Dag, id: str) -> Dag` | Remove a node and all incident edges |
| `dag_has_node` | `(g: Dag, id: str) -> bool` | Check if node exists |
| `dag_get_node` | `(g: Dag, id: str) -> Option<DagNode>` | Look up node metadata |
| `dag_node_count` / `dag_edge_count` | `(g: Dag) -> int` | Count nodes or edges |
| `dag_deps` / `dag_rdeps` | `(g: Dag, id: str) -> List<str>` | Direct upstream deps or downstream dependents |
| `dag_roots` / `dag_leaves` | `(g: Dag) -> List<str>` | Nodes with in-degree 0 or out-degree 0 |

### `dag.algo` (All Strict O(V + E))
Types:
- `CriticalPath { total_weight: int, path: List<str> }`

| Function | Signature | Complexity | Description |
| :--- | :--- | :---: | :--- |
| `dag_waves` | `(g: Dag) -> Result<List<List<str>>, str>` | O(V + E) | Parallel execution waves (frontier-queue Kahn's). Returns exact cycle path on error |
| `dag_topo_sort` | `(g: Dag) -> Result<List<str>, str>` | O(V + E) | Deterministic topological ordering |
| `dag_find_cycle` | `(g: Dag) -> Option<List<str>>` | O(V + E) | Iterative 3-color `IntBuf` DFS returning exact cycle chain `["a", "b", ..., "a"]` |
| `dag_is_acyclic` | `(g: Dag) -> bool` | O(V + E) | True if graph contains no cycles |
| `dag_ancestors` | `(g: Dag, id: str) -> List<str>` | O(V + E) | All transitive upstream dependencies (`BitSet` BFS) |
| `dag_descendants` | `(g: Dag, id: str) -> List<str>` | O(V + E) | All transitive downstream dependents (`BitSet` BFS) |
| `dag_subgraph` | `(g: Dag, target_ids: List<str>) -> Dag` | O(V + E) | Minimal induced subgraph of `target_ids` + all their ancestors (multi-source BFS) |
| `dag_affected` | `(g: Dag, changed_ids: List<str>) -> List<str>` | O(V + E) | All nodes impacted by `changed_ids` in valid topological order |
| `dag_critical_path` | `(g: Dag) -> Result<CriticalPath, str>` | O(V + E) | Longest weighted path via flat `IntBuf` dynamic programming |

### `dag.render`
| Function | Signature | Description |
| :--- | :--- | :--- |
| `dag_to_ascii` | `(g: Dag) -> str` | Wave-by-wave terminal overview (`Wave 0: [ a ]`) |
| `dag_to_mermaid` | `(g: Dag) -> str` | Mermaid `flowchart TD` diagram |
| `dag_to_dot` | `(g: Dag) -> str` | Graphviz `digraph` DOT source |

## Local Development

```bash
brainstorm --project . check
brainstorm --project . test --strict
brainstorm --project . run --release
```

## License

MIT — see [LICENSE](LICENSE).
