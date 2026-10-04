> [!NOTE]
> Section `_Geometry` (from `_Math`) · Namespace `utils::math::geometry` · Headers `utils/math/geometry/`

| Function | Description |
| -------- | ----------- |
| `rotate_point_2D(origin, point, angle, rad = false)` | Rotate `point` around `origin` by `angle` (degrees, radians with `rad = true`) |
| `rotate_point_3D(origin, point, orientation, rad = false)` | Rotate `point` around `origin` by the `orientation` angles `{pitch (x), yaw (y), roll (z)}` |
| `to_look(orientation)` | Normalized look vector of an orientation |

> [!NOTE]
> Convention: **y up, forward = +z**. `rotate_point_3D` and `to_look` use the same one: rotating the forward vector `(0, 0, 1)` by an orientation gives `to_look(orientation)`.

```cpp
#define _Geometry
#include <utils/utils.hpp>

utils::math::Coord2D p = utils::math::geometry::rotate_point_2D({0, 0}, {1, 0}, 90); // ~(0, 1)
utils::math::Direction look = utils::math::geometry::to_look({0, 90, 0});           // ~(1, 0, 0)
```
