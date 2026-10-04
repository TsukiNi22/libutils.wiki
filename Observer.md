> [!NOTE]
> Section `_Observer` (from `_Security`, only a marker) · Namespace `utils::security::observer` · Headers `utils/security/observer/` (include them directly)

Most classes of the library inherit `Observer<"Name">`: each instance registers an id in a global handler, and the **memory leak notifier** reports the instances still alive when the program ends.

## Table of Contents
 - [Observers](#observers)
 - [Notifiers](#notifiers)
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
| `MemoryLeakNotifier` | At exit (or on `trigger()`), prints the classes still alive and their count |
| `instances::id_handler()` | Global `IdHandler<std::uint64_t>` of the observers |
| `instances::notifiers()` | Array of the notifiers (`[0]` = `MemoryLeakNotifier`) |

Output of a leak:
```bash
[WARNING] Memory leak detected (origin: <module>)
-- At least one instance wasn't properly closed --
  2 - ISocket
  1 - Client
```

## Example
```cpp
#include <utils/utils.hpp>
#include <utils/security/observer/Observer.hpp>

class Session: private utils::security::observer::Observer<"Session"> {};

int main(void)
{
    new Session(); // never deleted: reported at exit
    return 0;
}
```
