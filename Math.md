> [!NOTE]
> Section `_Math` (group `_Tools`) · Namespace `utils::math` · Headers `utils/math/`

Types and functions for 2D / 3D coordinates and angles, built on the [Vector](Vector) types.

## Table of Contents
 - [Types](#types)
 - [Sub-sections](#sub-sections)
 - [C API](#c-api)

## Types
`utils/math/MathType.hpp`:

| Type | Definition |
| ---- | ---------- |
| `Type` / `UType` | `double` / `std::uint64_t`, used for every coordinate and angle |
| `Coord2D` (`V2Type`), `UCoord2D` (`V2UType`) | `OVector2<Type>`, `OVector2<UType>` |
| `Coord` (`V3Type`), `UCoord` (`V3UType`) | `OVector3<Type>`, `OVector3<UType>` |
| `Angle` | `Type`, in degrees by default |
| `Direction` | `OVector3<Angle>` (orientation or normalized direction) |
| `Chunk` | `OVector3<std::int32_t>`, for spatial partitioning |
| `CFrame` | `{Coord position, Direction orientation (deg), Direction look (normalized)}` |

## Sub-sections

| Page | Define | Content |
| ---- | ------ | ------- |
| [Geometry](Geometry) | `_Geometry` | Point rotation 2D / 3D, look vector |
| [Trigo](Trigo) | `_Trigo` | Degree / radian conversion |

## C API
The math types are plain C structures passed by value (`utils_math_type_t` = `double`).

| C++ | C |
|---|---|
| `Coord2D` / `UCoord2D` | `utils_math_coord2d_t` / `utils_math_ucoord2d_t` `{x, y}` |
| `Coord` / `UCoord` / `Direction` | `utils_math_coord_t` / `utils_math_ucoord_t` / `utils_math_direction_t` `{x, y, z}` |
| `Chunk`, `CFrame` | `utils_math_chunk_t`, `utils_math_cframe_t {position, orientation, look}` |
| `rotate_point_2D` / `rotate_point_3D` / `to_look` | `utils_math_rotate_point_2d` / `utils_math_rotate_point_3d` / `utils_math_to_look` |
| `deg_to_rad` / `rad_to_deg` | `utils_math_deg_to_rad` / `utils_math_rad_to_deg` |

```c
#define _Geometry
#define _Trigo
#include <utils.h>
#include <stdio.h>

int main(void)
{
    utils_math_coord2d_t origin = {0, 0};
    utils_math_coord2d_t point = {1, 0};
    utils_math_coord2d_t p = utils_math_rotate_point_2d(origin, point, 90, false);    // ~(0, 1)
    utils_math_direction_t look = utils_math_to_look((utils_math_direction_t){0, 90, 0}); // ~(1, 0, 0)

    printf("(%.2f, %.2f) (%.2f, %.2f, %.2f) %f\n", p.x, p.y, look.x, look.y, look.z, utils_math_deg_to_rad(180));
    return 0;
}
```

Every function of the C API of the section, read from its header: [C API](https://tsukini22.github.io/libutils/docs/math.html#c-api).
