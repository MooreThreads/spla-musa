# SPLA MUSA Integration Notes

## Scope

The MUSA integration extends SPLA's existing GPU backend abstraction and keeps the host, CUDA, and ROCm backends available.

## Source Lineage

- Upstream repository: https://github.com/eth-cscs/spla
- Inherited source version: v1.6.1
- Upstream baseline commit: `2bf5544f054401808ea477444f2235a1c87cde94`
- MUSA migration ref: `origin/musa-spla`

## Build Integration

CMake accepts `SPLA_GPU_BACKEND=MUSA`, sets `SPLA_MUSA`, locates the MUSA SDK through `MUSA_HOME`, and links `musart` plus `mublas`.

## MUSA Runtime Mapping

The GPU utility layer maps runtime, stream, event, pointer, and BLAS calls to MUSA and mublas while leaving the public SPLA APIs unchanged.

## Retained Source Structure

- `include/spla/`: public C and C++ headers.
- `src/gpu_util/`: GPU runtime and BLAS abstraction, including MUSA mappings.
- `src/spla/`: SPLA context, GEMM, and distributed GEMM implementations.
- `examples/`, `tests/`, `docs/`: inherited upstream materials.

## Maintenance Guidance

Keep the MUSA backend aligned with upstream interfaces, preserve non-MUSA backends, and keep license and notice files for retained source components intact.
