---
name: 20-testing-bench
description: 单元/集成测试与 Criterion 基准的写法约定
paths:
  - "tests/**"
  - "benches/**"
---

# 测试与基准

约束 `tests/` 与 `benches/`。CI 命令见 21-build-ci。

## 现状

| 位置 | 数量 | 类型 |
|---|---|---|
| `src/*.rs` 内 `mod tests` | 31 | 单元测试（core 3 / filter 6 / file_iterator 7 / symbol 15） |
| `tests/integration_test.rs` | 8 | 集成：基本功能 |
| `tests/test_color_and_options.rs` | 9 | 集成：颜色、组合、边界 |
| `tests/test_exclude.rs` | 4 | 集成：`-E` 排除 |
| `tests/test.rs` | 1 | 集成：冒烟 |
| `benches/*.rs` | 39 组 | Criterion（performance 18 / regression_simple 13 / simple_perf 8） |

合计 53 个 `#[test]`。`README.md` 写的是 52，**已过期**。

## 单元测试

- 写在**源文件底部**的 `#[cfg(test)] mod tests`，与实现同文件。不另建 `src/tests/`。
- 需要真实文件系统的用例用 `TempDir::new().unwrap()`，**禁止**硬编码 `/tmp/...` 或
  开发者本机路径。`TempDir` 析构时自动清理。
- `symbol.rs` 的格式化用例用裸 `Vec<u8>` 当 writer 来断言 ANSI；这是可行的前提是
  `write_color` 无条件写出转义序列（见 12-render）。改用 `AutoStream` 会让断言失效。
- `Config` 在测试里手写字面量。它没有 `Default`，**不要**为省事加 `Default`——
  新字段应当强制每个测试显式表态，避免默认值掩盖语义。

测试数据隔离要注意：`TempDir` 内**创建的文件顺序不保证**，断言不要依赖未排序输入。
程序自身会排序输出，所以集成测试可以断言行序；单元测试直接驱动迭代器时也要靠排序保证。

## 集成测试

沿用的实际写法（与 `CLAUDE.md` 的描述略有出入）：

```rust
use std::process::Command;

let mut cmd = Command::new(assert_cmd::cargo::cargo_bin!("tree-cli"));
let output = cmd.arg(temp_dir.path()).output().expect("...");
```

要点：

- **只借 `assert_cmd::cargo::cargo_bin!` 宏解析二进制路径**，驱动仍是标准库 `Command`，
  没有用 `assert_cmd::Command` 的断言链。`CLAUDE.md` 说「均通过 assert_cmd 调用」不准确。
  保持一致，不要混入第二种风格。
- 断言以 `stdout.contains(...)` 为主，属**宽松匹配**。改输出格式前先 `rg` 一遍所有断言字符串。
- 失败时先打印 `stdout` / `stderr` 再 `assert!`（见 `integration_test.rs` 的既有模式），
  便于 CI 上定位。新用例沿用这个模式。
- 路径参数用 `temp_dir.path().to_str().unwrap()`；`.args(["-C", path])` 数组形式比链式 `.arg()` 更常见。
- 需要非 TTY 行为（颜色剥离）的用例依赖 `Command::output()` 天然不是 TTY，**不要**加伪终端。

## 必须补测试的改动

按 `AGENTS.md` 的要求，涉及以下方面**必须**补集成测试：

- 输出格式（前缀字符、统计行文案）
- 颜色开关（`-C` / `-N`）
- 过滤（`-P` / `-E`）
- 深度限制（`-L`）
- 错误处理路径（不存在的目录、无权限目录）
- 文件名净化（含控制字符的名字）

性能相关改动则跑 `cargo bench --bench regression_simple`，不要只看 `cargo test`。

## 基准测试

三个 bench 都用 `harness = false` + `criterion_group!` / `criterion_main!`。

- `benches/regression_simple.rs` — **CI 用这个**（`bench` job，仅 main 分支 push 触发）。
  加入新基准时评估耗时，保持它是「快速回归集」。
- `benches/performance.rs` — 全面基准，本地按需跑。
- `benches/simple_perf.rs` — 最小集合。

写法约束：

- 通过库目标 `tree_cli::...` 引用模块，**不直接测二进制**（进程启动开销会淹没被测逻辑）
- 必须用 `black_box(...)` 包裹输入与结果，否则优化器会消除被测代码
- 不让基准接触终端输出；渲染路径的基准请构造 `Vec<u8>` writer，
  不要写 `stdout()`（`CLAUDE.md` 也强调了这点）
- `group.measurement_time(Duration::from_secs(3))` 是现有取值，新组沿用以免 CI 变慢
- 基准名与 group 名是中文（如 `"回归测试-空目录"`），与项目注释语言一致，沿用即可

新增 bench 目标要同步在 `Cargo.toml` 里加 `[[bench]]`（带 `harness = false`），
否则 Criterion 会走默认 harness 而报错。
