> [!NOTE]
> Section `_Exception` (group `_Handling`) · Namespace `utils::exception` · Headers `utils/exception/`

Every error of the library is reported by an exception carrying a **type** (how grave it is) and a **code** (what happened), never by a return code.
To add your own codes, see [Exception (usage)](Exception-(usage)).

## Table of Contents
 - [Classes](#classes)
 - [Type](#type)
 - [Throw & catch](#throw--catch)
 - [Output](#output)
 - [Codes](#codes)
 - [C API](#c-api)

## Classes

| Class | Type | Description |
| ----- | ---- | ----------- |
| `IException` | - | Interface of every exception of the library (inherits `std::exception`) |
| `AException` | - | Common implementation: code, type, info, source location, formatted output |
| `NoneException` | `None` | Not an error, more like an exit (ex: `-h` handled by `ArgParser`) |
| `WarningException` | `Warning` | Something went wrong but the program can continue |
| `ErrorException` | `Error` | Error of the call |
| `CustomException` | given | Exception with the type given by the user (`Type` combination) |
| `FatalException` | `Fatal` | Prints the exception and **ends the program with `std::abort()` from its constructor** (no RAII cleanup) |

Every class has the constructors `(code)`, `(code, info)` for an `InternalCode` (library) or an `ExternalCode` (your project), the source location being taken automatically.

| Method (`IException`) | Return | Description |
| --------------------- | ------ | ----------- |
| `what()` | `const char*` | Message of the code (from the JSON config) |
| `info()` | `const char*` | Info given at the construction, the default one of the code, or `"[None]"` |
| `getCode()` | `InternalCode` | Code of the exception (an external code is converted) |
| `getType()` | `Type` | Type of the exception |
| `isNone()` / `isFatal()` | `bool` | Shortcut on the type |
| `loc()` | `const std::source_location&` | Where the exception was built |
| `formated()` | `std::string` | Full colored output (see [Output](#output)) |

## Type

`utils::exception::Type` is a bit set, combined with `|`, `&`, `^`, `~` (and the assignment versions):

| Type | Value |
| ---- | ----- |
| `None` | `0b0001` |
| `Fatal` | `0b0010` |
| `Error` | `0b0100` |
| `Warning` | `0b1000` |

> [!IMPORTANT]
> A code can restrict the types it is allowed with (column **Restrictions** of the [codes](#codes)).
> Building an exception with a forbidden type ends with a `FatalException(ExceptionCodeRestriction)`.

## Throw & catch
```cpp
#define _Exception
#include <utils/utils.hpp>

try {
    throw utils::exception::ErrorException(utils::exception::InternalCode::InvalidArgument, "the size must be > 0");
} catch (const utils::exception::IException& e) {
    if (e.getCode() == utils::exception::InternalCode::InvalidArgument)
        std::cerr << e.formated() << std::endl;
}

throw utils::exception::NoneException(utils::exception::InternalCode::Exit);                              // not an error
throw utils::exception::CustomException(utils::exception::Type::Error | utils::exception::Type::Warning, "info");
utils::exception::FatalException(utils::exception::InternalCode::Mmap, "shm");                              // prints & aborts
```

> [!TIP]
> Many functions of the library take a `failsafe` boolean: when it is `true`, the error is printed as a `WarningException` on `std::cerr` instead of being thrown.

## Output
`std::cerr << e.formated() << std::endl;`
```bash
[<type>] ...<file_path:hyperlink>:<line> (<origin>) -> <message>
-------------------------------------------
<function_demangled> = <info>
-------------------------------------------
```

## Codes
`utils::exception::InternalCode::<Code>`, generated at the build from `cmake/config/exceptions/**/*.json`.

### `global/call.json`

| Code | Message | Restrictions |
|---|---|---|
| `UndefinedCall` | This function is not defined and was left as-is | Fatal, Error |
| `UnauthorizedCall` | Can't allow the call to this function | Fatal, Error |
| `InvalidArgument` | Invalid argument given | Fatal, Error, Warning |
| `DoubleUse` | Try to use something that is in use | Fatal, Error, Warning |
| `DoubleFree` | Try to free something that was already free | Fatal, Error, Warning |

### `global/dull.json`

| Code | Message | Restrictions |
|---|---|---|
| `Exit` | Exit | None |
| `Empty` | Empty | - |

### `global/limits.json`

| Code | Message | Restrictions |
|---|---|---|
| `IdOverflow` | Can't distribute an id, type's limits are reach | Fatal, Error, Warning |
| `InvalidId` | Try to do thing with an invalid id | Fatal, Error, Warning |
| `UnknownId` | Try to do thing with an unknown id | Fatal, Error, Warning |
| `UnknownKey` | Try to do thing with an unknown key | Fatal, Error, Warning |
| `OutOfBounds` | Bounds have been oversteapaded | Fatal, Error, Warning |
| `BadCast` | Invalid cast between from a type to another | Fatal, Error, Warning |
| `UnknownCast` | Unknown cast type, can't proceed | Fatal, Error, Warning |
| `OutOfMemory` | No enought memory left to write the given byte(s) | Fatal, Error, Warning |

### `global/permission.json`

| Code | Message | Restrictions |
|---|---|---|
| `Override` | The override is desactivated | Fatal, Error, Warning |
| `Sudo` | This action require sudo permission | Fatal, Error, Warning |

### `global/status.json`

| Code | Message | Restrictions |
|---|---|---|
| `AlreadyRunning` | Can't start something that is already running | Fatal, Error, Warning |
| `NotRunning` | Can't execute the action with something that is not running | Fatal, Error, Warning |
| `Crashed` | Can't execute the action with something that is crashed | Fatal, Error, Warning |
| `Killed` | Can't start or restart a something that was killed/terminated | Fatal, Error, Warning |

### `global/syscall.json`

| Code | Message | Restrictions |
|---|---|---|
| `Dlopen` | Failed to load a dynamic library | Fatal, Error, Warning |
| `Dlsym` | Failed to load a function from a dynamic library | Fatal, Error, Warning |
| `Dlclose` | Failed to release a loaded dynamic library | Fatal, Error, Warning |
| `Pipe` | Fail during pipe init | Fatal, Error, Warning |
| `Dup` | Fail during dup init | Fatal, Error, Warning |
| `Fork` | Error during the fork of the process | Fatal, Error, Warning |
| `Waitpid` | Error during the wait for the given pid | Fatal, Error, Warning |
| `Kill` | Error during call to kill | Fatal, Error, Warning |
| `Poll` | Error during the poll call | Fatal, Error |
| `EPoll` | Error during the epoll call | Fatal, Error |
| `Accept` | Error during the accept call | Fatal, Error |
| `ShmOpen` | Error during the shm_open call | Fatal, Error |
| `Ftruncate` | Error during the ftruncate call | Fatal, Error |
| `Fstat` | Error during the fstat call | Fatal, Error |
| `Mmap` | Error during the mmap call | Fatal, Error |
| `Read` | Error during the read call | Fatal, Error |
| `Write` | Error during the write call | Fatal, Error |

### `utils/arguments.json`

| Code | Message | Restrictions |
|---|---|---|
| `ArgumentsNumber` | Invalid number of argument(s) given, use '-h' for more information | Fatal, Error, Warning |
| `OptionIngored` | Option ignored, can't determine it's ownership | Fatal, Error, Warning |
| `UnknownFlag` | Unknown flag | Fatal, Error, Warning |
| `NoCompliantUsage` | No compliant usage where found, use '-h' for more information | Fatal, Error, Warning |
| `ArgParserHook` | Error during an execution of hook | Fatal, Error |
| `OptionsNumber` | Invalid number of option(s) given, use '-h' for more information | Fatal, Error, Warning |
| `FlagOptionsNumber` | Invalid number of option(s) for the flag | Fatal, Error, Warning |
| `Option` | Invalid option, the parsing hook has failed | Fatal, Error, Warning |
| `FlagOption` | Invalid flag option, the parsing hook has failed | Fatal, Error, Warning |
| `FlagCombinaison` | Invalid flag combinaison | Fatal, Error, Warning |
| `DuplicatedFlag` | A flag was redefined, only the first will be used | Fatal, Error, Warning |

### `utils/cli.json`

| Code | Message | Restrictions |
|---|---|---|
| `CliTTY` | Can't start cli, not in a tty (enable the flag TTY to force usage) | Fatal, Error |
| `CliInternal` | Internal error from the cli | Fatal, Error |
| `CliHook` | Error during a hook call | Fatal, Error, Warning |
| `CliParser` | Error during the parsing | - |
| `CliExecution` | Error during the command execution | Fatal, Error |
| `CliUndefined` | An undefined error has append | Fatal, Error |

### `utils/encapsulation.json`

| Code | Message | Restrictions |
|---|---|---|
| `Process` | Error during process call | Fatal, Error, Warning |

### `utils/exception.json`

| Code | Message | Restrictions |
|---|---|---|
| `ExceptionCodeRestriction` | Error during the setup of an exception | Fatal, Error |

### `utils/manip.json`

| Code | Message | Restrictions |
|---|---|---|
| `ANSIMouseEvent` | Error during the read of the mouse event | Fatal, Error, Warning |
| `Codec` | Error during the encoding/decoding of the given string | Fatal, Error, Warning |
| `InvalidCodec` | The given codec is invalid and can't be used for the task | Fatal, Error |
| `Parser` | Error during the formating/parsing of the given string | Fatal, Error, Warning |

### `utils/network.json`

| Code | Message | Restrictions |
|---|---|---|
| `InvalidFd` | Invalid file descriptor was used | Fatal, Error, Warning |
| `UnknownFd` | Try to do thing with an unknown file descriptor | Fatal, Error, Warning |
| `SocketInit` | Error during the socket initialisation | Fatal, Error |
| `Socket` | Error during the socket execution | Fatal, Error |
| `SocketClosed` | Socket closed | None |
| `Communication` | Error during the communication process | Fatal, Error |
| `InvalidAction` | This action isn't allowed has this user | Fatal, Error, Warning |
| `Handshake` | Error during the handshake | Fatal, Error |

### `utils/pool.json`

| Code | Message | Restrictions |
|---|---|---|
| `MiddlewareCall` | Error during a middleware call | Fatal, Error, Warning |

### `utils/security.json`

| Code | Message | Restrictions |
|---|---|---|
| `SharedObject` | An object created with dynamic code that was free is still alive | Fatal, Error, Warning |
| `Encryption` | Error during encryption or call of related methods | Fatal, Error, Warning |
| `Decryption` | Error during decryption or call of related methods | Fatal, Error, Warning |

### `utils/system.json`

| Code | Message | Restrictions |
|---|---|---|
| `PromiseCanceled` | The promise was canceled | Fatal, Error, Warning |
| `Frozen` | Can't edit a frozen things | Fatal, Error, Warning |
| `ShouldBeFrozen` | Can only do this after freezing the object | Fatal, Error, Warning |
| `GpuUnavailable` | No gpu available for the requested mode | Fatal, Error, Warning |
| `GpuAllocation` | The gpu memory allocation failed | Fatal, Error, Warning |
| `GpuTransfer` | A transfer of the gpu memory failed | Fatal, Error, Warning |

### `utils/type.json`

| Code | Message | Restrictions |
|---|---|---|
| `VectorInvalidIndex` | Invalid index on a vector | Fatal, Error, Warning |
| `MatrixSingular` | Can't invert a singular matrix | Fatal, Error, Warning |

## C API
The C API never lets an exception cross the C boundary: each call is guarded, returns `UTILS_OK` / `UTILS_KO` (or `NULL` / `0`) and, on failure, fills the thread local **status** `utils_exception` (read like `errno`). The full guide is [Use libutils from C](https://tsukini22.github.io/libutils/docs/c-api.html).

| C++ | C |
|---|---|
| `catch (const IException& e)` | `if (ret != UTILS_OK)` then read `utils_exception` |
| `e.getType()` / `e.getCode()` | `utils_exception.type` / `utils_exception.code` (`C_API_OTHER_EXCEPTION_CODE` for a non-libutils exception) |
| `e.what()` / `e.info()` | `utils_exception.what` / `utils_exception.info` |
| `e.loc()` | `utils_exception.file`, `.line`, `.function`, `.module` |
| `e.formated()` | `utils_exception_format()` / `utils_exception_format_r(buf, size)` |
| `throw ErrorException(code, info)` in a callback | `return utils_fail(code, info);` |

`utils_exception.exception` is `true` when the **last** call failed; `origin` tells where the error comes from (`C_API_EXCEPTION_ORIGIN_INTERNAL`, `_EXTERNAL`, `_STD`, `_UNKNOWN`, `_C`).

```c
#define _Exception
#define _Verbose
#include <utils.h>
#include <stdio.h>

int main(void)
{
    if (utils_verbose_log(C_API_VERBOSE_BASIC, "%s", "hello") != UTILS_OK) {
        fprintf(stderr, "%s\n", utils_exception_format()); // same output as formated()
        return 1;
    }
    utils_fail(42, "set from C");                         // origin C_API_EXCEPTION_ORIGIN_C, returns UTILS_KO
    printf("%llu %s\n", (unsigned long long)utils_exception.code, utils_exception.info); // 42 set from C
    utils_exception_clear();
    return 0;
}
```

Every function of the C API of the section, read from its header: [C API](https://tsukini22.github.io/libutils/docs/exception.html#c-api).
