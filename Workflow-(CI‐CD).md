## Workflows
- The workflow `Dispatch (CI/CD)` runs on every push (branch `main` or tag `v*`, not for `*.md` / `*.txt` / `docs/` only changes) and decides what to trigger based on the ref/commit message
- The workflow `Lint (CI)` runs on every push of `main` (not with `[ignore]`): `shellcheck` on the shell scripts and the hook, `actionlint` on the workflows, `xstyle` on the whole repository (a `major` issue fails, `include/utils/algorithms` excluded like the hook); a tool that can't be installed is only a warning
- The workflow `Unit Tests - Libraries (CI)` builds the unit tests and executes them (`ctest`, in parallel): on Linux (`unit-tests` image: Debug, then the same tests with the AddressSanitizer) and on Windows (`build-unit-tests-windows` job, MinGW-w64 build run with `wine` in the `mingw64-unit-tests` image, a test that hangs on exit retried once)
- The workflow `Build - Packages (CI/CD)` builds the packages (`.rpm`/`.deb`), signs them and publishes them on the `gh-pages` package repository: the Linux ones in the `ci` image, the Windows ones (`mingw64-libutils*`) in a separate job `build-packages-windows` on the `mingw64-ci` image; the publication waits for both, a tag whose version is not `project(... VERSION)` is refused
- The workflow `Build - Libraries (CI)` only builds the libraries and checks that the 3 libraries exist (`libutils.a`, `libutils_debug.a`, `libutils_asan.a`), without producing or publishing packages
- The workflow `Release - GitHub (CD)` creates the GitHub release of a `v*` tag once its packages are published (a pre-release for a `-pre` tag): its notes are the section of the tag in `CHANGELOG.md` (`## [pre-release]` for a `-pre` tag without its own), the RPM / DEB / Arch packages are attached
- The workflow `Docs - Pages (CD)` copies the built documentation (`docs/` without the sources `docs/site/`) on `gh-pages` at each push of `main` changing `docs/`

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
- Pushing a tag with a suffix, matching `vx.x.x-<suffix>` (ex: `v3.0.1-pre`, `x` stands for the version number: `major`, `minor`, `fix`), which also creates a GitHub pre-release
- Or pushing a commit containing the string `[build]`, preferably in the description

> [!NOTE]
> Only the 5 last versions of each `-pre` package are kept in the package repository, every release is kept.

## Release (stable)
> Depends on `Unit Tests - Libraries (CI)` result

The release of the packages (channel `stable`) and the GitHub release can only be triggered by pushing a tag that matches exactly `vx.x.x` (ex: `v4.0.0`), equal to the `project(... VERSION)` of the `CMakeLists.txt`.

> [!IMPORTANT]
> The `## [vx.x.x] - <date>` section of the tag must exist in `CHANGELOG.md`: it is the text of the GitHub release (it can be rewritten afterwards with `gh release edit`).

## Publication
The packages are signed (GPG) and published on the `gh-pages` branch (`https://tsukini22.github.io/libutils`): `fedora/44/x86_64` (RPM, `createrepo_c`), `debian` (APT `stable main`) and `arch/x86_64` (pacman, `repo-add`: packages and database signed, the `-pre` packages pruned like the others). Two publications never run at the same time (queued), and a push refused because `gh-pages` moved meanwhile is rebased and retried (5 times).

## Downstream notification
> Depends on `Unit Tests - Libraries (CI)` and `Build - Packages (CI/CD)` results

In addition to building/publishing, `Dispatch (CI/CD)` notifies the `docker-image` repository (via `repository_dispatch`) after the packages are published:
- On every package build (release or pre-release)
- Or on a commit containing the string `[release]`, preferably in the description
