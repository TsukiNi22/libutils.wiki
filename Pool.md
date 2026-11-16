> [!NOTE]
> Section `_Pool` (group `_Handling`) · Namespace `utils::pool` · Headers `utils/pool/`

Handling of groups of entities: a `Cluster` of objects of the same type, and the [Middleware](Middleware) chains.

## Table of Contents
 - [Overview](#overview)
 - [Cluster](#cluster)
 - [Example](#example)
 - [C API](#c-api)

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

## C API
A template becomes one set of functions per fixed type (`<name>` = `i8` ... `u64`, `size`, `f32`, `f64`, `f128`, see [the fixed types](https://tsukini22.github.io/libutils/docs/c-api-design.html#fixed-types)), plus a generic version in bytes (data + size).

| C++ | C |
|---|---|
| `Cluster<T>` (numeric `T`) | `utils_cluster_<name>_t*`: `utils_cluster_<name>_create`, `_spawn(cluster, n, value)`, `_apply(cluster, fn, data)`, `_kill`, `_kill_n`, `_size` |
| `Cluster` of any data | `utils_cluster_t*` (bytes: `utils_cluster_spawn(cluster, n, &value, sizeof(value))`) |
| `Middlewares<void, void>` | `utils_middlewares_t*` |
| `Middlewares<T, T>` (`T` a fixed type or `str`) | `utils_middlewares_<name>_t*` |
| `Middlewares` of any data | `utils_middlewares_bytes_t*` |

The callbacks return `UTILS_OK`, or `UTILS_KO` / `utils_fail(code, info)` to stop the chain: the call then fails with `MiddlewareCall` and the info of the callback. Middlewares with a different type before and after are not generated.

```c
#define _Pool
#include <utils.h>
#include <stdio.h>

static int twice(int32_t* element, void* data)
{
    (void)data;
    *element *= 2;
    return UTILS_OK;
}

static int log_before(const char* cmd, void* data)
{
    (void)data;
    printf("> %s\n", cmd);
    return UTILS_OK;
}

int main(void)
{
    utils_cluster_i32_t* cluster = utils_cluster_i32_create();
    utils_middlewares_str_t* m = utils_middlewares_str_create();

    if (!cluster || !m)
        return 1;
    utils_cluster_i32_spawn(cluster, 3, 21);            // 3 x 21
    utils_cluster_i32_apply(cluster, twice, NULL);      // 3 x 42
    utils_middlewares_str_add_before(m, log_before, NULL);
    utils_middlewares_str_call_before(m, "build");      // "> build"
    printf("%zu elements\n", utils_cluster_i32_size(cluster));
    utils_middlewares_str_destroy(m);
    utils_cluster_i32_destroy(cluster);
    return 0;
}
```

Every function of the C API of the section, read from its header: [C API](https://tsukini22.github.io/libutils/docs/pool.html#c-api).
