There is tow way to include the libutils
```c++
#include <utils.hpp>
#include <utils/utils.hpp>
```
> Both are the same on user side, `#include <utils.hpp>` is only a redirection with some change on how internal include work

## Defines
> Used to include only some part of the lib, by default: `everything`

### Global Define
| Define | Content |
| ------ | ------- |
| `_Utils` | Include everything (defined by default), defines: `_Handling`, `_Tools`, `_Attribute` |

### Group Defines
| Define | Content |
| ------ | ------- |
| `_Handling` | `_Exception`, `_Verbose`, `_Arguments`, `_Network` |
| `_Tools` | `_BLT`, `_Vector`, `_Concepts`, `_Middleware`, `_Manip`, `_Algorithms`, `_Cli`, `_Security` |

### Individual Defines
> _Hanlding

| Define | Content |
| ------ | ------- |
| `_Exception` | Custom exception with better output formatting and customization |
| `_Verbose` | Multiple macro to enable/disable with different level the verbosity |
| `_Arguments` | Handle `argv/argc` custom parsing and also settings/options storage (any type) |
| `_Network` | Allow an easy handling for Client/Server based on unix socket |

> _Tools

| Define | Content |
| ------ | ------- |
| `_BLT` |  |
| `_Vector` |  |
| `_Concepts` |  |
| `_Middleware` |  |
| `_Manip` |  |
| `_Algorithms` |  |
| `_Cli` |  |
| `_Security` |  |

> Individual

| Define | Content |
| ------ | ------- |
| `_Attribute` | Auto selection of attribute definition for `fallback`, `c++14`, `c++17` and `c++20`, such has: `[[likely]]`, `[[nodiscard]]`... |
| `_Socket` | Handle unix socket init/close/send... (sub define of `_Network`) |