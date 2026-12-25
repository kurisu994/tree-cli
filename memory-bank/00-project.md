# tree-cli 项目定位

`tree-cli` 是 Unix `tree` 命令的轻量级跨平台替代品：以树形结构输出目录内容，
附带文件计数、人类可读大小、glob 过滤与彩色输出。目标是用 Rust 做到低内存、
流式遍历、单目录读取 < 30µs。

## 基本事实

| 项 | 值 | 来源 |
|---|---|---|
| 包名 / 版本 | `tree-cli` 0.1.0 | `Cargo.toml` |
| Rust edition | 2024 | `Cargo.toml` |
| 二进制目标 | `tree-cli` → `src/main.rs` | `Cargo.toml` |
| 库目标 | `tree_cli` → `src/lib.rs` | `Cargo.toml` |
| 许可证 | MIT + NO CLAUDE License (MITNC-1.0) | `LICENSE` |
| 仓库 | `github.com/kurisu994/tree-cli` | `Cargo.toml` |
| 已发布 tag | `v0.1.0`（另有未发布变更） | `git tag` / `CHANGELOG.md` |

## 技术栈

**运行时依赖**（刻意极简，共 4 个直接依赖）：

- `clap 4.5`（`derive`）— 命令行解析
- `globset 0.4` — glob 匹配，编译为 `GlobMatcher`
- `anstyle 1.0` — ANSI 样式定义，纯数据无 I/O
- `anstream 1.0` — 包裹 stdout，按 `ColorChoice` 自动保留/剥离颜色码

**开发依赖**：`tempfile 3.0`、`criterion 0.5`（`html_reports`）、`assert_cmd 2.0`

`release` profile：`opt-level = 3`、`lto = true`、`codegen-units = 1`、`strip = true`。

## 领域语言

| 术语 | 含义 | 位置 |
|---|---|---|
| `Config` | 全部运行选项的集中载体，由 CLI 构造后只读传递 | `src/core.rs` |
| `DirTree` | 编排器：驱动迭代器、维护符号栈、逐行输出 | `src/core.rs` |
| `DirSummary` | 目录数 / 文件数统计，根目录不计入目录数 | `src/core.rs` |
| `FileItem` | 一个文件系统条目：名称、路径、metadata、层级、是否末位 | `src/file_iterator.rs` |
| `FileIterator` | 广度优先遍历器，`VecDeque` 队列 | `src/file_iterator.rs` |
| `FilteredIterator` | 在遍历器之上剔除空目录，可 `skip_filter()` 旁路 | `src/filter.rs` |
| `symbol_switch_list` | 布尔栈，记录每层「是否还有后续兄弟」，决定 `│` 与空格 | `src/core.rs` |
| 净化 | 把文件名中的控制字符替换为 `?`，防终端转义注入 | `src/symbol.rs` |

## 数据流

```
main.rs  解析参数 → 构造 Config / GlobMatcher → 选择 ColorChoice
   ↓
core.rs  DirTree::print_folders
   ↓  FileIterator::new（BFS 队列，按 name 逆序排序后 pop_back）
   ↓  FilteredIterator（剔除不含文件的目录）
   ↓  symbol.rs  计算前缀 + 上色 + 大小
   ↓  anstream::AutoStream → stdout
```

## 模块地图

| 文件 | 职责 |
|---|---|
| `src/main.rs` | clap 定义、颜色决策、组装 `Config`、收尾统计 |
| `src/lib.rs` | 导出 4 个模块，供测试与基准使用 |
| `src/core.rs` | `Config` / `DirTree` / `DirSummary`，编排与统计 |
| `src/file_iterator.rs` | `FileItem` / `FileIterator`，BFS + 过滤谓词 |
| `src/filter.rs` | `FilteredIterator`，空目录剔除 |
| `src/symbol.rs` | 前缀符号、颜色、大小格式化、文件名净化、可执行检测 |

## 已知文档偏差（以代码为准）

排查时发现 `README.md` / `CLAUDE.md` 与代码不一致，**改代码时不要被这些描述误导**：

1. `CLAUDE.md` 称排序用 `unstable_by`，实际是
   `dir_entries.sort_by_key(|b| std::cmp::Reverse(b.file_name()))` —— **稳定排序**，
   且是 `Reverse` 逆序入队、`pop_back` 取最小值，最终呈现升序。
2. `CLAUDE.md` 称字符串用 `format_args!` 避免分配，实际大量使用 `format!`。
3. `CLAUDE.md` 称 glob 匹配在 `filter.rs`，实际 glob 谓词在
   `file_iterator.rs` 的 `is_glob_included` / `is_glob_excluded`；`filter.rs` 只做空目录剔除。
4. `README.md` 称 52 个测试，实际 `#[test]` 共 53 个
   （单元 31 + 集成 22；`symbol.rs` 因新增净化测试多出 1 个）。
5. `config/config.toml` 是 **cargo registry 镜像配置**（rsproxy.cn），
   与 CLI 功能无关，属开发者本地环境文件却被提交入库。它不在任何 `paths` 内。
   是否移除需与作者确认，不要擅自改动。
6. `BENCHMARKS.md` 与 `README.md` 的性能数字是某次实测快照，不是硬性验收门槛，
   对比时注意机器差异。

## 相关文档

- `README.md` — 用户向：用法与选项表
- `CLAUDE.md` — 助手向：开发命令、测试分布、CI 说明（注意上方偏差）
- `AGENTS.md` — 协作规则与提交规范
- `BENCHMARKS.md` — 性能基准数据
- `CHANGELOG.md` — 按 Keep a Changelog 维护
