## Table of Contents
 - [Setup - Config `.json`](#setup---config-json)
 - [Setup - Script `.py`](#setup---script-py)
 - [Setup - Compilation `.cmake`](#setup---compilation-cmake)
 - [Usage](#usage)

> [!IMPORTANT]
> The exception code from the libutils will be treated has `internal` and your custom ones has`external`
>
> The external code that are a duplicate of internal will just point on the internal and will ignore there setup information

The exceptions are set using a `.json` and generated into a `.hpp` using a `.py` script that will be given

> [!NOTE]
> If you use the cpp_project_template ([here](https://github.com/TsukiNi22/cpp_project_template)) many things that will be seen under are already setup

## Setup - Config `.json`

### Emplacement
> [!NOTE]
> I use `cmake/config/exceptions/` to store the different `.json` but you can change it if you want, just remember to edit the `const.py` file with your custom path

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

Output result `std::cout << e.formated() std::endl`
```bash
[<type>] ...<file_paht:hyperlink>:<ligne> (<origin>) -> <message>
-------------------------------------------
<function_demangled> = <info>
-------------------------------------------
```

### Exemple - From libutils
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

### Files: [scripts.zip](https://github.com/user-attachments/files/31226509/scripts.zip)
```bash
> sha256sum scripts.zip 
84cc95c2d812bf3d3cea4e2c8959978141306870311404bc364313ff8131e703  scripts.zip
```

> [!NOTE]
> I use `cmake/config/scripts/` to store the different scripts but you can change it if you want, just remember to change the path used in the cmake with your custom path

## Setup - Compilation `.cmake`

## Usage