# Extension demos and native loading

The [`demo-extensions`](https://github.com/sw-ml-study/demo-extensions) repository exercises native MLPL integration in several ways. Not every demo calls `load_extension`, and the windowed graphics demos do not currently load the `native3d` shared library. Understanding the launch path explains which programs work in a stock native `mlpl-repl` and which require a purpose-built host.

The companion repository's [How the demos load native code](https://github.com/sw-ml-study/demo-extensions/blob/main/docs/demo-extension-loading.md) is the detailed source of truth. This page summarizes the user-visible architecture.

## Three integration shapes

| Demo family | Process that starts | How native capability enters MLPL | Works as a bare `.mlpl` invocation? |
|---|---|---|---|
| Persistent TodoMVC | Stock native `mlpl-repl` | MLPL calls `load_extension` with explicit HTTP-server and SQLite library paths | No; it requires built libraries and launcher arguments |
| HTTP client | Small Rust host | Host links the provider as an `rlib`, registers its C descriptor, then evaluates MLPL | No; `_http:get` is otherwise undefined |
| Cube, tic-tac-toe, Life, point cloud, Model Atlas, disk usage, audio spectrum, weight distribution | `mlpl-native3d-window` Rust application | Host embeds the evaluator and MLPL sources, injects a `Port`, and owns winit/wgpu and host services | Pure model/scene modules do; live applets do not |

The deterministic `just todomvc` HTML preview is pure MLPL and needs no native provider. The Yew ML microscope is a Rust/WASM application, not an MLPL native-extension consumer.

## Dynamic libraries and their entry point

Extension crates declare both `cdylib` and `rlib` outputs. A debug Cargo build places loadable libraries directly under `demo-extensions/target/debug/`; release builds use `target/release/`.

| Provider | macOS file | Linux file | Private namespace |
|---|---|---|---|
| Hello | `libmlpl_extension_hello.dylib` | `libmlpl_extension_hello.so` | `_hello` |
| HTTP client | `libmlpl_extension_http_client.dylib` | `libmlpl_extension_http_client.so` | `_http` |
| HTTP server | `libmlpl_extension_http_server.dylib` | `libmlpl_extension_http_server.so` | `_web` |
| SQLite | `libmlpl_extension_sqlite.dylib` | `libmlpl_extension_sqlite.so` | `_sqlite` |
| Headless native3d | `libmlpl_extension_native3d.dylib` | `libmlpl_extension_native3d.so` | `_native3d` |
| Boundary probe | `libmlpl_extension_boundary_probe.dylib` | `libmlpl_extension_boundary_probe.so` | `_boundary` |

Each loadable library exports `sw_mlpl_extension_v1`. The native loader opens that symbol, validates the versioned descriptor, registers its functions and native types, and retains the library for the process lifetime. Native code is trusted process code; only load libraries you trust.

The repository's `extensions/*/extension.toml` manifests describe a distributable layout under `native/<target-triple>/`. Ordinary Cargo builds do not copy artifacts into that package layout automatically.

## Loading by path or name

A native interpreter can load an explicit file:

```mlpl
ns = load_extension("/absolute/path/libmlpl_extension_sqlite.dylib")
```

It can also request a logical library name:

```bash
export MLPL_EXTENSION_PATH=/trusted/extensions/debug:/trusted/extensions/release
```

```mlpl
ns = load_extension("mlpl_extension_sqlite")
```

Name-based loading searches the colon-separated directories in `MLPL_EXTENSION_PATH` and applies the platform library prefix/suffix. The demo launchers favor explicit absolute paths, so they do not modify or depend on the caller's extension search path. `load_extension` returns the registered namespace on success and an `err(...)` value when the file or descriptor is invalid. Dynamic loading is native-only and unavailable in browser/WASM evaluation.

## TodoMVC: dynamic loading from MLPL

`just todomvc-server` delegates to [`scripts/run-todomvc-server`](https://github.com/sw-ml-study/demo-extensions/blob/main/scripts/run-todomvc-server). The script:

1. validates the data directory, database filename, and loopback port;
2. builds `mlpl-extension-http-server` and `mlpl-extension-sqlite`;
3. selects a native `mlpl-repl`;
4. constructs absolute paths to the resulting `.dylib` or `.so` files; and
5. passes both paths and the server configuration after `--` as MLPL arguments.

[`demos/todomvc/server.mlpl`](https://github.com/sw-ml-study/demo-extensions/blob/main/demos/todomvc/server.mlpl) reads those arguments and performs the actual registration:

```mlpl
web_library = list_get(args(), 0)?
sqlite_library = list_get(args(), 1)?
load_extension(web_library)
load_extension(sqlite_library)

connection = _sqlite:open(...)
server = _web:listen(...)
```

`just todomvc-reset` uses the same pattern for SQLite alone. By contrast, `just todomvc` only renders a deterministic HTML preview and does not open a database or socket.

Running `server.mlpl` without the launcher fails because its required arguments are absent. Passing nonexistent libraries makes `load_extension` fail; skipping the load calls leaves `_web:*` and `_sqlite:*` undefined. This is deliberate evidence that the native behavior comes from the loaded providers rather than hidden interpreter builtins.

## HTTP client: statically registered provider

`just http-client [URL]` starts a small host at [`tests/upstream-host/src/bin/http_client_demo.rs`](https://github.com/sw-ml-study/demo-extensions/blob/main/tests/upstream-host/src/bin/http_client_demo.rs). The host links `mlpl-extension-http-client` as an `rlib`, calls its exported Rust `static_entry()`, registers the returned V1 descriptor through the same public adapter used by dynamic loading, and then evaluates `demos/http-client/get.mlpl`.

There is no `dlopen`, `MLPL_EXTENSION_PATH`, or `load_extension` in this launch path. Running `get.mlpl` with an extension-free interpreter fails when it reaches `_http:get`. A separately built HTTP-client `cdylib` could be loaded explicitly, but this demo intentionally proves static-provider registration.

## Graphics: MLPL hosted by a native window application

The interactive graphics commands build and start `target/release/mlpl-native3d-window`. This Rust executable links `mlpl-eval`, winit, wgpu, and the generic scene implementation directly. It selects and embeds the appropriate tracked MLPL modules at compile time.

Current selectors include:

| Command | MLPL application |
|---|---|
| `just cube-3d` | Wireframe cube |
| `just tic-tac-toe` | Playable tic-tac-toe |
| `just life-3d` / `just life-torus` | Editable planar/toroidal Life |
| `just point-cloud` | Generated, pickable point cloud |
| `just model-atlas` / `just model-atlas-file` | Synthetic or file-backed tensor city |
| `just disk-usage` | Bounded filesystem visualization |
| `just audio-spectrum` | Audio discovery, decoding, playback, and spectrum scene |
| `just weight-distribution` | Bounded Safetensors/GGUF weight inspection |

At runtime the host creates an MLPL `Environment`, registers two bounded Rust channels as a typed `Port`, and inserts the resulting handle under the MLPL name `port`. The MLPL applet registers handlers with `on(port, ...)`, sends scene/view commands with `port_send`, and enters `run(port, state)`. The main-thread Rust event loop consumes those commands, renders through wgpu, and sends normalized input, resize, frame, and close records back to MLPL.

```mermaid
sequenceDiagram
    participant Host as mlpl-native3d-window
    participant Env as MLPL environment
    participant App as MLPL applet
    participant UI as winit/wgpu loop
    Host->>Env: create environment and inject port
    Host->>App: evaluate assembled MLPL source
    App->>Env: on(port, event, handler)
    App->>UI: port_send(scene or view command)
    UI->>App: normalized input/frame event
    App->>UI: retained patch or updated view
```

These windowed demos do **not** consult `MLPL_EXTENSION_PATH`, call `load_extension`, or use `libmlpl_extension_native3d.*`. That separately built library is a generic headless provider used to prove arrays, handles, lifecycle, and ABI behavior. It is not the current winit/wgpu window launcher.

Therefore, running a graphics `live-applet.mlpl` directly in stock `mlpl-repl` fails: the global `port` was never injected, and the CLI does not own the native main-thread window loop. The pure model, reducer, controls, and scene modules remain independently runnable and testable without the window host.

## Where to look in the source

- [Complete demo loading guide](https://github.com/sw-ml-study/demo-extensions/blob/main/docs/demo-extension-loading.md)
- [TodoMVC launcher](https://github.com/sw-ml-study/demo-extensions/blob/main/scripts/run-todomvc-server) and [MLPL server](https://github.com/sw-ml-study/demo-extensions/blob/main/demos/todomvc/server.mlpl)
- [Graphics launcher entry point](https://github.com/sw-ml-study/demo-extensions/blob/main/crates/mlpl-native3d-window/src/main.rs) and [MLPL/Port adapter](https://github.com/sw-ml-study/demo-extensions/blob/main/crates/mlpl-native3d-window/src/live.rs)
- [HTTP client static host](https://github.com/sw-ml-study/demo-extensions/blob/main/tests/upstream-host/src/bin/http_client_demo.rs)
- [Extension package layout](https://github.com/sw-ml-study/demo-extensions/blob/main/docs/extension-packages.md)
- [Core `load_extension` reference](https://github.com/sw-ml-study/sw-mlpl/blob/main/docs/lang-reference.md#native-extensions)
