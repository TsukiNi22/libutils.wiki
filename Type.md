> [!NOTE]
> Section `_CustomType` (group `_Tools`) · Namespace `utils::type` · Headers `utils/type/`

Custom types used by the library and usable by your project.

## Table of Contents
 - [Overview](#overview)
 - [Freezable](#freezable)
 - [Worker](#worker)
 - [C API](#c-api)

## Overview

| Page | Define | Content |
| ---- | ------ | ------- |
| [Vector](Vector) | `_Vector` | `Vector2<T>`, `Vector3<T>` (checked) and `OVector2<T>`, `OVector3<T>` (optimized) |
| [Matrix](Matrix) | `_Matrix` | `Matrix<T>` (checked) and `OMatrix<T>` (optimized) |
| [BLT](BLT) | `_BLT` | `BidirectionalLookupTable<L, R>` |
| - | `_CustomType` | `Freezable`, `Worker` (below) |

## Freezable
Base class of an object that can be locked against edition (used by `BidirectionalLookupTable`).

| Method | Description |
| ------ | ----------- |
| `Freezable(frozen = false)` | Initial state |
| `freeze()` / `isFrozen()` | Freeze for good / state |
| `requireUnfrozen()` | Throw `Frozen` when frozen (call it at the start of an edition method) |
| `requireFrozen()` | Throw `ShouldBeFrozen` when not frozen |

## Worker
Base class of the workers of a `LoadBalancer` ([System](System)).

| Method | Description |
| ------ | ----------- |
| `setWorkingStatus(bool)` | Mark the worker working / free (give it back to the balancer with `false`) |
| `isWorking()` | State |
| `getStopedWorkingTimestamp()` | When it became free (used by the lifespan of the balancer) |

## C API
Each template is generated for the [fixed types](https://tsukini22.github.io/libutils/docs/c-api-design.html#fixed-types) (`<name>` = `i8` ... `u64`, `size`, `f32`, `f64`, `f128`).

| C++ | C |
|---|---|
| `OVector2<T>` / `OVector3<T>` | `utils_vector2_<name>_t` / `utils_vector3_<name>_t` **by value** (`{x, y}` / `{x, y, z}`): `utils_vector2_<name>_add(a, b)`, `_dot`, `_cross`, `_length`, `_normalize`... (`_and` / `_or` / `_xor` for the integers) |
| `OMatrix<T>` | handle `utils_matrix_<name>_t*`: each operation exists 3 times, `utils_matrix_<name>_add(a, b)` (a new handle), `_add_r(a, b, out)` (in a given handle), `_add_assign(a, b)` (in place); `_div` / `_invert` for the floating points |
| `BidirectionalLookupTable` | `utils_blt_str_str_t*`, `utils_blt_size_size_t*`, `utils_blt_i64_i64_t*` (one type), `utils_blt_str_<name>_t*` / `utils_blt_<name>_str_t*` (string ↔ integer), `utils_blt_t*` (bytes) |
| `Freezable` / `Worker` of any handle | `utils_freezable_*(handle)`, `utils_worker_*(handle)` (an error when the handle has no such base) |

```c
#define _Vector
#define _Matrix
#define _BLT
#include <utils.h>
#include <stdio.h>

int main(void)
{
    utils_vector3_f64_t up = utils_vector3_f64_cross((utils_vector3_f64_t){1, 0, 0}, (utils_vector3_f64_t){0, 1, 0}); // (0, 0, 1)
    utils_matrix_f64_t* m = utils_matrix_f64_create(2, 2);
    utils_matrix_f64_t* inv = NULL;
    utils_blt_i32_str_t* codes = utils_blt_i32_str_create();
    double values[] = {4, 7, 2, 6};
    const char* text = NULL;

    if (!m || !codes)
        return 1;
    utils_matrix_f64_set_values(m, values, 4, 0, 0);          // [[4, 7], [2, 6]]
    inv = utils_matrix_f64_invert(m);                         // a new handle
    utils_blt_i32_str_add(codes, 404, "Not Found");
    utils_freezable_freeze(codes);                            // Freezable of any handle
    utils_blt_i32_str_get_right(codes, 404, &text);
    printf("(%g, %g, %g) %s frozen: %d\n", up.x, up.y, up.z, text, utils_freezable_is_frozen(codes));
    utils_matrix_f64_destroy(inv);
    utils_matrix_f64_destroy(m);
    utils_blt_i32_str_destroy(codes);
    return 0;
}
```

Every function of the C API of the section, read from its header: [C API](https://tsukini22.github.io/libutils/docs/type.html#c-api).
