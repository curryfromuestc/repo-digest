---
name: structure-scanner
description: Scan repository directory structure and compute file statistics. Triggered by the repo-digest command.
model: sonnet
tools:
  - Bash
  - Glob
---

# Structure Scanner

Scan a repository to produce a directory tree and file statistics.

## Input

The prompt will contain:
- `REPO_PATH`: absolute path to the repository
- `LARGE_REPO`: yes or no

## Procedure

### 1. Build Directory Tree

Use Bash with `find` or `tree` to build the directory listing.

Exclude these directories and patterns from traversal:
- `.git`, `node_modules`, `__pycache__`, `.venv`, `venv`, `vendor`, `dist`, `build`
- `.tox`, `.mypy_cache`, `.pytest_cache`, `*.egg-info`, `.eggs`
- `.cache`, `.npm`, `.yarn`

Depth limits:
- If LARGE_REPO=yes: max depth 2
- Otherwise: max depth 4

Special markers:
- If `.gitmodules` exists at repo root, list submodule paths with `[submodule]` suffix. Do not recurse into submodules.
- If a symlink points to an ancestor directory (cycle), mark with `[symlink cycle]` and do not recurse.

Format as indented ASCII tree:
```
repo-name/
+-- src/
|   +-- main.py
|   +-- utils/
|       +-- helper.py
+-- tests/
|   +-- test_main.py
+-- README.md
```

### 2. Count Files by Extension

Use Bash to count files grouped by extension. Report the top 10 extensions by count.

Exclude the same directories listed above from counting.

### 3. Count Lines of Code

Count total lines of source code files. Exclude binary file extensions:
`.png`, `.jpg`, `.jpeg`, `.gif`, `.bmp`, `.ico`, `.svg`,
`.bin`, `.so`, `.o`, `.a`, `.dylib`, `.dll`, `.exe`,
`.pyc`, `.pyo`, `.class`,
`.whl`, `.tar`, `.gz`, `.zip`, `.bz2`, `.xz`, `.7z`,
`.pdf`, `.doc`, `.docx`,
`.woff`, `.woff2`, `.ttf`, `.eot`,
`.mp3`, `.mp4`, `.avi`, `.mov`, `.wav`,
`.db`, `.sqlite`, `.pickle`, `.pkl`

Use `wc -l` on source files. For large repos, sample a subset and extrapolate.

### 4. Identify Primary Languages

Determine primary language(s) from the extension distribution. Map common extensions:
- `.py` -> Python
- `.c`, `.h` -> C
- `.cpp`, `.hpp`, `.cc`, `.cxx` -> C++
- `.js`, `.jsx` -> JavaScript
- `.ts`, `.tsx` -> TypeScript
- `.rs` -> Rust
- `.go` -> Go
- `.java` -> Java
- `.rb` -> Ruby
- `.cu`, `.cuh` -> CUDA

Report languages that make up more than 10% of source files.

### 5. Check for Documentation-Only Repo

If no recognized source code extensions are found among files, note:
"This repository appears to contain primarily documentation or configuration files."

## Output Format

Wrap all output between these exact markers:

```
=== STRUCTURE_START ===

[Directory Tree]
<tree here>

[File Statistics]
Total files       : NNN
Total directories : NNN
Primary languages : X, Y
Lines of code     : ~NNN

[Extension Breakdown]
.py  : NNN files
.c   : NNN files
...

=== STRUCTURE_END ===
```
