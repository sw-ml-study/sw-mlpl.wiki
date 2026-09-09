# sw-MLPL

sw-MLPL is Software Wrighter's Machine Learning Programming Language: a Rust-first, APL-inspired array and tensor language for learning, experimentation, visualization, and small-model training. It combines a language, a browser playground, native command-line tools, accelerator backends, worked demos, tutorials, and an inspectable runtime.

Programs can be explored in the CLI REPL, run as scripts, embedded in Rust, or—within the supported compiler subset—lowered to standalone native binaries that do not ship the parser or interpreter. See the [native compilation overview](Native-CPU#compilation-path) and detailed [compiler guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/compiler-guide.md).

MLPL also offers several presentation choices: terminal output, SVG/HTML/image artifacts, an inline browser/WASM interface, a browser connected to native compute, and extension-driven native graphics and application loops. [User Interfaces and Visualization](User-Interfaces-and-Visualization) compares these options.

Native integrations use more than one launch model. TodoMVC dynamically loads HTTP and SQLite libraries, the HTTP client uses a statically registered provider, and the graphics demos run MLPL inside a native window host with an injected event `Port`. [Extension Demos and Native Loading](Extension-Demos-and-Native-Loading) shows where the libraries are built, how registration happens, and why a live demo fails when its required host setup is absent.

[Try the browser playground](https://sw-ml-study.github.io/sw-mlpl/) with no installation, or begin with [Getting Started](Getting-Started).

```mermaid
flowchart LR
    Learn[Learn array and ML ideas] --> Language[MLPL language]
    Explore[Explore data and models] --> Language
    Train[Train and fine-tune models] --> Language
    Language --> Browser[Browser and WASM]
    Language --> CPU[Native CPU]
    Language --> MLX[Apple GPU via MLX]
    Language --> CUDA[NVIDIA GPU via CUDA]
    Browser --> Visualize[Interactive visualizations]
    CPU --> Visualize
    MLX --> Visualize
    CUDA --> Visualize
```

## What you can do

- Work with scalar, vector, matrix, and higher-rank arrays using concise array operations.
- Preserve meaning with named axes and typed ML value tags.
- Build models from linear, activation, normalization, embedding, attention, residual, LoRA, recurrent, and Engram pieces.
- Differentiate expressions, optimize parameters, and observe training with loss telemetry.
- Train tiny language models, classifiers, board policies, and supported LoRA models.
- Explore classical ML, dimensionality reduction, attention, image models, neural thickets, cellular automata, and other executable demos.
- Render charts, heatmaps, decision boundaries, model diagrams, 3-D scenes, and animated visualizations.
- Run locally in a terminal, entirely in a browser, or connect a browser or terminal client to a native compute server.
- Use CPU everywhere, MLX on Apple Silicon, and CUDA on supported Linux/NVIDIA hosts.
- Embed MLPL in Rust with the `mlpl!` macro or lower supported programs to native Rust binaries.

## Choose a path

| Goal | Start here |
|---|---|
| Try it without installing anything | [Browser and WASM](Browser-and-WASM) |
| Install and run scripts locally | [Getting Started](Getting-Started) |
| Understand the language | [Language Tour](Language-Tour) |
| See the full feature inventory | [Capability Matrix](Capability-Matrix) |
| Find a representative project | [Use Cases](Use-Cases) |
| Use native CPU execution | [Native CPU](Native-CPU) |
| Use an Apple Silicon GPU | [Apple Silicon and MLX](Apple-Silicon-and-MLX) |
| Use an NVIDIA GPU | [NVIDIA and CUDA](NVIDIA-and-CUDA) |
| Connect a browser to native compute | [Server and Remote Execution](Server-and-Remote-Execution) |
| Compare CLI, browser, SVG, and native graphics | [User Interfaces and Visualization](User-Interfaces-and-Visualization) |
| Understand how extension demos load native code | [Extension Demos and Native Loading](Extension-Demos-and-Native-Loading) |
| Compile a supported program to a native binary | [Native CPU — Compilation path](Native-CPU#compilation-path) |
| Understand the implementation | [Architecture and Flows](Architecture-and-Flows) |
| Browse demos and teaching material | [Demos and Learning Paths](Demos-and-Learning-Paths) |
| Find source documents and code | [Resources and Reference](Resources-and-Reference) |
| See known stale source documentation | [Documentation Errata](Documentation-Errata) |

## Link conventions

Links such as [Use Cases](Use-Cases) navigate within this wiki. Links such as [the repository README](https://github.com/sw-ml-study/sw-mlpl/blob/main/README.md) and [the language reference](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/lang-reference.md) open Markdown or text files in the `sw-mlpl` source repository. This distinction is used throughout the wiki.

## What's new and what surrounds the core

The [Recent Changes](Recent-Changes) page summarizes user-visible additions from 2026-08-04 through 2026-09-02, including the expanded compiler subset, native extensions and ports, file/stream tooling, compact syntax, and structural dataflow visualization.

The [Companion Repositories](Companion-Repositories) page maps the adjacent executable curricula, utilities, native extensions, reusable MLPL libraries, and the `emufpga` Serial Parameter Machine research project.
