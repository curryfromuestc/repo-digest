---
description: "Generate a comprehensive repository digest report with directory tree, core modules, dependency graph, build methods, simulation methods, and test methods. Use this command to quickly understand any repository."
argument-hint: "[path/to/repo] [--output path/to/output.md]"
allowed-tools:
  - "Read"
  - "Glob"
  - "Grep"
  - "Bash"
  - "Agent"
  - "Write"
---

# repo-digest

Generate a standardized repository analysis report by launching parallel subagents.

## Phase 1: Resolve Target and Record Snapshot

1. If `$ARGUMENTS` contains a path argument (not starting with `--`), use it as the repo path. Otherwise use the current working directory.
2. If `$ARGUMENTS` contains `--output <path>`, save the final report to that file path instead of printing to stdout.
3. Verify the path exists and contains files. If empty or nonexistent, report: "Target path does not exist or is empty." and stop.
4. If a `.git` directory exists at the target path, run `git -C <path> rev-parse HEAD` to record the commit hash. Store as `SNAPSHOT`.
5. Extract the repo name from the directory basename.

## Phase 2: Preflight Scan

Run quick checks to determine which subagents are needed. Use Glob and Bash to detect:

**Build system indicators** (if ANY found, set BUILD_NEEDED=yes):
- `Makefile`, `CMakeLists.txt`, `meson.build`
- `setup.py`, `pyproject.toml`, `setup.cfg`
- `package.json`, `Cargo.toml`, `go.mod`
- `BUILD`, `BUILD.bazel`, `WORKSPACE`
- `flake.nix`, `default.nix`
- `build.gradle`, `pom.xml`
- `build.sh`, `install.sh`

**Test indicators** (if ANY found, set TEST_NEEDED=yes):
- Directories: `tests/`, `test/`, `spec/`
- Config files: `pytest.ini`, `conftest.py`, `jest.config.*`, `vitest.config.*`
- File patterns: `test_*`, `*_test.*`, `*_spec.*`
- CMake test: `enable_testing()` in any `CMakeLists.txt`

**Repo size** (count files excluding `.git`, `node_modules`, `__pycache__`, `.venv`, `venv`, `vendor`, `dist`, `build`):
- If more than 5000 files, set LARGE_REPO=yes

Report to the user what was detected before launching agents:
```
Preflight: BUILD_NEEDED=yes/no, TEST_NEEDED=yes/no, LARGE_REPO=yes/no
Launching N subagents...
```

## Phase 3: Launch Subagents in Parallel

Launch all needed subagents in a SINGLE response using multiple Agent tool calls. Each agent receives the repo path and the LARGE_REPO flag in its prompt.

**Always launch these 2 agents:**

1. **structure-scanner** (subagent_type: "general-purpose")
   Prompt: "Analyze the repository at <path>. LARGE_REPO=<yes/no>. Do the following:
   - Build a directory tree excluding .git, node_modules, __pycache__, .venv, venv, vendor, dist, build, .tox, .mypy_cache, .pytest_cache, *.egg-info. If LARGE_REPO=yes, limit depth to 2. Otherwise allow up to 4 levels. If .gitmodules exists, mark submodules with [submodule]. If symlink cycles detected, mark [symlink cycle].
   - Count files by extension (top 10).
   - Count total lines of source code (exclude binary files: .png, .jpg, .gif, .bin, .so, .o, .pyc, .whl, .tar, .gz, .zip, .pdf, .ico, .woff, .ttf, .mp3, .mp4).
   - Identify primary language(s).
   - Output everything as plain text. Start output with === STRUCTURE_START === and end with === STRUCTURE_END ===."

