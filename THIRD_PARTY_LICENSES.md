# Pocket Code Plugins — Third-Party Licenses

This file lists the upstream open-source projects whose binaries are
distributed via this release repository, together with their SPDX license
identifiers and the URLs where their full license texts can be found.

## vmware-labs/webassembly-language-runtimes
Used for: `lua.wasm`, `perl.wasm`, `php.wasm`, `ruby.wasm`  
License: Each runtime retains the license of its original language interpreter
(MIT for Lua, PHP-3.01 for PHP, Artistic/GPL for Perl, Ruby/BSD-2 for Ruby).  
Source: https://github.com/vmware-labs/webassembly-language-runtimes

## traefik/yaegi
Used for: `yaegi.wasm`  
License: Apache-2.0  
Source: https://github.com/traefik/yaegi  
Our changes: WASI wrapper — see `patches/yaegi-wasi-shim.patch`

## singlestore-labs/python-wasi
Used for: `python.wasm`  
License: PSF-2.0  
Source: https://github.com/singlestore-labs/python-wasi

## jprendes/emception
Used for: `clang.wasm`  
License: Apache-2.0 with LLVM Exception  
Source: https://github.com/jprendes/emception  
Our changes: Sandbox preopens patch — see `patches/emception-preopens.patch`

## microsoft/TypeScript
Used for: `tsc.js`, `typescript.js`  
License: Apache-2.0  
Source: https://github.com/microsoft/TypeScript  
Distribution: Extracted verbatim from the official `typescript` npm package.

## eclipse-jdt/eclipse.jdt.core (ECJ)
Used for: `ecj.jar`  
License: EPL-2.0  
Source: https://github.com/eclipse-jdt/eclipse.jdt.core  
Distribution: Downloaded from Maven Central (`org.eclipse.jdt:ecj`).

## Google r8
Used for: `d8.jar`  
License: BSD-3-Clause  
Source: https://r8.googlesource.com/r8  
Distribution: Downloaded from Google Maven
(`com.android.tools:r8`).

## dotnet/dotnet
Used for: `dotnet.wasm`  
License: MIT  
Source: https://github.com/dotnet/dotnet

## microsoft/roslyn
Used for: parts of `csharp-runner.dll`  
License: Apache-2.0  
Source: https://github.com/dotnet/roslyn

## ziglang/zig
Used for: `zig.wasm`  
License: MIT  
Source: https://github.com/ziglang/zig  
Distribution: Official WASI build from ziglang.org.

## JetBrains/kotlin
Used for: `kotlin-compiler-embeddable.jar`, `kotlin-stdlib.jar`  
License: Apache-2.0  
Source: https://github.com/JetBrains/kotlin  
Distribution: Downloaded from Maven Central
(`org.jetbrains.kotlin:kotlin-compiler-embeddable`,
`org.jetbrains.kotlin:kotlin-stdlib`).

## rhaiscript/rhai
Used for: `rust-script.wasm`  
License: MIT / Apache-2.0  
Source: https://github.com/rhaiscript/rhai  
Our changes: Custom WASI runner with stdin bridge (source in private app repo).

## dart-lang/sdk *(in development)*
Used for: `dart.wasm`  
License: BSD-3-Clause  
Source: https://github.com/dart-lang/sdk

## swiftwasm/swift *(in development)*
Used for: `swift.wasm`  
License: Apache-2.0 with Runtime Library Exception  
Source: https://github.com/swiftwasm/swift

## rust-lang/rust *(in development)*
Used for: `rustc-aarch64-android.tar.xz`  
License: MIT / Apache-2.0  
Source: https://github.com/rust-lang/rust
