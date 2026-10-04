> [!NOTE]
> Section `_Verbose` (group `_Handling`) · Namespace `utils::verbose` · Header `utils/verbose/Verbose.hpp`

A global verbose level and macros that only print when the level is high enough. Every output is done under one recursive lock (`utils::verbose::output_lock`), so the lines of several threads never mix.

## Table of Contents
 - [Levels](#levels)
 - [Macros](#macros)
 - [Example](#example)

## Levels

`utils::verbose::verbose` is a `std::atomic<utils::verbose::Verbose>` (default `Basic`), it can be changed while other threads log.

| Level | Value | Displayed |
| ----- | ----- | --------- |
| `None` | 0 | nothing |
| `Basic` | 1 | `onBasicVerbose` |
| `Advanced` | 2 | `onBasicVerbose`, `onAdvancedVerbose` |
| `Debug` | 3 | everything, `onDebugVerbose` lines are prefixed by `debug: ` |

## Macros

| Macro | Description |
| ----- | ----------- |
| `set_verbose(level)` | Set the global level (`set_verbose(Debug)`) |
| `onBasicVerbose(info)` / `onAdvancedVerbose(info)` / `onDebugVerbose(info)` | Print `info` on `std::cout` (stream expression: `"x = " << x`) |
| `onVerbose(level, info)` | Same with a level given at runtime |
| `onBasicVerboseC(output, info)` ... `onVerboseC(output, level, info)` | Same on another stream (`std::cerr`, a file...) |
| `onBasicVerboseFn(code)` ... `onVerboseFn(level, code)` | Run a block of code under the output lock when the level is reached |
| `LOCK_OUTPUT` | Lock the output for the current scope (raw writes mixed with the verbose ones) |
| `utils::verbose::locked(fn)` | Run `fn` with the output locked (used by every macro) |

> [!NOTE]
> The lock is recursive: a verbose macro can be called inside a `*Fn` block.

## Example
```cpp
#define _Verbose
#include <utils/utils.hpp>

int main(void)
{
    set_verbose(Advanced);
    onBasicVerbose("Starting " << 3 << " workers...");
    onDebugVerbose("never displayed (level Advanced)");
    onAdvancedVerboseC(std::cerr, "on the error output");
    onBasicVerboseFn(
        for (int i = 0; i < 3; ++i)
            std::cout << i << std::endl;
    );
    return 0;
}
```
