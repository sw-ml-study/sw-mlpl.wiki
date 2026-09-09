# Resources and Reference

This page separates wiki navigation from source-repository documents. Wiki pages give a curated current overview; repository links open the actual Markdown, text, code, demos, contracts, or generated artifacts in `sw-mlpl`.

For a dated summary of the latest development window, see [Recent Changes](Recent-Changes). For independently maintained curricula, utilities, extensions, libraries, and hardware research, see [Companion Repositories](Companion-Repositories).

## Wiki map

- [Home](Home)
- [Getting Started](Getting-Started)
- [Language Tour](Language-Tour)
- [Use Cases](Use-Cases)
- [Execution Surfaces](Execution-Surfaces)
- [User Interfaces and Visualization](User-Interfaces-and-Visualization)
- [Extension Demos and Native Loading](Extension-Demos-and-Native-Loading)
- [Capability Matrix](Capability-Matrix)
- [Browser and WASM](Browser-and-WASM)
- [Native CPU](Native-CPU)
- [Apple Silicon and MLX](Apple-Silicon-and-MLX)
- [NVIDIA and CUDA](NVIDIA-and-CUDA)
- [Server and Remote Execution](Server-and-Remote-Execution)
- [Architecture and Flows](Architecture-and-Flows)
- [Demos and Learning Paths](Demos-and-Learning-Paths)
- [Documentation Errata](Documentation-Errata)

## Primary user documentation in the repository

- [README](https://github.com/sw-ml-study/sw-mlpl/blob/main/README.md)
- [Usage guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/usage.md)
- [Language reference](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/lang-reference.md)
- [REPL guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/repl-guide.md)
- [Compiler guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/compiler-guide.md)
- [Error handling](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/error-handling.md)
- [Thinking in Arrays: loops you keep, loops you lose](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/thinking-in-arrays.md)
- [Glossary source](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/glossary.md)

### Glossary coverage

The browser glossary searches all matching entries and orders the best match first. It covers language keywords, documented builtins, and ML concepts used to understand the demos. A repository test checks that every builtin in the inspect catalog is mentioned in the glossary.

Dedicated entries include array and visualization tools such as `range`, `flatten`, `running_sum`, `running_product`, `argtop_k`, `emit_frame`, `engram_stats`, `knn_graph`, `loss_curve`, `loss_landscape`, and `train_val_curve`. Concept entries include ICL, ICRL, MTP, test-time compute, rejection sampling, scaffolded reasoning, synthetic data, knowledge graphs, mHC, Engram, TRM, HRM, Dragon Hatchling, energy-based models, Hopfield networks, JEPA, Pareto frontiers, and world models. When MLPL does not implement a concept, the entry says so directly and points to the closest usable construct when one exists.

## Deployment and hardware documentation

- [Deployment configurations](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/configurations.md)
- [Running on Apple Silicon](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/running-with-apple-silicon.md)
- [Using MLX](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/using-mlx.md)
- [Using the MLX service](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/using-mlx-service.md)
- [CUDA runtime crates](https://github.com/sw-ml-study/sw-mlpl/tree/main/components/cuda-rt)
- [CUDA model crates](https://github.com/sw-ml-study/sw-mlpl/tree/main/components/cuda-model)
- [CUDA evaluator integration](https://github.com/sw-ml-study/sw-mlpl/tree/main/components/cuda-eval)
- [CLI server guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/using-cli-server.md)
- [Engram core](https://github.com/sw-ml-study/sw-mlpl/tree/main/components/engram)

## Architecture and implementation

- [Architecture](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/architecture.md)
- [Repository structure](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/repo-structure.md)
- [Compiler implementation tour](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/compiler-implementation.md)
- [Memory model](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/memory-model.md)
- [Visualization IR](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/viz-ir.md)
- [Web architecture](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/mlpl-web-architecture.md)

See [Documentation Errata](Documentation-Errata) for a concrete, non-destructive audit of stale source documentation found while building this wiki.

## Planning, status, and history records

These repository documents are development records rather than user-facing capability guides:

- [Change history](https://github.com/sw-ml-study/sw-mlpl/blob/main/CHANGES.md)
- [Release changelog](https://github.com/sw-ml-study/sw-mlpl/blob/main/CHANGELOG.md)
- [Historical saga status](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/status.md)
- [Saga history](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/saga.md)
- [Long-form project plan](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/plan.md)
- [Current development queue](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/future-sagas-queue.md)

Use these to study project chronology and direction. Use the preceding reference sections and capability pages for present behavior.

## Code and runnable material

- [All components](https://github.com/sw-ml-study/sw-mlpl/tree/main/components)
- [Demos](https://github.com/sw-ml-study/sw-mlpl/tree/main/demos)
- [Examples](https://github.com/sw-ml-study/sw-mlpl/tree/main/examples)
- [Contracts](https://github.com/sw-ml-study/sw-mlpl/tree/main/contracts)
- [Published playground](https://sw-ml-study.github.io/sw-mlpl/)
- [Published literate examples](https://sw-ml-study.github.io/sw-mlpl/literate/)

## Project license

The component workspaces declare MIT or Apache-2.0 licensing. Consult the repository's [LICENSE](https://github.com/sw-ml-study/sw-mlpl/blob/main/LICENSE) and [COPYRIGHT](https://github.com/sw-ml-study/sw-mlpl/blob/main/COPYRIGHT) files for the authoritative terms.
