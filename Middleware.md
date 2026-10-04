> [!NOTE]
> Section `_Middleware` (from `_Pool`) · Namespace `utils::pool` · Header `utils/pool/middleware/Middlewares.hpp`

A `Middlewares<T, U>` stores two chains of functions: the `before` ones, called with a `T`, and the `after` ones, called with a `U` (`void` = no argument). It is used by the [Cli](Cli) (`cliMiddlewares`, `inputMiddlewares`, `promptMiddlewares`...) to hook code around its actions.

## Table of Contents
 - [Types](#types)
 - [Methods](#methods)
 - [Example](#example)

## Types

| Type | `before` called with | `after` called with |
| ---- | -------------------- | ------------------- |
| `Middlewares<T, U>` | `T` | `U` |
| `Middlewares<T, void>` | `T` | nothing |
| `Middlewares<void, U>` | nothing | `U` |
| `Middlewares<void, void>` | nothing | nothing |

`utils::pool::Middleware<T>` is `std::function<void(T)>` (`std::function<void(void)>` for `void`).

## Methods

| Method | Description |
| ------ | ----------- |
| `addBefore(middleware)` / `addBefore(std::vector<...>)` | Append one or several functions to the `before` chain |
| `addAfter(middleware)` / `addAfter(std::vector<...>)` | Append one or several functions to the `after` chain |
| `callBefore(arg)` / `callAfter(arg)` | Call the chain in the adding order (no argument for `void`) |
| `clear()` | Remove every middleware |

> [!NOTE]
> The chains are called on a snapshot, without the internal lock: a middleware can add / remove middlewares, the change applies to the next call.

> [!WARNING]
> A middleware throwing a `std::exception` is reported as `ErrorException(MiddlewareCall)` with the original message as info.

## Example
```cpp
#define _Middleware
#include <utils/utils.hpp>

utils::pool::Middlewares<const std::string&, int> m;
m.addBefore([](const std::string& cmd) {std::cout << "> " << cmd << std::endl;});
m.addAfter([](int code) {std::cout << "exit code " << code << std::endl;});

m.callBefore("build");
m.callAfter(0);
```
