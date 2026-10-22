## Workflows
- The workflow `Dispatch (CI/CD)` runs on every push (branch `main` or tag `v*`, not for `*.md` / `*.txt` only changes) and decides what to trigger based on the ref/commit message
- The workflow `Unit Tests - Libraries (CI)` builds the unit tests and executes them (`ctest`, in parallel): on Linux (`unit-tests` image) and on Windows (`build-unit-tests-windows` job, MinGW-w64 build run with `wine` in the `mingw64-unit-tests` image)
- The workflow `Build - Packages (CI/CD)` builds the packages (`.rpm`/`.deb`), signs them and publishes them on the `gh-pages` package repository: the Linux ones in the `ci` image, the Windows ones (`mingw64-libutils*`) in a separate job `build-packages-windows` on the `mingw64-ci` image; the publication waits for both
- The workflow `Build - Libraries (CI)` only builds the libraries and checks that the 3 libraries exist (`libutils.a`, `libutils_debug.a`, `libutils_asan.a`), without producing or publishing packages

> [!IMPORTANT]
> Any dispatch to the `Build` workflows depends on the result of `Unit Tests - Libraries (CI)`. If any unit test fails, the pipeline is discontinued. The `Dispatch (CI/CD)` waits for the triggered workflows and fails with them.

> [!NOTE]
> Only when `Dispatch (CI/CD)` decides **not** to build packages, the `Build - Libraries (CI)` workflow runs instead, to validate that the code still compiles

> [!TIP]
> A commit containing the string `[ignore]` (preferably in the description) skips the whole CI.

## Pre-commit hook
`.githooks/pre-commit` runs `xstyle` on the staged lines at each `git commit` (locally, never on GitHub): a `minor` or worse issue refuses the commit, `negligible` ones are listed. Enable it once per clone with `git config core.hooksPath .githooks`, skip it once with `git commit --no-verify` (or `XSTYLE_HOOK=0`). Without `xstyle` installed it only warns.

## Pre-Release (unstable)
> Depends on `Unit Tests - Libraries (CI)` result

The pre-release of the packages (`<package_name>-pre`) can be triggered by 2 events:
- Pushing a tag with a suffix, matching `vx.x.x-<suffix>` (ex: `v3.0.1-pre`, `x` stands for the version number: `major`, `minor`, `fix`)
- Or pushing a commit containing the string `[build]`, preferably in the description

> [!NOTE]
> Only the 5 last versions of each `-pre` package are kept in the package repository, every release is kept.

## Release (stable)
> Depends on `Unit Tests - Libraries (CI)` result

The release of the packages (channel `stable`) can only be triggered by pushing a tag that matches exactly `vx.x.x` (ex: `v4.0.0`)

## Publication
The packages are signed (GPG) and published on the `gh-pages` branch (`https://tsukini22.github.io/libutils`): `fedora/44/x86_64` (RPM, `createrepo_c`), `debian` (APT `stable main`) and `arch/x86_64` (pacman, `repo-add`: packages and database signed, the `-pre` packages pruned like the others). Two publications never run at the same time (queued).

## Downstream notification
> Depends on `Build - Packages (CI/CD)` result

In addition to building/publishing, `Dispatch (CI/CD)` notifies the `docker-image` repository (via `repository_dispatch`) after the packages are published:
- On every package build (release or pre-release)
- Or on a commit containing the string `[release]`, preferably in the description
