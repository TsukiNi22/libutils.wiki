> [!NOTE]
> Section `_Matrix` (from `_CustomType`) · Namespace `utils::type` · Headers `utils/type/matrix/`

Matrices of `x` rows and `y` columns of any type (`m(x, y)`), with the usual operations.

## Table of Contents
 - [Versions](#versions)
 - [Methods](#methods)
 - [Operators](#operators)
 - [Example](#example)

## Versions

| Class | Storage | Description |
| ----- | ------- | ----------- |
| `Matrix<T>` | `std::vector<std::vector<T>>` | **Checked**: every operation is constrained by a [concept](Concepts), the operations between 2 types return the common type, `invert` / `/` disabled for integers |
| `OMatrix<T>` | contiguous, row-major | **Optimized**: no concept and no tracking, the operations keep `T` (`invert` of an integer matrix truncates) |

## Methods

| Method | Description |
| ------ | ----------- |
| `Matrix(n)` / `Matrix(x, y)` | Square `n x n` / `x` rows, `y` columns, default values |
| `at(x, y)` / `operator()(x, y)` | Value (`OutOfBounds` out of the matrix) |
| `set(x, y, value)` | Set one value |
| `set(begin, end, x = 0, y = 0)` | Fill row by row from `(x, y)` |
| `row(n)`, `col(n)` | A row / column as `std::vector<T>` |
| `row()`, `col()`, `size()` | Number of rows / columns / both |
| `swap(a, b)`, `swapRow(a, b)`, `swapCol(a, b)` | Swap values / rows / columns |
| `transpose()` | Transpose in place |
| `det()`, `trace()` | Determinant / trace (square matrix) |
| `invert()` | Invert in place (`MatrixSingular` when the determinant is 0) |
| `clear()` | Reset every value |

## Operators
`+ -` (same size), `*` (matrix product, or scalar on both sides), `/` (`this * m^-1`, or scalar), the assignment versions, unary `-`, `== !=`, `<<` (stream).

> [!WARNING]
> Sizes that don't match throw `InvalidArgument`; `det`, `trace` and `invert` need a square matrix.

## Example
```cpp
#define _Matrix
#include <utils/utils.hpp>

utils::type::Matrix<double> m(2);
std::vector<double> values = {4, 7, 2, 6};
m.set(values.begin(), values.end());   // [[4, 7], [2, 6]]
std::cout << m.det() << std::endl;      // 10
utils::type::Matrix<double> inv = m;
inv.invert();
std::cout << m * inv << std::endl;      // identity
```
