There is tow way to include the libutils
```c++
#include <utils.hpp>
#include <utils/utils.hpp>
```
> Both are the same on user side, `#include <utils.hpp>` is only a redirection with some change on how internal include work

## Defines
> Used to include only some part of the lib, by default: `everything`