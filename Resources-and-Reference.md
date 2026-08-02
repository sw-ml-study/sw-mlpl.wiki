# Resources and Reference

This page separates wiki navigation from source-repository documents. Wiki pages give a curated current overview; repository links open the actual Markdown, text, code, demos, contracts, or generated artifacts in `sw-mlpl`.

## Wiki map

- [Home](Home)
- [Getting Started](Getting-Started)
- [Language Tour](Language-Tour)
- [Use Cases](Use-Cases)
- [Execution Surfaces](Execution-Surfaces)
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

## Deployment and hardware documentation

- [Deployment configurations](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/configurations.md)
- [Running on Apple Silicon](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/running-with-apple-silicon.md)
- [Using MLX](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/using-mlx.md)
- [Using the MLX service](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/using-mlx-service.md)
- [CUDA foundation implementation record](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/saga-cuda-foundation.md)
- [CUDA demo parity record](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/saga-cuda-demo-parity.md)
- [General GPU training design](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/future-saga-gpu-training.md)
- [CLI server guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/using-cli-server.md)
- [Engram saga plan](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/engram-sagas-plan.md)
- [Paper-driven development notes, including mHC](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/paper-driven-development.txt)

## Architecture and implementation

- [Architecture](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/architecture.md)
- [Repository structure](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/repo-structure.md)
- [Compiler implementation tour](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/compiler-implementation.md)
- [Memory model](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/memory-model.md)
- [Visualization IR](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/viz-ir.md)
- [Web architecture](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/mlpl-web-architecture.md)
- [Evaluation decomposition](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/eval-decomposition-saga.md)

## Status, history, and planning

- [Current commit log summary](https://github.com/sw-ml-study/sw-mlpl/blob/main/CHANGES.md)
- [Release changelog](https://github.com/sw-ml-study/sw-mlpl/blob/main/CHANGELOG.md)
- [Saga status](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/status.md)
- [Saga overview](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/saga.md)
- [Forward plan](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/plan.md)

Status documents age at different rates. Prefer current source, tests, `CHANGES.md`, and completed saga records over an older guide's “planned” label. Prefer explicit limitation/design documents over assuming that a crate name implies general production capability.

See [Documentation Errata](Documentation-Errata) for a concrete, non-destructive audit of stale source documentation found while building this wiki.

## Code and runnable material

- [All components](https://github.com/sw-ml-study/sw-mlpl/tree/main/components)
- [Demos](https://github.com/sw-ml-study/sw-mlpl/tree/main/demos)
- [Examples](https://github.com/sw-ml-study/sw-mlpl/tree/main/examples)
- [Contracts](https://github.com/sw-ml-study/sw-mlpl/tree/main/contracts)
- [Published playground](https://sw-ml-study.github.io/sw-mlpl/)
- [Published literate examples](https://sw-ml-study.github.io/sw-mlpl/literate/)

## Project license

The component workspaces declare MIT or Apache-2.0 licensing. Consult the repository's [LICENSE](https://github.com/sw-ml-study/sw-mlpl/blob/main/LICENSE) and [COPYRIGHT](https://github.com/sw-ml-study/sw-mlpl/blob/main/COPYRIGHT) files for the authoritative terms.
