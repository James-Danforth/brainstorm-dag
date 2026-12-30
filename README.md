# brainstorm-dag

Pure, immutable Directed Acyclic Graph (DAG) library for [Brainstorm](https://github.com/James-Danforth/brainstorm).

## Features
- **Immutable DAG Builder (`core/graph.bs`):** Typed nodes (`id`, `label`, `kind`, `weight`, `meta`), labeled edges, self-loop & unknown-node validation, roots/leaves/deps/rdeps queries, and node removal.
- **Graph Algorithms (`core/algo.bs`):**
  - `dag_waves` — Deterministic parallel execution levels (Kahn's algorithm)
  - `dag_topo_sort` — Deterministic topological ordering
  - `dag_find_cycle` / `dag_is_acyclic` — Exact cycle path diagnostics (`a -> b -> c -> a`)
  - `dag_ancestors` / `dag_descendants` — Transitive upstream & downstream reachability
  - `dag_subgraph` — Minimal induced subgraph for targeted execution
  - `dag_affected` — Incremental invalidation / blast-radius in topological order
  - `dag_critical_path` — Longest weighted path through the DAG
- **Renderers (`core/render.bs`):** Graphviz DOT (`dag_to_dot`), Mermaid (`dag_to_mermaid`), and terminal wave-by-wave ASCII (`dag_to_ascii`).

## Installation

Add `dag` to your project's `brainstorm.toml`:

```toml
[dependencies]
dag = { git = "https://github.com/James-Danforth/brainstorm-dag", tag = "v0.1.0" }
```

Then run:

```powershell
brainstorm deps
```

## Usage

```brainstorm
use dag.graph.{dag_new, dag_add_node_full, dag_add_edge}
use dag.algo.{dag_waves, dag_critical_path, dag_affected}
use dag.render.{dag_to_ascii, dag_to_mermaid}
```

## Verify Locally

```powershell
brainstorm --project . check
brainstorm --project . test --strict
brainstorm --project . run --release
```
