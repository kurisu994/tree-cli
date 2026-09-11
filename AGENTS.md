# Repository Guidelines

## 项目结构与模块组织

这是一个 Rust 2024 CLI 项目，二进制名为 `tree-cli`，库 crate 为 `tree_cli`。核心代码位于 `src/`：`main.rs` 负责命令行参数解析与程序入口，`lib.rs` 导出公共模块，`core.rs` 生成目录树，`file_iterator.rs` 处理遍历，`filter.rs` 处理 glob 过滤，`symbol.rs` 处理符号和颜色输出。集成测试在 `tests/`，性能基准在 `benches/`，示例配置在 `config/config.toml`，CI 配置在 `.github/workflows/ci.yml`。

## 构建、测试与开发命令

- `cargo build`：构建调试版本。
- `cargo build --release`：构建优化后的发布版本，使用 `Cargo.toml` 中的 release profile。
- `cargo run -- -L 2 -C .`：本地运行 CLI，并传入示例参数。
- `cargo test`：运行单元测试和集成测试。
- `cargo bench`：运行 Criterion 性能基准。
- `cargo clippy --all-targets --all-features -- -D warnings`：按 CI 标准运行 lint。
- `cargo fmt --all -- --check`：检查格式；开发时可用 `cargo fmt` 自动格式化。

## 编码风格与命名约定

遵循 `rustfmt.toml`：4 空格缩进、最大行宽 120、自动重排 import/module，edition 为 2024。Rust 文件、模块和函数使用 `snake_case`，类型使用 `PascalCase`，常量使用 `SCREAMING_SNAKE_CASE`。公开 API 和复杂逻辑应保留简短中文说明，避免无意义注释。新增命令行参数时，优先放在 `main.rs` 的 clap 定义中，并在 README 与测试中同步体现。

## 测试规范

测试文件按功能拆分，例如 `tests/test_exclude.rs`、`tests/test_color_and_options.rs`。测试函数使用 `test_*` 命名，并用 `tempfile` 创建临时目录，避免依赖开发者本机路径。CLI 行为测试使用 `assert_cmd::cargo::cargo_bin!("tree-cli")`。涉及输出格式、颜色、过滤、深度限制或错误处理的改动必须补充集成测试；涉及性能路径的改动应运行相关 `benches/`。

## 提交与 Pull Request 规范

历史提交多使用中文说明，并常见 `chore(deps): ...`、`dep: ...` 等 Conventional Commits 风格，可继续采用 `type(scope): 摘要`，例如 `fix(filter): 修复排除目录匹配`。PR 应包含变更摘要、测试命令及结果、关联 issue；若 CLI 输出发生变化，请附前后命令示例或终端输出。提交前至少运行 `cargo fmt --all -- --check`、`cargo clippy --all-targets --all-features -- -D warnings` 和 `cargo test`。

## 安全与配置提示

不要提交 `target/`、本机 IDE 状态或包含绝对路径的临时文件。修改依赖时同时提交 `Cargo.toml` 与 `Cargo.lock`，并留意 CI 的 `security_audit`。

## 项目记忆（memory-bank）

动手改代码前先读 [`memory-bank/README.md`](memory-bank/README.md)，它是项目长期记忆的入口。

四层结构与写入规则：

- **共识层**（`00-project.md`、`1X-*.md`）：项目定位与分领域编码约定，改写走 PR review，冲突必须人工对齐
- **任务层**（`active/<branch>.md`）：当前分支在做什么、验收标准，随手改
- **个人层**（`journal/<dev>.md`）：会话日志，**只追加、禁改历史、段尾留空行**（配了 `merge=union` 自动合并）
- **归档层**（`archive/YYYY-MM/`）：已完成任务的决策记录，写完不再动

`1X-*.md` 在 frontmatter 里声明 `paths`，配合 `.claude/hooks/inject-memory-bank.py`
按代码路径自动注入；在 Pi / Grok / Cursor 等不支持 hook 的环境下，请按
`memory-bank/README.md` 的路径映射表人工查阅。

**不要把自动生成的汇总表写进 memory-bank**——派生数据必然冲突且冲突没有信息量。

`00-project.md` 的「已知文档偏差」一节记录了 `README.md` / `CLAUDE.md` 与代码不一致之处，**以代码为准**。
