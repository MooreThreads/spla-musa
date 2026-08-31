# SPLA MUSA

SPLA provides specialized parallel linear algebra routines for distributed matrix products. This repository is Moore Threads' MUSA adaptation of SPLA and preserves the inherited host, CUDA, ROCm, examples, tests, and documentation structure.

## Project Lineage

| Field | Value |
| --- | --- |
| Upstream repository | https://github.com/eth-cscs/spla |
| Inherited source version | v1.6.1 |
| Upstream baseline commit | `2bf5544f054401808ea477444f2235a1c87cde94` |
| MUSA migration ref | `origin/musa-spla` |
| Publication branch | `musa-v1.6.1` |
| Primary license | BSD 3-Clause |

## MUSA Adaptation

- Adds `SPLA_GPU_BACKEND=MUSA` to the CMake backend selector.
- Finds MUSA runtime and mublas through `MUSA_HOME` and defines `SPLA_MUSA` for MUSA builds.
- Extends GPU runtime, BLAS, pointer, stream, event, context, GEMM, and distributed GEMM paths for MUSA.

The repository retains upstream source structure and attribution. Non-MUSA backends and inherited documentation are kept unless a caller explicitly selects the MUSA-specific build path.

## Dependencies

- A C++17 compiler, CMake 3.18 or newer, MPI, and BLAS/LAPACK dependencies required by upstream SPLA.
- Moore Threads MUSA SDK with `musart` and `mublas`.
- Optional documentation tooling if rebuilding inherited documentation.

## Build

```bash
cmake -S . -B build -DSPLA_GPU_BACKEND=MUSA -DMUSA_HOME=/usr/local/musa
cmake --build build
```

Adjust dependency locations, compiler choices, MPI wrappers, and installation prefixes for your local environment.

## Basic Usage

- Use SPLA's C or C++ APIs as in upstream SPLA.
- Configure the build with `-DSPLA_GPU_BACKEND=MUSA` to enable MUSA GPU support.
- Host, CUDA, and ROCm paths remain in the source tree for source completeness.

## Repository Layout

- `include/spla/`: public C and C++ headers.
- `src/gpu_util/`: GPU runtime and BLAS abstraction, including MUSA mappings.
- `src/spla/`: SPLA context, GEMM, and distributed GEMM implementations.
- `examples/`, `tests/`, `docs/`: inherited upstream materials.

## Contributing

Keep MUSA changes scoped and reviewable, preserve upstream copyright notices, and avoid removing inherited source paths unless a future change proves they are obsolete for every retained backend.

## Attribution and License

This repository is derived from https://github.com/eth-cscs/spla. Moore Threads maintains the MUSA adaptation in this publication branch. See the root `LICENSE` file for the Moore Threads publication declaration and retained upstream license terms.
