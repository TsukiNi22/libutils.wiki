> [!NOTE]
> Section `_Observer` (from `_Security`) · Namespace `utils::security::observer` · Headers `utils/security/observer/`

Most classes of the library inherit `Observer<"Name">`: each instance registers an id in a global handler, and the **memory leak notifier** reports the instances still alive when the program ends.

## Table of Contents
 - [Observers](#observers)
 - [Notifiers](#notifiers)
 - [Creation trace](#creation-trace)
 - [C API](#c-api)
 - [Example](#example)

## Observers

| Class | Description |
| ----- | ----------- |
| `Observer<"Name">` | Tracks the instances of a class (thread safe) |
| `UnsafeObserver<"Name">` | Same without lock |
| `AObserver<"Name", safe_mode>` / `IObserver` | Base classes |

Inherit it **privately**: `class Server: private utils::security::observer::Observer<"Server">`.

## Notifiers

| Name | Description |
| ---- | ----------- |
| `INotifier` / `ANotifier` | `link(id, instance)`, `unlink(id)`, `clear()`, `trigger()` |
| `MemoryLeakNotifier` | At exit (or on `trigger()`), prints every instance still alive (id and class) |
| `instances::id_handler()` | Global `IdHandler<std::uint64_t>` of the observers |
| `instances::notifiers()` | Array of the notifiers (`[0]` = `MemoryLeakNotifier`) |

Output of a leak:
```bash
[WARNING] Memory leak detected (origin: <module>)
-- At least one instance wasn't properly closed --
  2 - ISocket
  1 - Client
```

## Creation trace
The report can show where each leaked instance was created (Linux only). Off by default.

| Switch | Effect |
| ------ | ------ |
| `UTILS_OBSERVER_TRACE=1` | Any value but `0`, ignored by a setuid program |
| `trace::enable(true)` | For the instances created from now on |
| `trace::enable(false)` | Stops the capture, taken traces are still shown |

```bash
[WARNING] Memory leak detected (origin: ./leak)
-- At least one instance wasn't properly closed --
  1 - Session
      #1 Session::Session()             leak.cpp:5:7
      #2 openSession()                  leak.cpp:10:16
      #3 main                           leak.cpp:20:26
```

The place is a clickable link to the file.

| Name | Description |
| ---- | ----------- |
| `Trace` | Raw addresses of one creation (24 frames at most) |
| `trace::Frame` | `{function, place, file}` |
| `trace::Cache` | An address is translated once |
| `trace::enabled()`, `trace::enable(status)` | Read / change the switch |
| `trace::capture()` | Call stack of the caller |
| `trace::format(trace, cache)` | One line per frame, up to the `main` |

> [!IMPORTANT]
> `file:line:column` needs `-g` on your program and `llvm-symbolizer` in the `PATH`, else `module+0xoffset` without link.

> [!NOTE]
> A copy has its own trace, a moved instance keeps the one of its creation.

> [!WARNING]
> `ANotifier` holds the traces: rebuild a project that inherits it.

## C API
| C++ | C |
| --- | - |
| `Observer<"Name">` | `utils_observer_create(instance, safe_mode)` / `utils_observer_destroy(observer)` |
| `trigger()` | `utils_observer_trigger()` |
| `trace::enable` / `trace::enabled` | `utils_observer_trace_enable(status)` / `utils_observer_trace_enabled()` |

## Example
```cpp
#define _Observer
#include <utils/utils.hpp>

class Session: private utils::security::observer::Observer<"Session"> {};

int main(void)
{
    new Session(); // never deleted: reported at exit
    return 0;
}
```
