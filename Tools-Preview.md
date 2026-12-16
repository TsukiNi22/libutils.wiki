## Table of Contents
 - [Algorithms](#algorithms)
 - [Arguments](#arguments)
 - [Attribute](#attribute)
 - [Cli](#cli)
 - [Concepts](#concepts)
 - [Encapsulation](#encapsulation)
 - [Exception](#exception)
 - [Manip](#manip)
 - [Math](#math)
 - [Network](#network)
 - [Platform](#platform)
 - [Pool](#pool)
 - [Security](#security)
 - [System](#system)
 - [Type](#type)
 - [Verbose](#verbose)

## Algorithms
| Name | Description |
| ---- | ----------- |
| [c2dmp-hsm](Algorithms#c2dmp-hsm) | Compare 2 strings and return their 'distance' |
| [s.o.s](Algorithms#sos) | Steganography tool to hide (secured) data into any type of signal |

## Arguments
| Name | Description |
| ---- | ----------- |
| [ArgParser](Arguments#argparser) | Handle custom parsing of `argv/argc` |
| [Settings](Arguments#settings) | Store different settings/options of any type, with conversions from strings |

## Attribute
| Name | Description |
| ---- | ----------- |
| [Attribute](Attribute) | Macros for the compiler attributes that depend dynamically on the c++ version |

## Cli
| Name | Description |
| ---- | ----------- |
| [Cli](Cli) | A customizable command line interface |
| [Flags](Cli#flags) | Multiple flags to enable/disable functionalities of the cli |

## Concepts
| Name | Description |
| ---- | ----------- |
| [Global](Concepts#global) | Different concepts with global use |
| [Operation](Concepts#operations) | Different concepts for the operators |

## Encapsulation
| Name | Description |
| ---- | ----------- |
| [Pipe / Dup](Encapsulation#pipe--dup) | RAII pipe and fd duplication |
| [Process](Encapsulation#process) | Spawn / wait / kill a process with pipes and dups |
| [Poll](Encapsulation#poll) | `epoll` encapsulation (emulated over `WSAPoll` on Windows) |
| [SharedObject](Encapsulation#sharedobject) | Load a `.so` / `.dll` and its functions |
| [SharedMemory](Encapsulation#sharedmemory) | Message passing between processes through a shared memory |

## Exception
| Name | Description |
| ---- | ----------- |
| [Define](Exception#codes) | Different codes & types used to init an exception |
| [IException](Exception#classes) | The global interface for the exceptions |
| [NoneException](Exception#classes) | An exception that should not be treated as an error, more like an exit |
| [WarningException](Exception#classes) | An exception that should be treated as a warning |
| [ErrorException](Exception#classes) | An exception that should be treated as an error |
| [CustomException](Exception#classes) | An exception without any default type |
| [FatalException](Exception#classes) | That exception ends with `std::abort` |

## Manip
> IOManip

| Name | Description |
| ---- | ----------- |
| [ANSI](IOManip) | Functions to edit or get information from the terminal (colors, styles, cursor, mouse) |

> SManip

| Name | Description |
| ---- | ----------- |
| [demangle](SManip#demangle) | Readable name of a symbol or of a type |
| [format](SManip#format) | Something like `std::format` but to insert the ANSI styles from `IOManip` |
| [Codec](SManip#codec) | Codecs used to encode/decode strings (Base64) |
| [Parser](SManip#parser) | Parsers used to format/parse strings (EETP protocol) |

## Math
| Name | Description |
| ---- | ----------- |
| [Types](Math#types) | Coordinates, angles, directions, `CFrame` |
| [Geometry](Geometry) | Point rotation and look vector |
| [Trigo](Trigo) | Degree / radian conversion |

## Network
| Name | Description |
| ---- | ----------- |
| [Client](Network#client) | Client side of a TCP connection |
| [Server](Network#server) | Server side of a TCP connection, many clients |
| [Socket](Socket) | Classes that open/close/send/receive on the sockets (sub-section) |

## Platform
| Name | Description |
| ---- | ----------- |
| [Detection](Platform#platform-detection) | `UTILS_UNIX`, `UTILS_WINDOWS`, `UTILS_PLATFORM` |
| [Calls](Platform#calls) | POSIX calls for Unix & Windows (`close`, `socket`, `epoll_*`, `dlopen`, `tcgetattr`...) |

## Pool
| Name | Description |
| ---- | ----------- |
| [Cluster](Pool#cluster) | Handle multiple objects of the same type like a cluster |
| [Middleware](Middleware) | Handle multiple middlewares as one (sub-section) |

## Security
| Name | Description |
| ---- | ----------- |
| [Encryption](Encryption) | Encrypt/Decrypt with RSA or AES (sub-section) |
| [Observer](Observer) | Instance tracking and report of abnormal behaviors like memory leaks using notifiers, with their creation trace (sub-section) |

## System
| Name | Description |
| ---- | ----------- |
| [IdHandler](System#idhandler) | Unique ids distribution |
| [Scheduler](System#scheduler) | Run a function after a delay |
| [LoadBalancer](System#loadbalancer) | Pool of workers, gives a free one |
| [HybridMemory](System#hybridmemory) | Typed memory on the GPU (CUDA, OpenCL, Vulkan) or in the RAM |

## Type
| Name | Description |
| ---- | ----------- |
| [Vector](Vector) | 2D/3D vectors (checked and optimized) |
| [Matrix](Matrix) | Matrices (checked and optimized) |
| [BLT](BLT) | A table where the key and the value are both a key and a value at the same time |
| [Freezable / Worker](Type) | Base classes for frozen objects and workers |

## Verbose
| Name | Description |
| ---- | ----------- |
| [Verbose](Verbose) | Macros and defines to handle the verbose level and display |
