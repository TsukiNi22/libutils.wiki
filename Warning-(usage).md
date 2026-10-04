> [!NOTE]
> By default all the warnings are disabled, except the forced ones such as a missing header file or a fatal one.

> [!IMPORTANT]
> Every define below, unless specified, has a disable version: `NO_<define>`.

All the warnings can be enabled or disabled with the defines `_Warning` or `_NoWarning` (before the include, or for the whole project: `add_definitions(-D_NoWarning)`).

The defines of the specific warnings are built like this:
```bash
domain warning (group):        <domain_name>_WARNING
esoteric warning (individual): <thing_name>_<domain_name>_WARNING
warning disable:               NO_<warning>
```

### Domain Warning
| Name | Define | Domain |
| ---- | ------ | ------- |
| Deprecated | `DEPRECATED_WARNING` | Use of something deprecated (only with the attribute of the lib `_deprecated(info)`) |
| Backward compatibility | `BACKWARD_COMPATIBILITY_WARNING` | Use of a renamed / old API kept for compatibility (`_migration(x, y, z)`, `_legacy`, ex: the names renamed in `v3.0.0`) |
| Linker | `LINKER_WARNING` | Dependencies needed by the linker, such as `-lssl -lcrypto` for the encryption part |
| Usage | `USAGE_WARNING` | Things to use carefully (promises needed for custom things...) |

### Esoteric Warning
| Name | Domain | Define |
| ---- | ------ | ------ |
| Base64 Codec | Linker | `BASE64CODEC_LINKER_WARNING` |
| RSA Key | Linker | `RSAKEY_LINKER_WARNING` |
| AES Key | Linker | `AESKEY_LINKER_WARNING` |
| Fatal Exception | Usage | `FATALEXCEPTION_USAGE_WARNING` |
| 2etp Parser | Usage | `EETPPARSER_USAGE_WARNING` |

### Example
```c++
#define _Warning                            // everything
#define NO_BACKWARD_COMPATIBILITY_WARNING   // except the migration warnings
#include <utils/utils.hpp>
```
