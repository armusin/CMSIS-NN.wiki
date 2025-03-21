## Install GCC toolchain
Navigate to the home directory
```
cd ~
```
Download the latest ARM GCC (replace with the latest version from https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)
```
wget https://developer.arm.com/-/media/Files/downloads/gnu/14.2.rel1/binrel/arm-gnu-toolchain-14.2.rel1-aarch64-arm-none-eabi.tar.xz
```
Extract the toolchain
```
tar -xf arm-gnu-toolchain-*-x86_64-arm-none-eabi.tar.xz
```
Move to /opt (optional but recommended)
```
sudo mv arm-gnu-toolchain-*-x86_64-arm-none-eabi /opt/arm-gcc
echo 'export PATH=/opt/arm-gcc/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```
## Build the library
In CMSIS-NN directory, create a directory and browse into it
```
mkdir build; cd build
```
In CMSIS-NN/build directory, run cmake for gcc
```
cmake .. -DCMAKE_TOOLCHAIN_FILE=../../ethos-u-core-platform/cmake/toolchain/arm-none-eabi-gcc.cmake -DTARGET_CPU=cortex-m55
```
and build the static library
```
make
```
## References
https://github.com/armusin/CMSIS-NN?tab=readme-ov-file#building-cmsis-nn-as-a-library
