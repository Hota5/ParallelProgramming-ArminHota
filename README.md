# ParallelProgramming-ArminHota

## Lab 09 - GPU Architectures & Babel STREAM

### Babel STREAM Benchmark (OpenMP vs. OpenCL)

I compiled and ran the OpenMP (CPU) and OpenCL benchmarks from the `week-09` folder on the lab PC (Debian 13, Intel Core i3-2120, 2 cores / 4 threads, Intel HD Graphics 2000, no dedicated GPU):

```bash
g++ -O3 -std=c++11 -fopenmp -DOMP -Iomp -I. main.cpp omp/OMPStream.cpp -o omp-stream
./omp-stream

g++ -O3 -std=c++11 -DOCL -Iocl -I. main.cpp ocl/OCLStream.cpp -lOpenCL -o ocl-stream
./ocl-stream
```

### Results Comparison

| Kernel | OpenMP (CPU) | OpenCL (CPU via PoCL) | OpenMP Min (s) | OpenCL Min (s) |
| :--- | :--- | :--- | :--- | :--- |
| **Copy** | 9148.27 MB/s | 7437.58 MB/s | 0.05869 | 0.07218 |
| **Mul** | 8647.69 MB/s | 8187.98 MB/s | 0.06208 | 0.06557 |
| **Add** | 9529.56 MB/s | 8785.93 MB/s | 0.08451 | 0.09166 |
| **Triad** | 10496.42 MB/s | 8852.37 MB/s | 0.07672 | 0.09097 |
| **Dot** | 13887.81 MB/s | 638.92 MB/s | 0.03866 | 0.84028 |

* **Comparison:** Because 2nd-gen Intel HD Graphics 2000 lacks a modern OpenCL driver on Debian 13, OpenCL fell back to running on the i3-2120 CPU via PoCL (`cpu-sandybridge`). OpenMP outperformed OpenCL across all kernels since native OpenMP threads avoid OpenCL work-group scheduling overhead. `Dot` dropped sharply on OpenCL (`638.92 MB/s` vs `13887.81 MB/s`) because emulating GPU work-group barrier synchronization in software on a CPU is much slower than OpenMP's native reduction.

---

## GPUs in AI vs. Gaming

**How GPUs are used in AI:**
- AI training and inference mostly come down to massive matrix multiplications done in parallel across thousands of cores.
- Training pushes huge batches of data forward and backward to update model weights, while inference (generating tokens in an LLM) streams weights from VRAM to the cores and is mostly limited by memory bandwidth.

**Similarities:**
- Both use thousands of parallel cores (SIMT) doing the same math over huge arrays of data at once.
- Both rely on wide, high-bandwidth memory buses and Tensor Cores (AI uses them for matrix math, gaming uses them for DLSS upscaling).

**Differences:**
- **Workload:** Gaming GPUs focus on 3D rendering, shaders, and ray tracing; AI GPUs focus on matrix and tensor operations.
- **Precision:** Gaming mostly uses `FP32`/`INT32` for visual accuracy, while AI uses lower precision (`FP16` or `INT8`) because neural networks don't need full precision and it runs way faster.
- **Hardware & VRAM:** Gaming cards have ray tracing cores, display outputs, and 8–32 GB of GDDR6/GDDR7. Datacenter AI cards (like the H100) drop display ports and ray tracing cores, pack in way more Tensor Cores, add ECC memory and NVLink, and come with 80 GB+ of HBM memory.
- 
## Ollama model check (RTX 5090 32GB)

Using the **NVIDIA RTX 5090 (32 GB VRAM)** as the example:
- **Model:** `qwen3:32b` from `ollama` (~20 GB download).
- **Can it run it?** Yes, easily. Since the ~20 GB model plus context cache fits completely inside the RTX 5090's 32 GB of GDDR7 VRAM, the entire model runs directly on the GPU at full speed without needing to offload anything to slower system RAM.
