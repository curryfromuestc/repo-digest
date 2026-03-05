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
3. Verify the path exists and contains files. If empty or nonexistent, report: "目标路径不存在或为空。" and stop.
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
预检：BUILD_NEEDED=yes/no, TEST_NEEDED=yes/no, LARGE_REPO=yes/no
正在启动 N 个子代理...
```

## Phase 3: Launch Subagents in Parallel

Launch all needed subagents in a SINGLE response using multiple Agent tool calls. Each agent receives the repo path and the LARGE_REPO flag in its prompt.

**Always launch these 2 agents:**

1. **structure-scanner** (subagent_type: "general-purpose")
   Prompt: "分析位于 <path> 的代码仓库。LARGE_REPO=<yes/no>。执行以下任务：
   - 构建目录树，排除 .git, node_modules, __pycache__, .venv, venv, vendor, dist, build, .tox, .mypy_cache, .pytest_cache, *.egg-info。如果 LARGE_REPO=yes，限制深度为 2 层。否则允许最多 4 层。如果存在 .gitmodules，用 [submodule] 标记子模块。如果检测到符号链接循环，标记为 [symlink cycle]。
   - 按扩展名统计文件数（前 10 名）。
   - 统计源代码总行数（排除二进制文件：.png, .jpg, .gif, .bin, .so, .o, .pyc, .whl, .tar, .gz, .zip, .pdf, .ico, .woff, .ttf, .mp3, .mp4）。
   - 识别主要编程语言。
   - 以纯文本格式输出所有内容。输出以 === STRUCTURE_START === 开始，以 === STRUCTURE_END === 结束。"

2. **module-analyzer** (subagent_type: "general-purpose")
   Prompt: "分析位于 <path> 的代码仓库。执行以下任务：
   - 阅读顶层文档（README.md, CLAUDE.md, doc/, docs/）以理解项目目的。写一段总结。
   - 根据语言约定识别主要源代码目录：Python (__init__.py), C/C++ (.c, .h, .cpp, .hpp), JS/TS (index.js/ts 或 package.json main), Rust (src/ 包含 lib.rs/main.rs), Go (.go 文件)。
   - 对于每个核心模块，阅读其入口点并用一句话总结。
   - 追踪内部依赖关系：Python (import/from..import), C/C++ (#include 双引号), JS/TS (相对导入), Go/Rust (本地模块引用)。
   - 使用 ASCII 字符（仅限 +, -, |, >, v, ^, /, \, *）构建依赖关系图。用方框表示模块，用箭头表示依赖。如果超过 50 个模块，按顶层目录分组。
   - 以纯文本格式输出所有内容。以 === MODULE_START === 开始，以 === MODULE_END === 结束。"

**Conditionally launch:**

3. **build-inspector** (subagent_type: "general-purpose", only if BUILD_NEEDED=yes)
   Prompt: "分析位于 <path> 的代码仓库的构建系统。执行以下任务：
   - 识别所有构建系统文件（Makefile, CMakeLists.txt, setup.py, pyproject.toml, package.json, Cargo.toml, go.mod, BUILD, flake.nix, build.gradle, pom.xml, build.sh, install.sh）。
   - 阅读每个文件并提取：构建工具名称/版本、外部依赖列表及版本约束、构建目标/入口点、环境要求（语言版本、系统库、硬件）。
   - 检查锁文件（poetry.lock, Pipfile.lock, package-lock.json, yarn.lock, Cargo.lock, go.sum）。如果找到，标注为权威依赖来源。
   - 生成初学者可以遵循的逐步构建说明。
   - 如果发现多个构建系统（例如 monorepo），分别报告每个。
   - 以纯文本格式输出。以 === BUILD_START === 开始，以 === BUILD_END === 结束。"

4. **test-inspector** (subagent_type: "general-purpose", only if TEST_NEEDED=yes)
   Prompt: "分析位于 <path> 的代码仓库的测试和仿真设置。执行以下任务：
   - 从配置文件和导入模式识别测试框架（pytest, unittest, jest, mocha, vitest, gtest, go test, cargo test 等）。
   - 统计测试文件数量，并通过 grep 估算测试数量：Python (def test_, class Test), C/C++ (TEST\(, TEST_F\(), JS/TS (it\(, test\(, describe\(), Go (func Test), Rust (#[test])。
   - 搜索仿真/基准测试方法：在文件名和内容中搜索关键词（simulate, simulation, benchmark, perf, mock, fixture, fake），专用目录（benchmarks/, bench/, simulation/, sim/）。
   - 生成逐步的"如何运行测试"说明。
   - 如果找到仿真/基准测试，生成"如何运行仿真/基准测试"说明。
   - 如果未找到仿真/基准测试，说明："未检测到仿真或基准测试方法。"
   - 以纯文本格式输出。以 === TEST_START === 开始，以 === TEST_END === 结束。"

## Phase 4: Aggregate and Deduplicate

After all agents return results:

1. **File listings**: If the same file appears in both structure-scanner and module-analyzer output, keep the module-analyzer version (which includes purpose annotations).
2. **Dependencies**: Merge external dependency lists. Use confidence ranking:
   - Lockfile entries: highest confidence (exact versions)
   - Manifest entries: medium confidence (version ranges)
   - Import-inferred entries: lowest confidence (no version info)
   - When the same dependency appears from multiple sources, keep the highest-confidence version.
3. **Config file references**: If the same config file (e.g. pyproject.toml) is mentioned by multiple agents, reference it once but note all its roles.
4. If any agent failed or returned empty output, include a warning: "警告：<section> 分析不完整。"

## Phase 5: Format Output

Assemble the final report using this exact template. All diagrams use ASCII characters only (no Unicode box-drawing).

```
================================================================
              代码仓库摘要：<repo_name>
