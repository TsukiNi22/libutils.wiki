There are two ways to include the libutils:
```c++
#include <utils.hpp>
#include <utils/utils.hpp>
```
> Both are the same on the user side, `#include <utils.hpp>` is only a redirection (with a message when `utils/utils.hpp` can't be found).

> [!TIP]
> From C, the root header is `<utils.h>` (same as `<utils/utils.h>`) with the same defines: see [C API (usage)](C-API-(usage)).

> [!IMPORTANT]
> Always include the root header, never a libutils header one by one. The only exception: the [observers](Observer) (`<utils/security/observer/Observer.hpp>`...).

## Table of Contents
 - [Defines](#defines)
   - [Global define](#global-define)
   - [Group defines](#group-defines)
   - [Individual defines](#individual-defines)
 - [Rules](#rules)
 - [Version](#version)

## Defines
> Used to include only some parts of the lib, by default: `everything`

Define the sections right before the include:
```c++
#define _Network
#define _Cli
#include <utils/utils.hpp>
```

### Global define
| Define | Content |
| ------ | ------- |
| `_Utils` | Include everything (defined when no other define is set), defines: `_Handling`, `_Tools`, `_Attribute` |

### Group defines
| Define | Content |
| ------ | ------- |
| `_Handling` | `_Exception`, `_Verbose`, `_Pool`, `_Cli`, `_Arguments`, `_Network` |
| `_Tools` | `_Math`, `_Concepts`, `_Encapsulation`, `_System`, `_CustomType`, `_Manip`, `_Algorithms`, `_Security` |

### Individual defines
> `_Handling`

| Define | Content | Page |
| ------ | ------- | ---- |
| `_Exception` | Custom exceptions with a better output formatting and customization | [Exception](Exception) |
| `_Verbose` | Macros to enable/disable the verbosity with different levels | [Verbose](Verbose) |
| `_Pool` | Handling of groups/mass of entities like a cluster | [Pool](Pool) |
| `_Cli` | Fully customizable & automated command line interface (doesn't handle line wrapping) | [Cli](Cli) |
| `_Arguments` | Custom parsing of `argc/argv` and settings/options storage (any type) | [Arguments](Arguments) |
| `_Network` | Easy handling of a TCP client/server | [Network](Network) |

> `_Tools`

| Define | Content | Page |
| ------ | ------- | ---- |
| `_Math` | Types and functions to manipulate points/angles | [Math](Math) |
| `_Concepts` | Concepts for the operations and other things | [Concepts](Concepts) |
| `_Encapsulation` | Pipe, dup, process, poll, shared object (`.so` / `.dll`) and shared memory encapsulation | [Encapsulation](Encapsulation) |
| `_System` | Id handler, scheduler and load balancer | [System](System) |
| `_CustomType` | Vectors, matrices, bidirectional lookup table, freezable, worker | [Type](Type) |
| `_Manip` | Tools to manipulate the i/o or strings | [Manip](Manip) |
| `_Algorithms` | Algorithms such as `c2dmp-hsm` or `s.o.s` | [Algorithms](Algorithms) |
| `_Security` | Tools to encrypt/decrypt or secure the lib usage | [Security](Security) |
| `_Platform` | POSIX calls for Unix & Windows (same names & contract), platform macros | [Platform](Platform) |

> Individual

| Define | Content | From | Page |
| ------ | ------- | ---- | ---- |
| `_Attribute` | Auto selection of the attribute definitions for `fallback`, `c++14`, `c++17` and `c++20`, such as `[[likely]]`, `[[nodiscard]]`... | `_Utils` | [Attribute](Attribute) |
| `_Middleware` | Store and call multiple middlewares (hooks) | `_Pool` | [Middleware](Middleware) |
| `_Socket` | Socket init/close/send... | `_Network` | [Socket](Socket) |
| `_BLT` | Bidirectional lookup table | `_CustomType` | [BLT](BLT) |
| `_Vector` | 2D/3D vectors (x, y, z) | `_CustomType` | [Vector](Vector) |
| `_Matrix` | Matrices | `_CustomType` | [Matrix](Matrix) |
| `_Geometry` | Point/angle computing (2D/3D) | `_Math` | [Geometry](Geometry) |
| `_Trigo` | Degree/radian conversion | `_Math` | [Trigo](Trigo) |
| `_IOManip` | Tools to manipulate the i/o (ANSI) | `_Manip` | [IOManip](IOManip) |
| `_SManip` | Tools to manipulate strings (format, codec, parser) | `_Manip` | [SManip](SManip) |
| `_C2DMP` | Algorithm giving the `distance` between 2 strings | `_Algorithms` | [Algorithms](Algorithms#c2dmp-hsm) |
| `_SOS` | Algorithm used to hide data into any type of signal | `_Algorithms` | [Algorithms](Algorithms#sos) |
| `_Encryption` | Tools such as RSA or AES to encrypt or decrypt data | `_Security` | [Encryption](Encryption) |
| `_Observer` | Only a marker: the observers need a direct include | `_Security` | [Observer](Observer) |

## Rules
> [!WARNING]
> `utils.hpp` has no global include guard and the defines stay set for the rest of the file: always put the defines **before every** include of `utils.hpp` (in a `.hpp` as in a `.cpp`). A bare include after a partial one only gets the sections already defined.

> [!NOTE]
> The warnings of the lib are handled with defines too, see [Warning (usage)](Warning-(usage)).

## Version
`utils::version` (`"vX.Y.Z"`) and the macro `__LIBUTILS_VERSION__` give the installed version (`"[unknown]"` when `utils/version.hpp` is missing); in C, `utils_version` and `__LIBUTILS_VERSION__` from `utils/version.h`.
