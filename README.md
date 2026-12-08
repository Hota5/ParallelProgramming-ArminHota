# ParallelProgramming-ArminHota
 
## Lab 10 - GPU programming models (OpenACC, OpenMP, OpenCL, CUDA)
 
### What I did
 
Downloaded the week-10 code from the course github. It has 4 folders, one for each programming model: openacc, omp, ocl and cuda. All 4 are the same stream triad example (c[i] = a[i] + scalar*b[i] on 20 million elements), just written in a different model. On the lab PC at school:
 
```
cd openacc
./StreamTriad
./StreamTriad_kern3
./StreamTriad_par3
 
cd ../omp
make -f Makefile.simple.gcc
 
cd ../ocl
./StreamTriad
 
cd ../cuda
make
./StreamTriad
```
 
The lab PC only has an Intel 2nd gen integrated GPU, no NVIDIA or AMD card. That's the main reason most of these didn't work.
 
### Results
 
| Model | Type | Did it run | Time (s) |
|---|---|---|---|
| OpenACC | directives | yes, on CPU | ~0.040 |
| OpenMP | directives | no, make failed | - |
| OpenCL | native | no, failed when running | - |
| CUDA | native | no, make failed | - |
 
### OpenACC
 
[OpenACC screenshot](openacc.png)
 
It ran. The serial version, kern3 (kernels) and par3 (parallel loop) all took about 0.040s. There's no GPU it can use, so OpenACC falls back to running on the CPU. It works, but there's no speedup. The 67x from the lab is only with an NVIDIA GPU.
 
### OpenMP
 
[OpenMP screenshot](openmp.png)
 
make failed with `unrecognized command-line option '-qthreaded'`. That flag is from a different compiler (IBM XL), gcc doesn't know it. The Makefile also has `-foffload=nvptx-none`, which means offload to an NVIDIA GPU, and this PC doesn't have one. So the Makefile is written for a different compiler and different hardware.
 
### OpenCL
 
[OpenCL screenshot](opencl.png)
 
When I ran it, it said `Device of requested type not found` and then `error -34`, `Invalid context`. The program asks for a GPU, but this old Intel GPU has no OpenCL driver. With no device it can't make a context, so it can't build the kernel. The last line says EZCL only supports AMD or NVIDIA anyway.
 
### CUDA
 
[CUDA screenshot](cuda.png)
 
make failed with `nvcc: No such file or directory`. nvcc is NVIDIA's CUDA compiler, and it isn't installed. There was already a compiled StreamTriad in the folder, but running it failed too because `libcudart.so.11.0` (the CUDA runtime) is missing. CUDA only runs on NVIDIA GPUs.
 
### Portability
 
- OpenACC and OpenMP are just pragmas on normal C code, so if there's no GPU the code still runs on the CPU. OpenACC showed that, it ran without changing anything, just no speedup. The downside is that it depends on the compiler, like the OpenMP Makefile that only works with specific compilers.
- OpenCL is an open standard, so in theory it runs on GPUs from any vendor and even CPUs. But it still needs a driver for the device, and this example code only supports AMD/NVIDIA.
- CUDA is the least portable, it's NVIDIA only. You get the most control but you're locked to one vendor. To run on AMD you'd have to port it to HIP.
 
### What this means
 
Only the directive version actually ran, and only on the CPU. So "portable" means the code runs everywhere, but to actually get GPU performance you still need the right GPU and compiler. On this PC none of the models could use the GPU.
