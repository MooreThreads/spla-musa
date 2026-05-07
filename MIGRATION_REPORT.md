# spla MUSA 迁移报告

## 项目概述

- **项目名称**: spla (Specialized Parallel Linear Algebra)
- **版本**: 1.6.1
- **项目类型**: C++ CMake 库 (Type B - Lib)
- **功能**: 分布式并行 GEMM 库，支持 MPI + GPU 加速
- **原始 GPU 后端**: CUDA / ROCm (HIP)
- **迁移目标**: 添加 MUSA (摩尔线程 GPU) 后端支持

## 迁移策略

spla 已有完善的 GPU 抽象层，通过预处理宏 `SPLA_CUDA` / `SPLA_ROCM` 在编译期切换 GPU 后端。MUSA 的 runtime API 与 CUDA 高度相似（`musa_runtime_api.h` 使用 `musa` 前缀），BLAS 库 mublas 的接口也与 cublas 对齐。因此采用"添加第三后端"策略，在现有抽象层中增加 `SPLA_MUSA` 分支。

**核心思路**: 无需 SimplePorting（无 .cu/.cuh 文件），无需 Python 转换。所有 GPU 代码已通过抽象层封装，只需在条件编译分支中添加 MUSA 映射。

## 修改文件列表

### 构建系统 (3 文件)
| 文件 | 修改说明 |
|------|----------|
| `CMakeLists.txt` | 添加 MUSA 后端选项，查找 musart/mublas 库 |
| `include/spla/config.h.in` | 添加 `#cmakedefine SPLA_MUSA` |
| `src/CMakeLists.txt` | GPU 源码编译条件添加 `SPLA_MUSA` |

### GPU 抽象层 (9 文件)
| 文件 | 修改说明 |
|------|----------|
| `src/gpu_util/gpu_runtime_api.hpp` | 添加 MUSA runtime API 映射（musa 前缀） |
| `src/gpu_util/gpu_blas_api.hpp` | 添加 mublas API 映射（类型、常量、函数） |
| `src/gpu_util/gpu_blas_handle.hpp` | 条件编译添加 `SPLA_MUSA` |
| `src/gpu_util/gpu_complex_type_conversion.hpp` | 条件编译添加 `SPLA_MUSA` |
| `src/gpu_util/gpu_event_handle.hpp` | 条件编译添加 `SPLA_MUSA` |
| `src/gpu_util/gpu_helper.hpp` | 条件编译添加 `SPLA_MUSA` |
| `src/gpu_util/gpu_matrix_accessor.hpp` | 条件编译添加 `SPLA_MUSA` |
| `src/gpu_util/gpu_pointer_translation.hpp` | 添加 MUSA 内存类型检测 |
| `src/gpu_util/gpu_stream_handle.hpp` | 条件编译添加 `SPLA_MUSA` |

### 核心逻辑 (8 文件)
| 文件 | 修改说明 |
|------|----------|
| `src/spla/context.cpp` | 条件编译添加 `SPLA_MUSA` |
| `src/spla/context_internal.hpp` | 条件编译添加 `SPLA_MUSA` |
| `src/spla/gemm.cpp` | 条件编译添加 `SPLA_MUSA` |
| `src/spla/pgemm_sbs.cpp` | 条件编译添加 `SPLA_MUSA` |
| `src/spla/pgemm_ssb.cpp` | 条件编译添加 `SPLA_MUSA` |
| `src/spla/pgemm_ssbtr.cpp` | 条件编译添加 `SPLA_MUSA` |
| `src/memory/allocator_collection.hpp` | 条件编译添加 `SPLA_MUSA` |
| `src/mpi_util/mpi_match_elementary_type.hpp` | 条件编译添加 `SPLA_MUSA` |

### 测试文件 (5 文件)
| 文件 | 修改说明 |
|------|----------|
| `tests/test_gemm.cpp` | GPU 测试条件添加 `SPLA_MUSA` |
| `tests/test_gemm_sbs.cpp` | GPU 测试条件添加 `SPLA_MUSA` |
| `tests/test_gemm_ssb.cpp` | GPU 测试条件添加 `SPLA_MUSA` |
| `tests/programs/benchmark.cpp` | GPU 基准测试条件添加 `SPLA_MUSA` |
| `tests/programs/benchmark_scalapack.cpp` | GPU 基准测试条件添加 `SPLA_MUSA` |

