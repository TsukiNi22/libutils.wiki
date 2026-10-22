## Table of Contents
 - [Setup - Config `.json`](#setup---config-json)
 - [Setup - Script `.py`](#setup---script-py)
 - [Setup - Compilation `.cmake`](#setup---compilation-cmake)
 - [Usage](#usage)

> [!IMPORTANT]
> The exception code from the libutils will be treated as `internal` and your custom ones as `external`
>
> The external code that are a duplicate of internal will just point on the internal and will ignore there setup information

The exceptions are set in `.json` files and generated into a `.hpp` by a `.py` script (see [Exception](Exception) for the classes and the codes of the lib)

> [!NOTE]
> If you use the cpp_project_template ([here](https://github.com/TsukiNi22/cpp_project_template)) many things that will be seen under are already setup

> [!NOTE]
> You can also install the libutils locally [here](Installing#quick-setup---1-all) and recompile it with your own custom exception (they will appear as internal ones)

## Setup - Config `.json`

### Emplacement
> [!NOTE]
> I use `cmake/config/exceptions/` to store the different `.json` but you can change it if you want, just remember to edit the `const.py` file with your custom path and the path used in the cmake

By using the given script `.py` (next step) the `.json` that you will create could be anywhere recursively or multiple file while it's in the root path `cmake/config/exceptions/`

### Json Content
> [!CAUTION]
> The restriction allowed are: `None`, `Warning`, `Error`, `Fatal`
```json
{
    "errors": [
        {
            "code": "<code_name>", // used with utils::exception::ExternalCode::<code_name>
            "message": "<error_message>", // Returned by what()
            "info": "<sub_info>", // Return by info(), can be removed and will be equal to "[None]" by default
            "restrictions": ["<restriction1>", "<restriction2>", ...] // Restrict the <code_name> to certain type of error, can be removed and there will be no restriction
        }
    ]
}
```

Output result `std::cerr << e.formated() << std::endl`
```bash
[<type>] ...<file_path:hyperlink>:<ligne> (<origin>) -> <message>
-------------------------------------------
<function_demangled> = <info>
-------------------------------------------
```

### Example - From libutils
```json
{
    "errors": [
        {
            "code": "ExceptionCodeRestriction",
            "message": "Error during the setup of an exception",
            "info": "Restriction trigerred on a code & type combination",
            "restrictions": ["Fatal", "Error"]
        },
        {
            "code": "Exit",
            "message": "Exit",
            "info": "Exit",
            "restrictions": ["None"]
        },
        {
            "code": "Empty",
            "message": "Empty"
        }
    ]
}
```
```bash
[Error(fatal)] .../src/utils/exception/AException.cpp:39 (utils) -> Error during the setup of an exception
-------------------------------------------
void utils::exception::AException::subinit(void) = Restriction trigerred on a code & type combination
-------------------------------------------
```

## Setup - Script `.py`

### Files
The scripts are in the project template: [`cmake/scripts/`](https://github.com/TsukiNi22/cpp_project_template/tree/main/cmake/scripts), copy the folder in your project, or download only the useful files (`generate_exception_header.py`, `const.py`, `requirements.txt`) as an archive to extract at the root of the project: [scripts.zip](https://github.com/TsukiNi22/libutils/wiki/scripts.zip)
```bash
sha256sum scripts.zip
f969642ec52bb9bf0491ee215dae9b64f5e5775a574d87287fbd55146c4435b3  scripts.zip
```

| File | Role |
| ---- | ---- |
| `generate_exception_header.py` | Reads every `.json` of `cmake/config/exceptions/` (recursively) and writes `include/exception/generated_external_exception_header.hpp` |
| `const.py` | Paths (`CONFIG_EXCEPTION`, `GENERATED_EXCEPTION_HEADER`), the names of the generated sections (`ExternalCode`...) and the exception types |
| `requirements.txt` | Python packages to install before the generation (none needed for now: nothing is installed when the file has no requirement, nor when run as root) |
| `check_files.sh` | Optional, used by the `unregistered` CMake target to list the `src/*.cpp` missing from the `SRC` list |

The generator stops with an error (and no header) on:
- a `code` that isn't a C++ identifier, or that is `Undefined` (reserved)
- a `code` defined twice (in the same or in two `.json`)

A `restrictions` value other than `None`, `Warning`, `Error`, `Fatal` is reported and ignored.

> [!NOTE]
> I use `cmake/scripts/` to store the different scripts but you can change it if you want, just remember to change the path used in the cmake with your custom path

## Setup - Compilation `.cmake`

### Setup the execution of the script before the compilation
```cmake
file(GLOB_RECURSE EXCEPTION_CONFIG_FILES
    CONFIGURE_DEPENDS
    "${CMAKE_SOURCE_DIR}/cmake/config/exceptions/*.json"
)
set(GENERATED_EXCEPTION_HEADER
    "${CMAKE_SOURCE_DIR}/include/exception/generated_external_exception_header.hpp"
)
add_custom_command(
    OUTPUT ${GENERATED_EXCEPTION_HEADER}
    COMMAND ${Python3_EXECUTABLE} ${CMAKE_SOURCE_DIR}/cmake/scripts/generate_exception_header.py
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
    DEPENDS ${EXCEPTION_CONFIG_FILES} ${CMAKE_SOURCE_DIR}/cmake/scripts/generate_exception_header.py
    COMMENT "Generating exception header (config changed)"
    VERBATIM
)
add_custom_target(generated_external_exception_header ALL # ALL: also generated for a header-only project
    DEPENDS ${GENERATED_EXCEPTION_HEADER}
)

add_dependencies(${TARGET} generated_external_exception_header)
```

### Include directory needed by the libutils to find your custom exceptions
```cmake
target_include_directories(${TARGET} PRIVATE include/exception)
```

> PS: don't forget to link the libutils in your compilation ._. (`find_package(utils 4.0.0 REQUIRED)` + `target_link_libraries(${TARGET} PRIVATE utils::utils)`)

## Usage

After all this setup, you should be able to compile your project and use your own exception
> This example is based on the promise that you have set an `Exit` exception that allow the type `None`
```c++
throw utils::exception::NoneException(utils::exception::InternalCode::Exit); // internal example
throw utils::exception::NoneException(utils::exception::ExternalCode::Exit); // external example
```
In this case both will throw the same error due to duplicated code
