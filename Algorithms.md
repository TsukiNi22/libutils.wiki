> [!NOTE]
> Section `_Algorithms` (group `_Tools`) · Namespaces `utils::algorithms::c2dmp`, `utils::algorithms::sos` · Headers `utils/algorithms/`

> [!CAUTION]
> These algorithms are synced from [c2dmp-hsm](https://github.com/TsukiNi22/c2dmp-hsm) and [s.o.s](https://github.com/TsukiNi22/s.o.s) and are under **CC BY-NC-SA 4.0** (not the MIT license of libutils): no commercial use without an agreement with the author ([LICENSE.md](https://github.com/TsukiNi22/libutils/blob/main/include/utils/algorithms/LICENSE.md)).

## Table of Contents
 - [c2dmp-hsm](#c2dmp-hsm)
 - [s.o.s](#sos)

## c2dmp-hsm
`_C2DMP` · Distance between two words: the smaller, the closer. Case and Latin-1 accent insensitive, linear time and constant memory. Used for the hints of the [Cli](Cli).

```cpp
template<std::uint_fast8_t prefixDepthSearch = 3, typename UIntT = std::uint_fast8_t, bool full = false>
float c2dmp(std::string_view a, std::string_view b);
```

| Parameter | Description |
| --------- | ----------- |
| `prefixDepthSearch` | Depth of the common prefix search |
| `UIntT` | Counter type (`std::uint_fast8_t` up to 255 characters, bigger types for longer strings) |
| `full` | `true`: count the misplaced characters of the whole `a` (`c2dmp_foptimized`), else `c2dmp_optimized` |

Variants: `c2dmp_optimized`, `c2dmp_foptimized`, `c2dmp_simplified`, `c2dmp_fsimplified`.

```cpp
#define _C2DMP
#include <utils/utils.hpp>

std::vector<std::string> commands = {"help", "exit", "history"};
std::string typed = "exot";
std::string closest = *std::min_element(commands.begin(), commands.end(), [&](const std::string& a, const std::string& b) {
    return utils::algorithms::c2dmp::c2dmp(typed, a) < utils::algorithms::c2dmp::c2dmp(typed, b);
}); // "exit"
```

## s.o.s
`_SOS` · **S**teganography **O**ptimized and **S**ecurized: hides a payload inside a signal (ex: the samples of an audio file) with an imperceptible change, optionally keyed.

| Function | Description |
| -------- | ----------- |
| `sos_embed<options, magic>(carrier, payload)` / `(carrier, payload, key)` | Hide `payload` in `carrier` (edited in place) |
| `sos_extract<magic>(carrier)` / `(carrier, key)` | Get the payload back |
| `tools::to_bytes<ByteT>(range)` / `tools::bytes_to<Range>(bytes)` | Convert a string / range to the sample type (`Byte` = `std::uint16_t` by default) and back (the result can end with padding) |

| Option | Effect |
| ------ | ------ |
| `Option::None` | No noise, only the samples used to hide the data change |
| `Option::Noise` | Noise generated on every sample before hiding the data |
| `Option::GlobalNoise` | Noise generated only on the samples within the accepted amplitude (the ones that can hold data) |

> [!WARNING]
> The payload can use at most 7.5 % of the signal and the carrier needs enough valid samples: otherwise `std::out_of_range`; extracting a carrier without hidden message throws `std::invalid_argument` (the algorithms keep the standard exceptions of their repository).

```cpp
#define _SOS
#include <utils/utils.hpp>

std::vector<std::uint16_t> carrier = /* 16 bits samples */;
std::vector<std::uint16_t> payload = utils::algorithms::sos::tools::to_bytes<std::uint16_t>(std::string("secret"));
utils::algorithms::sos::sos_embed(carrier, payload, key);
std::string message = utils::algorithms::sos::tools::bytes_to<std::string>(utils::algorithms::sos::sos_extract(carrier, key));
```
