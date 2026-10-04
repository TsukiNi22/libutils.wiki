## Table of Contents
 - [CMake](#cmake)
 - [Include](#include)
 - [Pages](#pages)

## CMake
Once installed ([Installing](Installing)):
```cmake
find_package(utils 3.0.0 REQUIRED)                      # minimal version
target_link_libraries(${TARGET} PRIVATE utils::utils)   # includes, static lib & OpenSSL
```

The library linked follows the `CMAKE_BUILD_TYPE` of your project:

| Your build type | Library | Package needed |
| --------------- | ------- | -------------- |
| `Debug` | `libutils_debug.a` | `libutils-db` |
| `Asan` | `libutils_asan.a` (build your project with `-fsanitize=address` too) | `libutils-as` |
| anything else | `libutils.a` (optimized) | `libutils-op` (in `libutils`) |

A missing package stops the configuration with a message giving the package to install.

## Include
```c++
#define _Network        // only the needed sections (nothing defined = everything)
#include <utils/utils.hpp>

int main(void)
{
    std::cout << utils::version << std::endl; // "v3.0.0"
    return 0;
}
```

## Pages

| Page | Content |
| ---- | ------- |
| [Includes](Includes-(usage)) | How to only include some parts of the libutils or everything... |
| [Exception](Exception-(usage)) | Want to add new custom exception ? |
| [Warning](Warning-(usage)) | How to enable/disable warning individually or by groups |
