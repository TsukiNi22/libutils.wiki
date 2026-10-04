> [!NOTE]
> Section `_Vector` (from `_CustomType`) · Namespace `utils::type` · Headers `utils/type/vector/`

Vectors of 2 (`x`, `y`) or 3 (`x`, `y`, `z`) values of any type, with every operator.

## Table of Contents
 - [Versions](#versions)
 - [Methods](#methods)
 - [Operators](#operators)
 - [Example](#example)

## Versions

| Class | Description |
| ----- | ----------- |
| `Vector2<T>`, `Vector3<T>` | **Checked**: derive `IVector<T>` (instance tracking), every operation is constrained by a [concept](Concepts), the operations between 2 types return the common type (`Vector2<int> + Vector2<double>` -> `Vector2<double>`) |
| `OVector2<T>`, `OVector3<T>` | **Optimized**: plain struct, no tracking, the operations keep `T` (used by the [Math](Math) types) |

## Methods

| Method | Description |
| ------ | ----------- |
| `x`, `y` (, `z`) | Public members |
| `get(i)` / `operator[](i)` | Value by index (`VectorInvalidIndex` when out of range) |
| `min(v)`, `max(v)`, `clamp(min, max)` | Per component |
| `dot(v)` | Dot product |
| `cross(v)` | `Vector2`: scalar `x1 * y2 - y1 * x2`; `Vector3`: vector |
| `length()`, `lengthSquared()` | Norm (truncated for the integer types) |
| `normalize()` | Unit vector (a zero vector stays zero) |
| `sign()` | `-1`, `0` or `1` per component |

## Operators
`+ - * /` (with a vector or a scalar, on both sides), `+= -= *= /=`, `& | ^`, `++ --`, unary `-`, `== !=`, `< <= > >=` (all the components), `<<` (stream: `(x, y)`).

## Example
```cpp
#define _Vector
#include <utils/utils.hpp>

utils::type::Vector2<int> a(1, 2);
utils::type::Vector2<double> b = a + utils::type::Vector2<double>(0.5, 0.5); // (1.5, 2.5)
utils::type::Vector3<double> up = utils::type::Vector3<double>(1, 0, 0).cross(utils::type::Vector3<double>(0, 1, 0)); // (0, 0, 1)
std::cout << b << " " << b.length() << std::endl;
```
