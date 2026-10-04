> [!NOTE]
> Section `_Pool` (group `_Handling`) · Namespace `utils::pool` · Headers `utils/pool/`

Handling of groups of entities: a `Cluster` of objects of the same type, and the [Middleware](Middleware) chains.

## Table of Contents
 - [Overview](#overview)
 - [Cluster](#cluster)
 - [Example](#example)

## Overview

| Name | Header | Description |
| ---- | ------ | ----------- |
| `Cluster<T>` | `utils/pool/Cluster.hpp` | Group of objects of the same type, built, used and destroyed together |
| `Middlewares<T, U>` | `utils/pool/middleware/Middlewares.hpp` | Chains of functions called before / after an action (sub-section [Middleware](Middleware), `_Middleware`) |

## Cluster

| Method | Description |
| ------ | ----------- |
| `spawn(args...)` | Build one element from the arguments (`T` must be constructible from them) |
| `spawn(std::size_t n, args...)` | Build `n` elements, each one from a copy of the arguments |
| `apply(std::function<void(T&)> fn)` | Call `fn` on every element, in the creation order |
| `size()` | Number of elements |
| `kill()` | Destroy every element |
| `kill(std::size_t n)` | Destroy the `n` last elements, `ErrorException(OutOfBounds)` if `n > size()` |

> [!NOTE]
> A `Cluster` can be moved, not copied.

## Example
```cpp
#define _Pool
#include <utils/utils.hpp>

utils::pool::Cluster<std::string> cluster;
cluster.spawn(std::size_t{3}, "worker");      // 3 x "worker"
cluster.spawn("leader");                       // 1 more
cluster.apply([](std::string& name) {name += "!";});
cluster.kill(1);                               // removes "leader!"
```
