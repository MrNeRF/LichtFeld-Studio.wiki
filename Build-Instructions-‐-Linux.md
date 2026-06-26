## Compiler Setup

If you are on Ubuntu 25.04 please note: https://github.com/MrNeRF/LichtFeld-Studio/issues/906

<details>
<summary><b>Ubuntu 24.04+ (GCC 14)</b></summary>

```bash
# Install GCC 14
sudo apt update
sudo apt install gcc-14 g++-14 gfortran-14

# Set as default
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-14 60
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-14 60
sudo update-alternatives --config gcc
sudo update-alternatives --config g++
```

</details>

<details>
<summary><b>Ubuntu 22.04 (Build GCC 14 from source)</b></summary>

```bash
# Install dependencies
sudo apt install build-essential libmpfr-dev libgmp3-dev libmpc-dev -y

# Download and build GCC
wget http://ftp.gnu.org/gnu/gcc/gcc-14.1.0/gcc-14.1.0.tar.gz
tar -xf gcc-14.1.0.tar.gz
cd gcc-14.1.0

# Configure and build (1-2 hours)
./configure --prefix=/usr/local/gcc-14.1.0 --enable-languages=c,c++ --disable-multilib
make -j$(nproc)
sudo make install

# Set up alternatives
sudo update-alternatives --install /usr/bin/gcc gcc /usr/local/gcc-14.1.0/bin/gcc 14
sudo update-alternatives --install /usr/bin/g++ g++ /usr/local/gcc-14.1.0/bin/g++ 14
```

</details>

<details>
<summary><b>Building on Ubuntu 26.04 with CUDA 13.x</b></summary>

## CUDA Toolkit
CUDA 12.8 or higher is required.  The CUDA toolkit in Ubuntu 26.04 is 12.4.  You can install the current NVIDIA-maintained toolkit from https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=26.04&target_type=deb_network
This toolkit installs in /usr/local/cuda so special handling may be needed to get vcpkg to find it.

## Add to your shell (or ~/.bashrc):

```bash
export CUDA_HOME=/usr/local/cuda
export CUDAToolkit_ROOT=/usr/local/cuda
export CUDAToolkit_LIBRARY_ROOT=/usr/local/cuda
export CMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc
export PATH=/usr/local/cuda/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
```

## Configure the Project
```
cmake -B build -S . \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES="75;86;89;90" \     # adjust for your GPU
  -DCUDAToolkit_ROOT=/usr/local/cuda \
  -DCUDAToolkit_LIBRARY_ROOT=/usr/local/cuda \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc \
  -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -G Ninja
```

## Complete the build
```bash
cmake --build build -j$(nproc)
```

## Common Issues & Fixes
* "Could not find CUDA library root" or nvcc not found → Ensure the direct /usr/local/cuda symlink exists and set the environment variables above.
* math_functions.h noexcept errors → Known issue with CUDA 13.1 and Ubuntu 26.04.  Use CUDA 13.2+.
* Unsupported gpu architecture 'compute_52' → Always specify -DCMAKE_CUDA_ARCHITECTURES="75" (or your GPU's compute capability).

These steps were validated on Ubuntu 26.04 with CUDA 13.3 and an RTX 2060.

</details>

## Linux Build

```bash
# Set up vcpkg (one-time setup)
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg && ./bootstrap-vcpkg.sh -disableMetrics && cd ..

## If you want you can specify vcpkg locally without globally setting env variable (see -DCMAKE_TOOLCHAIN_FILE version)
export VCPKG_ROOT=/path/to/vcpkg  # Add to ~/.bashrc

# Clone repository and submodules
git clone --recursive https://github.com/MrNeRF/LichtFeld-Studio
cd LichtFeld-Studio

# Build
cmake -B build -DCMAKE_BUILD_TYPE=Release -G Ninja

## Or if you want you can specify your own vcpkg 
# cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE="<path-to-vcpkg>/scripts/buildsystems/vcpkg.cmake" -G Ninja 

cmake --build build -- -j$(nproc)
```