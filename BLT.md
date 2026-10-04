> [!NOTE]
> Section `_BLT` (from `_CustomType`) · Namespace `utils::type` · Headers `utils/type/blt/`

`BidirectionalLookupTable<L, R>`: a map where each pair can be found from both sides (`table[left] -> right`, `table[right] -> left`). It is a [Freezable](Type#freezable): once frozen it can't be edited anymore.

## Table of Contents
 - [Methods](#methods)
 - [Same type](#same-type)
 - [Example](#example)

## Methods

| Method | Description |
| ------ | ----------- |
| `addElement(left, right)` | Add a pair (`Override` when one side already exists) |
| `setElement<force>(left, right)` | Same, `force = true` replaces the existing pairs of both sides |
| `operator[](left)` / `operator[](right)` | The other side of the pair (`UnknownKey` when missing) |
| `removeElement(side)` / `removeElements(sides)` | Remove the pairs (unknown key: warning on `std::cerr`) |
| `clear()` | Remove everything |
| `freeze()`, `isFrozen()` | From `Freezable`; editing a frozen table throws `Frozen` |

Custom hash / equality: `BidirectionalLookupTable<L, R, HashL, HashR, EqualL, EqualR>`.

## Same type
When both sides have the same type, use `BLT_TYPE(T)` (`BidirectionalLookupTable<BLT_TYPE(std::string)>`): an element is looked up on both sides with `operator[](element)`.

## Example
```cpp
#define _BLT
#include <utils/utils.hpp>

utils::type::BidirectionalLookupTable<int, std::string> codes;
codes.addElement(404, std::string("Not Found"));
codes.addElement(500, std::string("Internal Server Error"));
codes.freeze();
std::cout << codes[404] << " / " << codes[std::string("Not Found")] << std::endl; // Not Found / 404
```
