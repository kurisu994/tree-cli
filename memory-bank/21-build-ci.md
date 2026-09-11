---
name: 21-build-ci
description: 依赖管理、rustfmt 配置与 GitHub Actions 流水线约定
paths:
  - "Cargo.toml"
  - "rustfmt.toml"
  - ".github/workflows/**"
---

# 构建、依赖与 CI

约束 `Cargo.toml`、`rustfmt.toml`、`.github/workflows/ci.yml`。

## 依赖策略

直接依赖**刻意保持 4 个**（clap / globset / anstyle / anstream）。
历史上有一次有价值的减法：从 `term` 迁到 `anstyle` + `anstream`，
顺带移除了 `dirs-next`、`dirs-sys-next` 两条传递依赖，且因为 clap 已引入
anstyle/anstream，`Cargo.lock` 无新增 crate。见 `CHANGELOG.md` 的「未发布」段。

新增依赖的准入判断：

1. 标准库或现有 4 个依赖能否做到？能则不加。
2. 会引入多少传递依赖？`term` 那类的老 crate 往往拖着 `dirs-*` 全家桶。
3. 是否影响「单目录读取 < 30µs」这一性能主张？

改依赖时**同时提交 `Cargo.toml` 与 `Cargo.lock`**，并留意 CI 的 `security_audit` job。

版本写法：直接依赖用宽松主次版本（`"4.5"` / `"0.4"` / `"1.0"` / `"3.0"` / `"2.0"`），
不锁 patch。不要在 `Cargo.toml` 里写 `=x.y.z` 精确版本。

## `Cargo.toml` 结构要点

- 同时声明 `[[bin]]` 与 `[lib]`，库名是 `tree_cli`（下划线），包名是 `tree-cli`（连字符）。
  改包名需同步：`assert_cmd::cargo::cargo_bin!("tree-cli")` 的字符串参数、
  README 安装命令、CHANGELOG 链接。
- `exclude` 列表排除了 `.github/`、`benches/`、`.gitignore`——这是**打包**排除，
  不影响仓库内 CI 运行。加新的非发布资源时考虑是否也排除。
- `release` profile 的 `lto = true` + `codegen-units = 1` 是性能主张的一部分，
  **不要**为了缩短构建时间关掉（CI 只用 debug 构建，本地 release 才受影响）。
- 每个 bench 都需要独立的 `[[bench]]` + `harness = false`。漏了 `harness = false`
  会在 `cargo bench` 时报找不到 `main`。

## 格式配置

`rustfmt.toml` 关键值：`max_width = 120`、`tab_spaces = 4`、`edition = "2024"`、
`reorder_imports = true`、`merge_derives = true`。

- 行宽 120 是硬约束，CI 的 `fmt` job 跑 `cargo fmt --all -- --check`。
  本地提交前先 `cargo fmt`。
- `edition = "2024"` 需与 `Cargo.toml` 的 `edition` 一致，两者不同步会让
  rustfmt 按错误规则排版。
- 不要改这些值来「通过」格式检查；改代码而非改规则。

## CI 流水线

`.github/workflows/ci.yml`，触发：push 到 `main` / `develop`，以及针对 `main` 的 PR。

| job | 内容 | 关键约束 |
|---|---|---|
| `test` | 3 OS × {stable, beta} 矩阵 | 先 `cargo build --bin tree-cli` 再 `cargo test` |
| `coverage` | `cargo llvm-cov --lib --bins --lcov` | **刻意排除集成测试** |
| `bench` | `cargo bench --bench regression_simple` | 仅 main 分支 push 时运行 |
| `clippy` | `--all-targets --all-features -- -D warnings` | 警告即失败，零容忍 |
| `fmt` | `cargo fmt --all -- --check` | — |
| `security_audit` | `actions-rs/audit-check@v1` | 依赖漏洞 |

覆盖率为何排除集成测试：`cargo llvm-cov` 使用自定义 target 目录时，
`assert_cmd::cargo::cargo_bin!` 无法定位二进制。集成测试已在 `test` job 中跑过。
**不要**为了提覆盖率数字去掉这个 `--lib --bins` 限制——会直接让 coverage job 失败。

本地等价命令（提交前至少跑这三条）：

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

## 平台差异

- Unix：`is_executable` 走 `PermissionsExt` 判 `mode() & 0o111`，支持红色可执行文件高亮
- Windows：`is_executable` 恒返回 `false`，可执行检测未实现（见 `symbol.rs` 的 cfg 分支）
- `is_executable` 有第三个 `cfg(not(any(macos, linux, windows)))` 兜底分支，
  新增平台适配时保持这个三分结构，不要只加 `#[cfg(unix)]` 之类的宽泛条件

## 已知问题

`config/config.toml` 是 cargo registry 镜像配置（rsproxy.cn），与 CLI 无关，
属开发者本地环境文件却已入库。它**不在本记忆银行的任何 `paths` 内**，
因为它不约束这个项目的业务代码。是否移除需与作者确认，不要擅自删除——
删了会影响使用该镜像的开发者。

`README.md` 与 `CLAUDE.md` 的测试计数（52）已过期，实际 53，见 20-testing-bench。
