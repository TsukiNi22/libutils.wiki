> [!NOTE]
> Every section is enabled by a define placed before `#include <utils/utils.hpp>` (see [Includes (usage)](Includes-(usage))), everything is in the namespace `utils::`.

## Table of Contents
 - [Handling](#handling)
 - [Tools](#tools)
 - [Errors & conventions](#errors--conventions)

## Handling
> `_Handling`

| Section | Define | Namespace | Content |
| ------- | ------ | --------- | ------- |
| [Exception](Exception) | `_Exception` | `utils::exception` | Exceptions with a type and a code, formatted output, every code of the lib |
| [Verbose](Verbose) | `_Verbose` | `utils::verbose` | Global verbose level and macros |
| [Pool](Pool) | `_Pool` | `utils::pool` | `Cluster`, [Middleware](Middleware) chains |
| [Cli](Cli) | `_Cli` | `utils::cli` | Interactive command line |
| [Arguments](Arguments) | `_Arguments` | `utils::arguments` | `ArgParser`, `Settings` |
| [Network](Network) | `_Network` | `utils::network` | TCP `Server` / `Client`, [Socket](Socket) |

## Tools
> `_Tools`

| Section | Define | Namespace | Content |
| ------- | ------ | --------- | ------- |
| [Math](Math) | `_Math` | `utils::math` | Types, [Geometry](Geometry), [Trigo](Trigo) |
| [Concepts](Concepts) | `_Concepts` | `utils::concepts` | Operation and global concepts |
| [Encapsulation](Encapsulation) | `_Encapsulation` | `utils::encapsulation` | Pipe, Dup, Process, Poll, SharedObject, SharedMemory |
| [System](System) | `_System` | `utils::system` | IdHandler, Scheduler, LoadBalancer, HybridMemory |
| [Type](Type) | `_CustomType` | `utils::type` | [Vector](Vector), [Matrix](Matrix), [BLT](BLT), Freezable, Worker |
| [Manip](Manip) | `_Manip` | `utils::iomanip`, `utils::smanip` | [IOManip](IOManip), [SManip](SManip) |
| [Algorithms](Algorithms) | `_Algorithms` | `utils::algorithms` | c2dmp-hsm, s.o.s (CC BY-NC-SA 4.0) |
| [Security](Security) | `_Security` | `utils::security` | [Encryption](Encryption), [Observer](Observer) |
| [Platform](Platform) | `_Platform` | `utils::platform` | POSIX calls for Unix & Windows (`close`, `socket`, `epoll_*`, `dlopen`, `tcgetattr`...), platform macros |
| [Attribute](Attribute) | `_Attribute` | macros | Compiler attributes per c++ version |

## Errors & conventions
- Every error is an exception (`utils::exception::*Exception`) with a code listed in [Exception](Exception#codes); catch `const utils::exception::IException&`.
- Many methods take a `failsafe` boolean (print a warning instead of throwing) or a `safe_mode` boolean (lock, thread safe).
- The check hooks return `std::optional<std::string>`: `std::nullopt` = valid, a string = the error message.
- Most classes are movable but not copyable, and are tracked by an [Observer](Observer) (memory leak report at exit).
- Every section except `_Concepts` has a C API (`<utils.h>`, `utils_<section>_*` functions on opaque handles, errors in the thread local `utils_exception`), see [C API (usage)](C-API-(usage)).
- Every class has the same API on Unix and Windows (MinGW-w64): only a call without Windows equivalent raises a `FatalException` (`UndefinedCall`), see [Encapsulation](Encapsulation#process) and [Windows (usage)](Windows-(usage)).