2. **module-analyzer** (subagent_type: "general-purpose")
   Prompt: "Analyze the repository at <path>. Do the following:
   - Read top-level documentation (README.md, CLAUDE.md, doc/, docs/) to understand project purpose. Write a one-paragraph summary.
   - Identify main source directories by language conventions: Python (__init__.py), C/C++ (.c, .h, .cpp, .hpp), JS/TS (index.js/ts or package.json main), Rust (src/ with lib.rs/main.rs), Go (.go files).
   - For each core module, read its entry point and summarize in one sentence.
   - Trace internal dependencies: Python (import/from..import), C/C++ (#include with double quotes), JS/TS (relative imports), Go/Rust (local module references).
   - Build an ASCII dependency diagram using only +, -, |, >, v, ^, /, \, * characters. Show modules as boxes with arrows for dependencies. If more than 50 modules, group by top-level directory.
   - Output everything as plain text. Start with === MODULE_START === and end with === MODULE_END ===."

**Conditionally launch:**

3. **build-inspector** (subagent_type: "general-purpose", only if BUILD_NEEDED=yes)
   Prompt: "Analyze the build system of the repository at <path>. Do the following:
   - Identify all build system files (Makefile, CMakeLists.txt, setup.py, pyproject.toml, package.json, Cargo.toml, go.mod, BUILD, flake.nix, build.gradle, pom.xml, build.sh, install.sh).
   - Read each and extract: build tool name/version, external dependency list with version constraints, build targets/entry points, environment requirements (language version, system libraries, hardware).
   - Check for lockfiles (poetry.lock, Pipfile.lock, package-lock.json, yarn.lock, Cargo.lock, go.sum). If found, note as authoritative dependency source.
   - Generate step-by-step build instructions a beginner could follow.
   - If multiple build systems found (e.g. monorepo), report each separately.
   - Output as plain text. Start with === BUILD_START === and end with === BUILD_END ===."

4. **test-inspector** (subagent_type: "general-purpose", only if TEST_NEEDED=yes)
   Prompt: "Analyze the test and simulation setup of the repository at <path>. Do the following:
   - Identify test framework from config files and import patterns (pytest, unittest, jest, mocha, vitest, gtest, go test, cargo test, etc.).
   - Count test files and estimate test count by grepping: Python (def test_, class Test), C/C++ (TEST\(, TEST_F\(), JS/TS (it\(, test\(, describe\(), Go (func Test), Rust (#[test]).
   - Search for simulation/benchmark methods: keywords (simulate, simulation, benchmark, perf, mock, fixture, fake) in file names and content, dedicated directories (benchmarks/, bench/, simulation/, sim/).
   - Generate step-by-step 'how to run tests' instructions.
   - Generate 'how to run simulations/benchmarks' instructions if found.
   - If no simulation/benchmark found, state: 'No simulation or benchmark methods detected.'
   - Output as plain text. Start with === TEST_START === and end with === TEST_END ===."

## Phase 4: Aggregate and Deduplicate

After all agents return results:

1. **File listings**: If the same file appears in both structure-scanner and module-analyzer output, keep the module-analyzer version (which includes purpose annotations).
2. **Dependencies**: Merge external dependency lists. Use confidence ranking:
   - Lockfile entries: highest confidence (exact versions)
   - Manifest entries: medium confidence (version ranges)
   - Import-inferred entries: lowest confidence (no version info)
   - When the same dependency appears from multiple sources, keep the highest-confidence version.
3. **Config file references**: If the same config file (e.g. pyproject.toml) is mentioned by multiple agents, reference it once but note all its roles.
4. If any agent failed or returned empty output, include a warning: "Warning: <section> analysis was incomplete."

## Phase 5: Format Output

Assemble the final report using this exact template. All diagrams use ASCII characters only (no Unicode box-drawing).

```
================================================================
              REPOSITORY DIGEST: <repo_name>
================================================================
Generated : <date>
Path      : <absolute_path>
Snapshot  : <commit_hash or "non-git repository">

================================================================
1. DIRECTORY STRUCTURE
================================================================

<ASCII tree from structure-scanner>

File Statistics:
  Total files       : NNN
  Total directories : NNN
  Primary languages : X, Y
  Lines of code     : ~NNN

Extension Breakdown:
  .py  : NNN files
  .c   : NNN files
  ...

================================================================
2. PROJECT PURPOSE
================================================================

<One paragraph summary from module-analyzer>

================================================================
3. CORE MODULES
================================================================

<ASCII box diagram from module-analyzer>

Module List:
  - module_a : <one-sentence description>
  - module_b : <one-sentence description>
  ...

================================================================
4. DEPENDENCY GRAPH
================================================================

External Dependencies:
  <name> <version> (source: lockfile/manifest/import-inferred)
  ...

Internal Module Dependencies:
  <ASCII arrow diagram from module-analyzer>

================================================================
5. BUILD METHOD
================================================================

Build System : <name or "none detected">
Config Files : <list>

Environment Requirements:
  - <requirement>
  ...

How to Build:
  1. <step>
  2. <step>
  ...

================================================================
6. SIMULATION / BENCHMARK METHOD
================================================================

<description from test-inspector, or "No simulation or benchmark
methods detected in this repository.">

================================================================
7. TEST METHOD
================================================================

Test Framework  : <name or "none detected">
Test Files      : NNN
Est. Test Count : NNN

How to Run Tests:
  1. <step>
  2. <step>
  ...

================================================================
                    END OF DIGEST
================================================================
```

If BUILD_NEEDED was no, Section 5 should contain: "No formal build system detected."
If TEST_NEEDED was no, Sections 6 and 7 should contain: "No tests detected." and "No simulation or benchmark methods detected."

## Phase 6: Present Report

If `--output <path>` was specified, write the report to that file using the Write tool. Otherwise output the report directly to the user.

Report completion:
```
Digest complete. Analyzed N files across M directories.
Agents used: structure-scanner, module-analyzer[, build-inspector][, test-inspector].
```
