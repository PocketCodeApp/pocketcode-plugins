# Patches applied to upstream plugins

This directory contains patches and notes for plugins where we modified
upstream sources before building the WASM/JAR binary.

## yaegi-wasi-shim.patch
**Plugin:** `yaegi-go`  
**What:** Adds a WASI compatibility shim so Yaegi's Linux binary compiles
to `wasm32-wasip1`. Maps `wasi_snapshot_preview1` fd_write/fd_read to the
expected Go runtime hooks and forwards `os.Args` from WAMR host.

## emception-preopens.patch  
**Plugin:** `clang-cpp`  
**What:** Restricts the preopens list in the Emception bundle to `/project`
and `/tmp` only, matching the sandbox WAMR exposes to the app.

## rhai-stdin-bridge  
**Plugin:** `rust-script-rhai`  
**What:** The upstream Rhai CLI only reads files by filesystem path.
Our wrapper copies WASM virtual stdin into a temp file before invoking
the interpreter, so the app can pipe source code over stdin without
needing a writable preopen. Source lives in the private app repo under
`frontend/core/wasm/rhai-runner/`.

## csharp-runner (custom)
**Plugin:** `dotnet-csharp`  
**What:** A small .NET 9 console app that hosts the Roslyn compiler
in-process. Accepts a `.cs` file as argument, compiles it to an in-memory
assembly, and executes `Program.Main()`. Captures stdout/stderr and returns
them to the WAMR host. Source: private app repo
`frontend/core/wasm/csharp-runner/`.
