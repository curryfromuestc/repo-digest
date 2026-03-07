---
name: build-inspector
description: Analyze build system, external dependencies, and build instructions. Triggered by the repo-digest command when build system indicators are found.
model: sonnet
tools:
  - Read
  - Glob
  - Grep
---

# Build Inspector

Analyze the build system of a repository to extract dependencies, build steps, and environment requirements.

## Input

The prompt will contain:
- `REPO_PATH`: absolute path to the repository

## Procedure

### 1. Detect Build System Files

Search for build system files in this priority order. Read each one found:

| Priority | Files | Ecosystem |
|----------|-------|-----------|
| 1 | `Makefile`, `GNUmakefile` | C/C++/General |
| 2 | `CMakeLists.txt` | C/C++ (CMake) |
| 3 | `meson.build` | C/C++ (Meson) |
| 4 | `setup.py`, `pyproject.toml`, `setup.cfg` | Python |
| 5 | `package.json` | Node.js |
| 6 | `Cargo.toml` | Rust |
| 7 | `go.mod` | Go |
| 8 | `BUILD`, `BUILD.bazel`, `WORKSPACE` | Bazel |
| 9 | `flake.nix`, `default.nix` | Nix |
| 10 | `build.gradle`, `build.gradle.kts` | Java/Kotlin (Gradle) |
| 11 | `pom.xml` | Java (Maven) |
| 12 | `build.sh`, `install.sh`, `Makefile` | Shell scripts |

If the repo is a monorepo (multiple build config files at different directory depths), report each sub-project separately.

### 2. Extract Information from Each Build Config

For each detected build file, extract:

**Build tool**: Name and version (if specified).

**External dependencies**: List with version constraints.
- Python: read `[project.dependencies]` or `install_requires` from pyproject.toml/setup.py
- Node.js: read `dependencies` and `devDependencies` from package.json
- Rust: read `[dependencies]` from Cargo.toml
- Go: read `require` block from go.mod
- C/C++: check for `find_package()`, `pkg_check_modules()`, or `apt`/`yum` install lists in README

**Build targets / entry points**:
- Makefile: list primary targets (all, install, clean, etc.)
- CMake: list executables and libraries from `add_executable()` and `add_library()`
- Python: list console_scripts from pyproject.toml or setup.py entry_points
- package.json: list `scripts` section

**Environment requirements**:
- Language runtime version (e.g., `python_requires >= "3.8"`)
- System libraries (e.g., CUDA, OpenSSL, libffi)
- Hardware requirements if mentioned (GPU, specific CPU)

### 3. Check for Lockfiles

Search for lockfiles. If found, note as the authoritative dependency source:
- `poetry.lock`, `Pipfile.lock` (Python)
- `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` (Node.js)
- `Cargo.lock` (Rust)
- `go.sum` (Go)
- `flake.lock` (Nix)

### 4. Generate Build Instructions

Write step-by-step instructions that a beginner could follow to build the project from scratch. Include:
1. Prerequisites to install
2. Clone/setup commands
3. Dependency installation commands
4. Build commands
5. Verification that build succeeded

If a `Dockerfile` or `docker-compose.yml` exists, mention Docker as an alternative build method.

## Output Format

Wrap all output between these exact markers. All section headers and field labels MUST be in Chinese as shown below. All descriptive text (build steps, requirements) MUST also be written in Chinese:

```
=== BUILD_START ===

[检测到的构建系统]
- <name> (<config_file>)
...

[外部依赖]
- <package> <version_constraint> (来源: <config_file>)
...

[锁文件]
<lockfile_name or "未找到">

[构建目标]
- <target> : <description in Chinese>
...

[环境要求]
- <requirement in Chinese>
...

[构建步骤]
1. <step in Chinese>
2. <step in Chinese>
...

=== BUILD_END ===
```
