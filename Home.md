> [!WARNING]
> This documentation is only up to date as of `16/11/2026`, using files from version `v5.0.0` (not released yet) [23d2be3](https://github.com/TsukiNi22/libutils/commit/23d2be3).

> [!NOTE]
> The `libutils` is a C++20 utility library containing multiple tools for c++ projects, also callable from C (C11 / C23) through its [C API](C-API-(usage)) (see [here](https://github.com/TsukiNi22/cpp_project_template) for the c++ project template) built with Clang and CMake, and distributed via a self-hosted repository (supported: `.rpm`, `.deb`, Arch `.pkg.tar.zst`). It runs on Unix (Linux, BSD, macOS) and on Windows (cross compiled with MinGW-w64, distributed as the `mingw64-libutils*` packages, see [Windows (usage)](Windows-(usage))).

> [!TIP]
> Documentation site (EN / FR, searchable, with the C++ and C API of every section read from the headers) and interactive graph of the project: [tsukini22.github.io/libutils/docs](https://tsukini22.github.io/libutils/docs/).

## Wiki Pages

| Page | Content |
| ---- | ------- |
| [Installing](Installing) | Installation methods: prebuilt packages, repository setup, building from source |
| [Usage](Usage) | How to include and use libutils in your own project (C++ and [C](C-API-(usage))) |
| [Tools Preview](Tools-Preview) | Quick overview of all available tools and modules at a glance |
| [Sections](Sections) | Detailed overview of all available tools and modules |
| [Workflow (CI-CD)](Workflow-(CI‐CD)) | GitHub Actions pipeline, packaging and release process |

## Dependencies

> [!CAUTION]
> The MIT license of this project only applies to the code of `libutils` itself, not to its dependencies (see [THIRD_PARTY_NOTICES.md](https://github.com/TsukiNi22/libutils/blob/main/THIRD_PARTY_NOTICES.md)).
>
> The algorithms synced in `include/utils/algorithms/` are under **CC BY-NC-SA 4.0**: no commercial use without an agreement with the author.

| Name + Link | License | Status | Last Update |
| ----------- | ------- | ------ | ----------- |
| [c2dmp-hsm](https://github.com/TsukiNi22/c2dmp-hsm) | CC BY-NC-SA 4.0 | ![CD - Algorithm](https://github.com/TsukiNi22/c2dmp-hsm/actions/workflows/sync.yml/badge.svg) | ![](https://img.shields.io/github/last-commit/TsukiNi22/c2dmp-hsm) |
| [s.o.s](https://github.com/TsukiNi22/s.o.s) | CC BY-NC-SA 4.0 | ![CD - Algorithm](https://github.com/TsukiNi22/s.o.s/actions/workflows/sync.yml/badge.svg) | ![](https://img.shields.io/github/last-commit/TsukiNi22/s.o.s) |
| [OpenSSL](https://www.openssl.org) | Apache-2.0 | linked (system package) | — |

---
![License](https://img.shields.io/badge/Licence-MIT-brightgreen?style=for-the-badge&logo=github)
![Status](https://img.shields.io/badge/Status-Active-blue?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C%2B%2B20-orange?style=for-the-badge&logo=cplusplus)