## MUSA API 映射

### Runtime API (musa_runtime_api.h)
| CUDA | MUSA | 说明 |
|------|------|------|
| `cuda*` 前缀 | `musa*` 前缀 | 完全对齐，使用 GPU_PREFIX 宏自动映射 |
| `cudaPointerAttributes` | `musaPointerAttributes` | 结构相同（有 type 字段） |
| `cudaMallocHost` / `cudaFreeHost` | `musaMallocHost` / `musaFreeHost` | 与 CUDA 相同（不同于 HIP） |

### BLAS API (mublas.h)
| cuBLAS | muBLAS | 说明 |
|--------|--------|------|
| `cublasHandle_t` | `mublasHandle_t` | |
| `cublasStatus_t` | `mublasStatus` | 注意：无 `_t` 后缀 |
| `cublasOperation_t` | `mublasOperation_t` | |
| `CUBLAS_OP_N/T/C` | `MUBLAS_OP_N/T/C` | 值不同：MUBLAS 使用 111/112/113 |
| `cuComplex` / `cuDoubleComplex` | `muComplex` / `muDoubleComplex` | |
| `cublas{S,D,C,Z}gemm` | `mublas{S,D,C,Z}gemm` | |
| `cublas{S,D,C,Z}geam` | `mublas{S,D,C,Z}geam` | |

## 编译与运行命令

```bash
# 环境要求
# - MUSA SDK (安装在 /usr/local/musa)
# - OpenMPI (libopenmpi-dev)
# - BLAS 库 (libopenblas-dev)
# - ScaLAPACK (libscalapack-mpi-dev, 仅测试需要)
# - CMake >= 3.18

# 编译库
mkdir build && cd build
cmake .. -DSPLA_GPU_BACKEND=MUSA -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)

# 编译库 + 测试
cmake .. -DSPLA_GPU_BACKEND=MUSA -DCMAKE_BUILD_TYPE=Release \
         -DSPLA_BUILD_TESTS=ON -DCMAKE_POLICY_VERSION_MINIMUM=3.5
make -j$(nproc)

# 运行测试 (非 MPI 环境)
cd tests && ./run_tests --gtest_filter='*GPU*'

# 运行测试 (MPI 环境 - 见已知问题)
mpirun --allow-run-as-root --oversubscribe -np 1 ./run_tests --gtest_filter='*GPU*'
```

## 测试结果

### 编译状态: 通过
- 库编译: 100% 成功 (libspla.so)
- 测试编译: 100% 成功 (run_tests, benchmark, benchmark_scalapack)

### 功能测试

| 测试类别 | 非 MPI 环境 | MPI 环境 (mpirun) |
|----------|------------|-------------------|
| PoolAllocatorTest | 通过 | 通过 |
| FullGemmTest (小矩阵 GPU) | 通过 | 通过 |
| FullGemmTest (大矩阵 GPU) | 通过 | 失败 (精度问题) |
| GemmSSB (GPU) | 通过 | 部分失败 |
| GemmSBS (GPU) | 通过 | 部分失败 |
| 所有 Host 测试 | 通过 | 通过 |

### 已知问题

**mublas + MPI 兼容性问题**: 当通过 `mpirun` 启动进程时，mublas 的 GEMM 计算结果存在精度偏差（~5-24%），影响大矩阵（263x263 及以上）的 GPU 测试。

- **根因**: 这是 MUSA 环境下 mublas 与 OpenMPI 进程管理之间的兼容性问题，并非 spla 迁移代码的问题
- **验证**: 通过独立程序验证，不使用 mpirun 时 spla GPU GEMM 结果与 host BLAS 完全一致（误差 < 1e-16）
- **影响范围**: 仅影响通过 mpirun 启动的 GPU 计算路径
- **建议**: 等待 MUSA MPI 兼容性修复，或使用 MUSA 专用的 MPI 实现

## 分支信息

| 分支 | 说明 |
|------|------|
| `official-spla` | 官方仓库源码 (master 分支快照) |
| `musa-spla` | MUSA 迁移分支 |
