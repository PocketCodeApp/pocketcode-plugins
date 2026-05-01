# Pocket Code — Plugin Release Repository

This repository hosts the **pre-built binary releases** of the optional
compiler/runtime plugins available in the
[Pocket Code Android app](https://github.com/PelayoNaredo/PocketCode).

No source code lives here. Blobs are built by the CI pipeline in the private
app repository and uploaded to GitHub Releases under this repo so the app can
download them without touching private infrastructure.

---

## How it works

1. User opens **Settings → Plugin Manager** in Pocket Code.
2. App fetches `manifest.json` from the latest release to get current SHA-256
   hashes.
3. User taps **Install** on a plugin; the app downloads and verifies each file.
4. Runners resolve the blobs transparently via `WasmRuntime.findBlob()`.

---

## Plugin catalog

| Plugin ID | File(s) | Size | Origin | License | Modified by us |
|---|---|---|---|---|---|
| `lua-wasm` | `lua.wasm` | ~600 KB | [vmware-labs/webassembly-language-runtimes](https://github.com/vmware-labs/webassembly-language-runtimes) | MIT | No — rebuilt from upstream |
| `perl-wasm` | `perl.wasm` | ~5.5 MB | [vmware-labs/webassembly-language-runtimes](https://github.com/vmware-labs/webassembly-language-runtimes) | Artistic / GPL-1.0+ | No — rebuilt from upstream |
| `yaegi-go` | `yaegi.wasm` | ~5.5 MB | [traefik/yaegi](https://github.com/traefik/yaegi) | Apache-2.0 | **Yes** — custom WASI wrapper + stdin/stdout bridge |
| `php-wasm` | `php.wasm` | ~10 MB | [vmware-labs/webassembly-language-runtimes](https://github.com/vmware-labs/webassembly-language-runtimes) | PHP-3.01 | No — rebuilt from upstream |
| `typescript-tsc` | `tsc.js`, `typescript.js` | ~12 MB | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | Apache-2.0 | No — extracted from official npm tarball |
| `java-ecj-full` | `ecj.jar` | ~3 MB | [eclipse-jdt/eclipse.jdt.core](https://github.com/eclipse-jdt/eclipse.jdt.core) | EPL-2.0 | No — downloaded from Maven Central |
| `java-ecj-full` | `d8.jar` | ~10 MB | [Google r8](https://r8.googlesource.com/r8) | BSD-3-Clause | No — downloaded from Google Maven |
| `python-wasm` | `python.wasm` | ~15 MB | [singlestore-labs/python-wasi](https://github.com/singlestore-labs/python-wasi) | PSF-2.0 | No — rebuilt from upstream |
| `ruby-wasm` | `ruby.wasm` | ~25 MB | [vmware-labs/webassembly-language-runtimes](https://github.com/vmware-labs/webassembly-language-runtimes) | Ruby / BSD-2 | No — rebuilt from upstream |
| `dotnet-csharp` | `dotnet.wasm`, `csharp-runner.dll` | ~32 MB | [dotnet/dotnet](https://github.com/dotnet/dotnet) + Roslyn | MIT + Apache-2.0 | **Yes** — custom Roslyn host `csharp-runner.dll` |
| `clang-cpp` | `clang.wasm` | ~45 MB | [jprendes/emception](https://github.com/jprendes/emception) | Apache-2.0 with LLVM Exception | **Yes** — patched WASI sandbox preopens |
| `zig-toolchain` | `zig.wasm` | ~50 MB | [ziglang/zig](https://github.com/ziglang/zig) | MIT | No — official WASI build |
| `kotlin-compiler-full` | `kotlin-compiler-embeddable.jar` | ~50 MB | [JetBrains/kotlin](https://github.com/JetBrains/kotlin) | Apache-2.0 | No — downloaded from Maven Central |
| `kotlin-compiler-full` | `kotlin-stdlib.jar` | ~1.5 MB | [JetBrains/kotlin](https://github.com/JetBrains/kotlin) | Apache-2.0 | No — downloaded from Maven Central |
| `rust-script-rhai` | `rust-script.wasm` | ~3 MB | [rhaiscript/rhai](https://github.com/rhaiscript/rhai) | MIT / Apache-2.0 | **Yes** — custom WASI runner with stdin file bridge |
| `dart-sdk-wasm` | `dart.wasm` | ~40 MB | [dart-lang/sdk](https://github.com/dart-lang/sdk) | BSD-3-Clause | **Yes** — dart2wasm + custom WASI shim (in development) |
| `swiftwasm` | `swift.wasm` | ~80 MB | [swiftwasm/swift](https://github.com/swiftwasm/swift) | Apache-2.0 with Runtime Library Exception | No — SwiftWasm Foundation official build (in development) |
| `rustc-android-arm64` | `rustc-aarch64-android.tar.xz` | ~250 MB | [rust-lang/rust](https://github.com/rust-lang/rust) | MIT / Apache-2.0 | **Yes** — cross-compiled for aarch64-linux-android (in development) |

---

## Modified plugins — what we changed

### `yaegi-go` — WASI wrapper
Yaegi's upstream binary targets Linux. We compile it with a thin WASI shim
that maps `stdin`/`stdout`/`stderr` and forwards `os.Args` from the WAMR
host. Patch lives in `patches/yaegi-wasi-shim.patch`.

### `csharp-runner.dll` — Roslyn host
A small .NET 9 console app (`src/csharp-runner/`) that accepts a `.cs` file
path, invokes Roslyn in-process, emits an in-memory assembly and runs
`Program.Main()`. Source stays in the private app repo.

### `clang.wasm` — Emception sandbox patch
Upstream Emception assumes a pre-mounted `/` root. We patch the preopens
list so WAMR exposes only `/project` and `/tmp`. Patch:
`patches/emception-preopens.patch`.

### `rust-script.wasm` — Rhai stdin bridge
The upstream Rhai CLI reads a file by path. We add a thin wrapper that
copies the WASM virtual stdin into a temp file before execution, letting
the app pipe source code without needing a writable filesystem preopen.
Source: private app repo `frontend/core/wasm/rhai-runner/`.

### `dart.wasm` — dart2wasm WASI shim  *(in development)*
dart2wasm targets a browser-like WASM environment. We add WASI glue for
`wasi_snapshot_preview1` syscalls used by `dart:io`. Work in progress.

---

## Release layout

Each GitHub Release (`plugins-v1`, `plugins-v2`, …) contains:

```
manifest.json               ← SHA-256 index consumed by the app at runtime
lua.wasm
perl.wasm
yaegi.wasm
php.wasm
tsc.js / typescript.js
ecj.jar / d8.jar
python.wasm
ruby.wasm
dotnet.wasm / csharp-runner.dll
clang.wasm
zig.wasm
kotlin-compiler-embeddable.jar / kotlin-stdlib.jar
rust-script.wasm
```

Files tagged `comingSoon` in the app (dart, swift, rustc) are **not yet
present** in releases.

---

## License summary

Each plugin carries the license of its upstream project (see table above).
Our modifications (`csharp-runner.dll`, WASI shims, patches) are released
under the same license as the Pocket Code app — see the app repository for
details.

The `manifest.json` and this README are released under
[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
