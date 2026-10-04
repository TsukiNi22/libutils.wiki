> [!NOTE]
> Section `_Math` (group `_Tools`) · Namespace `utils::math` · Headers `utils/math/`

Types and functions for 2D / 3D coordinates and angles, built on the [Vector](Vector) types.

## Table of Contents
 - [Types](#types)
 - [Sub-sections](#sub-sections)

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
