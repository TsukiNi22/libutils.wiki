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
| `_Exception` |  |
| `_Verbose` |  |
| `_Arguments` |  |
| `_Network` |  |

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
| `_Attribute` |  |