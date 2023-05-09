![NVIDIA CUDA logo](https://upload.wikimedia.org/wikipedia/en/b/b9/Nvidia_CUDA_Logo.jpg)

## Background
Slicer 2 contains support for GPU acceleration using the NVIDIA CUDA framework. CUDA is used throughout the project in various algorithms to provide fast parallel execution. To support a wider range of development machines, CUDA is an optional dependency for Slicer 2. When available on a system, Slicer 2 will automatically be compiled with CUDA support. Additionally, a compatible NVIDIA GPU is also required to run these algorithms. The **NV**IDIA **C**UDA **C**ompiler is known as **NVCC**. NVCC is available for free on Windows, Linux, and Mac. [It can be downloaded from NVIDIA](https://developer.nvidia.com/cuda-toolkit).

## Install Instructions
1. Install NVCC from [NVIDIA](https://developer.nvidia.com/cuda-toolkit)
2. Reboot your machine
3. Open Qt Creator (or your preferred IDE)
4. Run `Build -> Clear CMake Configuration`
5. Run `Build -> Run CMake`
6. You should now see `.cu` files in the project and sections that have `#ifdef NVCC_FOUND` enabled

## Optional Compilation and Running
CUDA is considered an optional dependency by Slicer 2. This means that all code written for the GPU either needs an additional CPU-only implementation, or to be disabled when there is no GPU present. There are two preconditions for GPU code to run:
1. Slicer 2 was compiled with GPU support using NVCC
2. A compatible GPU is available in the system
> Note: it is possible to compile Slicer 2 with NVCC installed, but no GPU present in your system. NVCC has no dependency on an actual GPU to compile, however you will be unable to test GPU code.

### Compilation
During compilation, the `NVCC_FOUND` preprocessor directive will be defined if the CUDA compiler was installed on the system. You may see various sections of Slicer 2 code that use:
```
#ifdef NVCC_FOUND

static void DoCoolStuffOnGPU()
{
    // This section is safe to use GPU code
}

#endif // NVCC_FOUND
```

These sections are only compiled when NVCC is installed on the system. As a result, you also need to surround any calls to functions like this with the same `#ifdef NVCC_FOUND` / `#endif // NVCC_FOUND` combo. This setup will allow devs who do not choose to install NVCC to continue to compile Slicer 2. Your CUDA code will need to be housed in a `.cu` file. After you install NVCC and re-rerun the Slicer 2 CMake, `.cu` files will appear in your IDE.
> Note: you can check if your Slicer 2 was compiled with GPU/ NVCC support by opening the `Help -> About Slicer 2` in the program.

### Running
Assuming your copy of Slicer 2 was complied with support for CUDA, you should be able to use the existing GPU accelerations by checking the `Profile -> Optimizations -> Enable GPU Acceleration` option in Slicer 2. This will instruct the `GPUManager` or simply `GPU` to allow algorithms to be run on the GPU. 
> Note: a compatible NVIDIA GPU is required (see compatible architectures below). You can check if your GPU is supported from within Slicer 2 by visiting the `Help -> About Slicer 2` dialog.

When writing GPU algorithms, you may need to determine if a GPU is present and if the setting to use it is enabled. To do so, `#include "managers/gpu_manager.h"` and use `GPU->use()` to get a boolean value telling you if it is fine to use the GPU version. You can also use `GPU->hasSupport()` to check if Slicer 2 was compiled with NVCC. Using `GPU->getDeviceIds()` returns a list of GPU ids (and therefore the number of) GPU installed in the system. `GPU->getDeviceInformation(device_id)` can be used to fetch the properties of the device in the system (memory, streaming multiprocessors, etc.).
> Remember: every time you call `GPU->use()`, you need to provide an alternative method for if there is no GPU in the system.

## Supported GPUs
CUDA requires each target architecture to be specified at compile time. This is done using the `CUDA_ARCHITECTURES` option in our CMake. See [this](https://en.wikipedia.org/wiki/CUDA#GPUs_supported) for a complete list of NVIDIA architectures.
> Note: this section should be updated every time we target a new version of CUDA.

### Slicer 2 currently targets:
| **Architecture Code** | **Name** | **Release data** |
|-----------------------|----------|------------------|
| 52                    | Maxwell  | Feb. 2014        |
| 53                    | Maxwell  | Jan. 2015        |
| 60                    | Pascal   | Apr. 2016        |
| 61                    | Pascal   | Apr. 2017        |
| 70                    | Volta    | Dec. 2017        |
| 75                    | Turing   | Sep. 2018        |
| 80                    | Ampere   | May 2020         |
| 86                    | Ampere   | Feb. 2021        |
| 87                    | Ampere   | Sep. 2022        |


## Tips for writing GPU algorithms in Slicer 2
Designing and writing algorithms for GPUs is a non-trivial undertaking. Special care must be taken to ensure that expensive operations such as copying to/ from the GPU and CPU are minimized. Additionally, CUDA provides (and many times expects) low-level C-like code. **It is highly recommended that you leverage high level CUDA abstractions such as the built in [Thrust Library](https://thrust.github.io/)**. These will alleviate much of the pain when dealing with GPU/ CPU memory management and Kernels.
### Helpful Resources
* [This series of tutorials](https://www.olcf.ornl.gov/cuda-training-series/) from the Oak Ridge Leadership Computing Facility are a great intro to CUDA
* [CUDA compiler overview](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#introduction)
* [C++ language features supported by NVCC](https://en.cppreference.com/w/cpp/compiler_support)
* [Features supported by CUDA versions](https://en.wikipedia.org/wiki/CUDA#Version_features_and_specifications)
* [NVIDIA CUB](https://github.com/NVIDIA/cub) another NVIDIA abstraction lib similar to Thrust
