> [!NOTE]
> Section `_Security` (group `_Tools`) · Namespace `utils::security` · Headers `utils/security/`

| Page | Define | Namespace | Content |
| ---- | ------ | --------- | ------- |
| [Encryption](Encryption) | `_Encryption` | `utils::security::encryption` | `AESKey` (AES-256-GCM), `RSAKey` (RSA OAEP), `CommonRSAKey`, key tools |
| [Observer](Observer) | `_Observer` (include the headers directly) | `utils::security::observer` | Instance tracking and the memory leak report at exit |

## C API
| C++ | C |
|---|---|
| `AESKey` + `KeyAES` | `utils_aes_key_t*` + `utils_aes_data_t*` (`utils_aes_data_set_key` / `_set_iv`, the tag set by `utils_aes_key_encrypt`) |
| `RSAKey` / `CommonRSAKey` | `utils_rsa_key_t*`: `utils_rsa_key_create()` then `utils_rsa_key_generate`, or `utils_rsa_key_create_common(path)` (`NULL` = `~/.ssh/common`) |
| `encrypt` / `decrypt` | `utils_aes_key_encrypt(key, in, size, data, out)`, `utils_rsa_key_encrypt(key, in, size, out)`... into a `utils_string_t*` ([SManip](https://tsukini22.github.io/libutils/docs/smanip.html#in-c)) |
| `Observer<"Name">` | `utils_observer_t*`: `utils_observer_create(instance, safe_mode)`; an observer never destroyed is reported as a leak; `utils_observer_trigger()` reports now |

```c
#define _Encryption
#define _SManip
#include <utils.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    utils_aes_key_t* aes = utils_aes_key_create();
    utils_aes_data_t* data = utils_aes_data_create();
    utils_string_t* bytes = utils_string_create(NULL, 0);
    utils_string_t* cipher = utils_string_create(NULL, 0);
    utils_string_t* plain = utils_string_create(NULL, 0);
    int ret = 1;

    if (aes && data && bytes && cipher && plain
        && utils_aes_key_random_bytes(aes, 32, bytes) == UTILS_OK
        && utils_aes_data_set_key(data, utils_string_data(bytes), utils_string_size(bytes)) == UTILS_OK
        && utils_aes_key_random_bytes(aes, 12, bytes) == UTILS_OK
        && utils_aes_data_set_iv(data, utils_string_data(bytes), utils_string_size(bytes)) == UTILS_OK
        && utils_aes_key_encrypt(aes, "secret", strlen("secret"), data, cipher) == UTILS_OK  // the tag of data is set
        && utils_aes_key_decrypt(aes, utils_string_data(cipher), utils_string_size(cipher), data, plain) == UTILS_OK) {
        printf("%s\n", utils_string_data(plain)); // secret
        ret = 0;
    }
    utils_string_destroy(plain);
    utils_string_destroy(cipher);
    utils_string_destroy(bytes);
    utils_aes_data_destroy(data);
    utils_aes_key_destroy(aes);
    return ret;
}
```

Every function of the C API of the section, read from its header: [C API](https://tsukini22.github.io/libutils/docs/security.html#c-api).
