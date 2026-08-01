# Apple Silicon and MLX

MLPL's MLX backend runs on Apple Silicon and exposes the same `device`-scoped language shape used by CUDA. Current work is converting the original eager host-round-trip implementation into persistent GPU-resident tensors so Metal performs general workloads efficiently.

## Basic source shape

```mlpl
device("mlx") {
  X = randn(7, [1024, 64])
  mdl = chain(linear(64, 256, 0), relu_layer(), linear(256, 64, 1))
  y = apply(mdl, X)
}
```

Run a shipped MLX demo from a workspace/build that enables the `mlx` feature. The exact owning workspace has changed during the cellular decomposition; the current CLI and native runtime manifests are authoritative.

## Two MLX deployment shapes

```mermaid
flowchart TD
    Client[REPL or script] --> Choice{MLX placement}
    Choice --> InProc[In-process MLX feature]
    Choice --> Server[mlpl-serve orchestrator]
    Server --> Peer[mlpl-mlx-serve peer]
    InProc --> Metal[Apple GPU through MLX]
    Peer --> Handle[Opaque device tensor handles]
    Handle --> Metal
    Metal --> Materialize[Explicit CPU materialization when needed]
```

- In-process mode links the Apple-native runtime into the evaluator.
- Peer mode routes a whole `device("mlx")` block to `mlpl-mlx-serve`; opaque handles keep tensors at the peer until materialized.

## Shipped capability

- MLX-backed arithmetic, matrix operations, activations, reductions, normalization, and relevant model-forward primitives.
- Device scopes and `to_device` movement with cross-device error handling.
- CPU/MLX parity tests within fp32 tolerance.
- Supported on-device training fast paths for the LoRA demo shape and the two-linear LoRA MLP used by tic-tac-toe.
- MLX-specific demos including LoRA, tic-tac-toe, neural-thicket, tiny-LM-oriented work, and remote/service flows, with availability depending on the current registry and build.
- A separate peer service integrated with the session server.

## Critical limitation

The older implementation converted `DenseArray` f64 data to MLX f32 and back around individual operations. More importantly, arbitrary `adam` graphs not recognized by a backend-specific fast path can use the CPU autograd tape. Therefore a GPU scope is not, by itself, proof that an arbitrary model trained on Metal.

The active persistent-tensor work enables Metal and introduces device-resident handles so forward values, tape intermediates, gradients, optimizer moments, and updates can remain on GPU. Treat general arbitrary-model GPU training as in progress until that work and parity coverage complete.

## When MLX helps

- Larger supported workloads that amortize launch overhead.
- Supported LoRA/MLP demo training paths.
- Remote Apple compute accessed through the browser or another machine.
- Research on unified-memory and persistent device-tensor execution.

Tiny models may remain faster on CPU. Measure release builds and inspect device telemetry.

Source references: [MLX guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/using-mlx.md), [MLX service guide](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/using-mlx-service.md), [GPU training design](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/future-saga-gpu-training.md), and [`components/native-rt`](https://github.com/sw-ml-study/sw-mlpl/tree/main/components/native-rt).
