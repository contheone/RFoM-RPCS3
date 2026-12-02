# Linux build notes (initial RPCN34 release)

The supplied Linux backup contains RPCN protocol 34 and Linux-specific compiler and SDL CMake changes. Historical build environment: Ubuntu 24.04 under WSL, Clang 19, Ninja, CMake 3.28, Qt 6.11.1, LLVM 22.1.8. These notes are a starting point, not a verified clean rebuild recipe.

Known build choices included Release, `HAS_MEMORY_BREAKPOINTS=ON`, `USE_SYSTEM_LIBPNG=ON`, and `LLVM_DIR=/usr/lib/llvm-22/lib/cmake/llvm`. See the original Linux source archive for exact modifications and upstream BUILDING.md for prerequisites. The archive's third-party sources may differ from the upstream pinned submodules. Compare before rebuilding.

Example configure command (adjust Qt path and system dependencies):

```sh
CC=clang-19 CXX=clang++-19 cmake -S . -B build-linux -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DHAS_MEMORY_BREAKPOINTS=ON \
  -DUSE_SYSTEM_LIBPNG=ON -DBUILD_LLVM=OFF \
  -DLLVM_DIR=/usr/lib/llvm-22/lib/cmake/llvm
cmake --build build-linux --parallel
```

This example has not been executed against the reconstructed repository. AppImage packaging must be validated separately; do not label a new build as equivalent until tested.
