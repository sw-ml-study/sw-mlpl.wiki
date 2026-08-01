# Language Tour

MLPL combines array-language concision with explicit ML concepts and an inspectable environment. It is suitable both for teaching and for expressing small executable experiments.

## Arrays and shape

```mlpl
v = iota(6)
M = reshape(v, [2, 3])
M * 10
transpose(M)
reduce_add(M, 1)
```

Arithmetic is element-wise with scalar broadcasting. The language includes reshape, transpose, indexing, rotation, composition, reductions, matrix multiplication, math functions, comparisons, random generation, and structural introspection.

Named axes attach meaning to dimensions:

```mlpl
X : [batch, feature] = reshape(iota(12), [4, 3])
labels(X)
reduce_add(X, "feature")
```

Shape and label mismatches become structured errors rather than unexplained downstream failures.

## Functions, control flow, and structured data

MLPL supports user functions, iteration, scoped constructs, conditional behavior, `try`/`catch`, Result propagation with `?`, and functional lenses for nested structures. APL2-inspired structure functions such as `depth`, `disp`, `size`, and `tally` make mixed and nested values inspectable.

## Autograd and training

```mermaid
flowchart LR
    Params[Parameters] --> Forward[Forward expression]
    Batch[Training batch] --> Forward
    Forward --> Loss[Loss]
    Loss --> Tape[Reverse-mode tape]
    Tape --> Grad[Gradients]
    Grad --> Optimizer[Adam or momentum SGD]
    Optimizer --> Params
    Loss --> Telemetry[Loss history and telemetry]
```

The reverse-mode tape covers the array operations used by the model layer. `grad` differentiates an expression with respect to parameters; `adam` and `momentum_sgd` update them. `train N { ... }` binds the current `step`, captures losses, and can stream metrics when evaluated through the server.

## Model DSL

Models are composable values, not opaque external objects. Important building blocks include linear and LoRA linear layers, activation layers, chains, residual connections, normalization, embeddings, positional encodings, attention and causal attention, convolutional/recurrent pieces, and the currently evolving Engram memory components.

```mlpl
mdl = chain(
  linear(8, 16, 1),
  relu_layer(),
  residual(chain(linear(16, 16, 2), relu_layer())),
  linear(16, 3, 3)
)
y = apply(mdl, X)
```

Use `params(mdl)`, `:models`, and `:describe mdl` to inspect the model rather than treating it as a black box.

## Typed ML values

The runtime can tag values with semantic roles such as logits, probabilities, losses, gradients, weights, biases, activations, learning rates, labels, and attention maps. Producers automatically attach many tags; consumers can reject incompatible values with tutoring-oriented errors. Tags are gradual and additive rather than a mandatory static type system.

## Data, tokenizers, and experiments

- `load` reads sandboxed native data; `load_preloaded` works with compiled-in datasets.
- `shuffle`, `batch`, and `split` support dataset workflows.
- Byte tokenization and BPE training/application/decoding are built in.
- `experiment "name" { ... }` groups reproducible work; native modes can persist run records.
- Model feasibility helpers estimate parameters, memory, and training time, and can calibrate against a device.

## Visualization

Primitive visualization types include scatter, line, bar, heatmap, decision boundaries, 3-D scatter, and specialized renderers. Higher-level helpers cover histograms, labeled scatter, loss curves, confusion matrices, model diagrams, Life animations, and 3-D or image-oriented views. Browser mode renders inline; CLI/server modes store or serve artifacts.

## Compilation and embedding

The interpreter is the broad interactive path. For a supported subset, `mlpl!` embeds MLPL in Rust and `mlpl build` lowers a `.mlpl` file to Rust/native code without shipping the parser or interpreter in the output. Review subset and parity limitations before selecting compilation as a deployment target.

For exact syntax and builtins, use the source repository's [language reference](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/lang-reference.md), [usage guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/usage.md), and [compiler guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/compiler-guide.md).

## Paper-driven work in progress

Engram already has CPU addressing primitives, an `engram` Model DSL value, `apply_engram`, differentiation, health statistics, and Tiny-LM integration. Those are completed foundations inside a larger in-progress program; GPU residency, MLX acceleration, large-model injection, checkpointing/scaling, and CUDA parity are not all complete. mHC is planned soon as a separate architecture experiment around constrained hyper-connections, residual-stream topology, parameterization, and visualization. It should not yet appear in a list of runnable language constructs.