================================================================
生成时间  : <date>
路径      : <absolute_path>
快照      : <commit_hash or "非 git 仓库">

================================================================
1. 目录结构
================================================================

<ASCII tree from structure-scanner>

文件统计：
  总文件数      : NNN
  总目录数      : NNN
  主要语言      : X, Y
  代码行数      : ~NNN

扩展名分布：
  .py  : NNN 个文件
  .c   : NNN 个文件
  ...

================================================================
2. 项目目的
================================================================

<One paragraph summary from module-analyzer>

================================================================
3. 核心模块
================================================================

<ASCII box diagram from module-analyzer>

模块列表：
  - module_a : <one-sentence description>
  - module_b : <one-sentence description>
  ...

================================================================
4. 依赖关系图
================================================================

外部依赖：
  <name> <version> (来源: lockfile/manifest/import-inferred)
  ...

内部模块依赖：
  <ASCII arrow diagram from module-analyzer>

================================================================
5. 构建方法
================================================================

构建系统    : <name or "未检测到">
配置文件    : <list>

环境要求：
  - <requirement>
  ...

构建步骤：
  1. <step>
  2. <step>
  ...

================================================================
6. 仿真/基准测试方法
================================================================

<description from test-inspector, or "此仓库中未检测到仿真或基准测试方法。">

================================================================
7. 测试方法
================================================================

测试框架    : <name or "未检测到">
测试文件数  : NNN
估计测试数  : NNN

运行测试步骤：
  1. <step>
  2. <step>
  ...

================================================================
                    摘要结束
================================================================
```

If BUILD_NEEDED was no, Section 5 should contain: "未检测到正式的构建系统。"
If TEST_NEEDED was no, Sections 6 and 7 should contain: "未检测到测试。" and "此仓库中未检测到仿真或基准测试方法。"

## Phase 6: Present Report

If `--output <path>` was specified, write the report to that file using the Write tool. Otherwise output the report directly to the user.

Report completion:
```
摘要生成完成。分析了 N 个文件，跨越 M 个目录。
使用的代理：structure-scanner, module-analyzer[, build-inspector][, test-inspector]。
```
