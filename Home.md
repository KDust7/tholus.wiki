# tholus

uv, the Python package manager, compiled to WebAssembly and running in a browser tab.
It resolves with uv's own PubGrub solver, writes `uv.lock` and `pip compile` output a
server can reuse, caches to OPFS across reloads, and prints bytes that match the native
binary.

These pages are the repository's `docs/` directory. The source of truth is the repo; this
wiki is a rendering of it.

## Start here

| Page | What it covers |
| --- | --- |
| [Architecture](Architecture) | How the port is put together, and what it replaces |
| [Embedding](Embedding) | Running the engine from a page, layer 0 and layer 1 |
| [Pyodide](Pyodide) | Attaching a runtime, mounting an environment, source builds |
| [Transports](Transports) | Choosing how uv reaches an index |
| [Hosting](Hosting) | Serving the artifact: compression, caching, CSP |
| [Privacy](Privacy) | What leaves the browser and what is stored |
| [Parity](Parity) | The gate that keeps browser uv equal to native uv |
| [Comparison](Comparison) | Next to micropip and Pyodide's loadPackage |
| [Continuous Integration](Continuous-Integration) | Workflows, gates, and the local equivalent |

## If you only read two

[Embedding](Embedding) is how you drive it. [Parity](Parity) is why you can trust what
it prints.
