## Table of Contents
 - [CMake](#cmake)
 - [Include](#include)
 - [Pages](#pages)

## CMake
Once installed ([Installing](Installing)):
```cmake
find_package(utils 5.0.0 REQUIRED)                      # minimal version
target_link_libraries(${TARGET} PRIVATE utils::utils)   # includes, static lib & OpenSSL
```

The library linked follows the `CMAKE_BUILD_TYPE` of your project:

| Your build type | Library | Package needed (Linux) | Package needed (Windows) |
| --------------- | ------- | ---------------------- | ------------------------ |
| `Debug` | `libutils_debug.a` | `libutils-db` | `mingw64-libutils-db` |
| `Asan` | `libutils_asan.a` (build your project with `-fsanitize=address` too) | `libutils-as` | none (no AddressSanitizer with MinGW, use `Debug`) |
| anything else | `libutils.a` (optimized) | `libutils-op` (in `libutils`) | `mingw64-libutils-op` (in `mingw64-libutils`) |

A missing package stops the configuration with a message giving the package to install (same package names for RPM, DEB and Arch).

> [!IMPORTANT]
> `libutils.a` has no [observer](Observer#without-observers). C++ code linked to it without `utils::utils` needs `-D_NoObserver`.

> [!NOTE]
> Windows (MinGW-w64): the same CMake code works for both. Configure your project with a MinGW toolchain whose `CMAKE_FIND_ROOT_PATH` is the MinGW sysroot (`-DCMAKE_TOOLCHAIN_FILE=`: `cmake/toolchain/mingw-w64.cmake` of libutils, or `/usr/share/mingw/toolchain-mingw64.cmake` / `mingw64-cmake` on Fedora): `find_package` finds the `mingw64-libutils*` packages ([Installing](Installing#windows-cross-compilation)) or the install tree of a source build, and `utils::utils` also links `ws2_32`. Everything about Windows: [Windows (usage)](Windows-(usage)).

## Include
```c++
#define _Network        // only the needed sections (nothing defined = everything)
#include <utils/utils.hpp>

int main(void)
{
    std::cout << utils::version << std::endl; // "v5.0.0"
    return 0;
}
```

## Pages

| Page | Content |
| ---- | ------- |
| [Includes](Includes-(usage)) | How to only include some parts of the libutils or everything... |
| [Exception](Exception-(usage)) | Want to add new custom exception ? |
| [Warning](Warning-(usage)) | How to enable/disable warning individually or by groups |
| [C API](C-API-(usage)) | Call libutils from C: `utils.h`, the link, the error status, the handles, the strings, the callbacks |
| [Windows](Windows-(usage)) | Cross compilation for Windows (MinGW-w64): toolchain, packages, your project, tests |
