> [!NOTE]
> Section `_Encryption` (from `_Security`) · Namespace `utils::security::encryption` · Headers `utils/security/encryption/`

> [!IMPORTANT]
> Needs OpenSSL at the link (`-lssl -lcrypto`, given by `utils::utils` in CMake).

## Table of Contents
 - [Keys](#keys)
 - [AESKey](#aeskey)
 - [RSAKey](#rsakey)
 - [CommonRSAKey](#commonrsakey)
 - [Tools](#tools)

## Keys
Every key derives `IKey<T>` / `AKey<T>` (`T` = the key data):

| Method | Description |
| ------ | ----------- |
| `generate()` | Generate a new key |
| `set(data)` / `get()` | Set / get the key data |
| `encrypt(s)` / `decrypt(s)` | With the stored key |
| `encrypt(s, data)` / `decrypt(s, data)` | With a key given at the call (`data` can be updated, ex: the AES tag) |
| `generateRandomBytes(size = 32)` | Random bytes (OpenSSL `RAND_bytes`) |
| `hasGenerateOverload()`, `hasSetOverload()`, `hasGetOverload()` | What the key implements |

> [!WARNING]
> A method a key doesn't implement ends with `FatalException(UndefinedCall)` (ex: `AESKey::generate()`).

## AESKey
AES-256-GCM, the key is given at each call: `KeyAES{AES, iv, tag}`.

| Field | Size |
| ----- | ---- |
| `AES` | 32 bytes (`AES_KEY_SIZE`) |
| `iv` | at least 12 bytes (`AES_MIN_IV_SIZE`), **a new one for every message** |
| `tag` | 16 bytes (`AES_TAG_SIZE`), written by `encrypt`, checked by `decrypt` |

```cpp
#define _Encryption
#include <utils/utils.hpp>

utils::security::encryption::AESKey aes;
utils::security::encryption::KeyAES key{aes.generateRandomBytes(32), aes.generateRandomBytes(12), ""};
std::string cipher = aes.encrypt("secret", key);   // key.tag is set
std::string plain = aes.decrypt(cipher, key);      // "secret", Decryption error if modified
```

Wrong sizes throw `Encryption` / `Decryption`, data over 2 GiB `OutOfBounds`.

## RSAKey
RSA with OAEP padding, `KeyPair{priv, pub}` in PEM. Data of any size (encrypted block by block).

```cpp
utils::security::encryption::RSAKey rsa;
rsa.generate();
std::string cipher = rsa.encrypt("hello");          // with get().pub
std::string plain = rsa.decrypt(cipher);            // with get().priv
```

## CommonRSAKey
An `RSAKey` loaded from files shared by both sides (used by the EETP handshake, [SManip](SManip)): `loadCommon(path = "~/.ssh/common")` reads `<path>` (private) and `<path>.pub` (public).

## Tools

| Function | Description |
| -------- | ----------- |
| `key_to_string(std::vector<std::uint8_t>)` | Bytes to `std::string` (the `\0` are kept) |
| `string_to_key(std::string)` | `std::string` to bytes |

> [!NOTE]
> `keyToString` / `stringToKey` (renamed `key_to_string` / `string_to_key` in `v3.0.0`) were removed in `v4.0.0`.
