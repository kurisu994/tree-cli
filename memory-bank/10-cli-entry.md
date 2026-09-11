---
name: 10-cli-entry
description: CLI 参数定义、颜色决策与库模块导出约定
paths:
  - "src/main.rs"
  - "src/lib.rs"
---

# CLI 入口约定

约束 `src/main.rs`（二进制入口）与 `src/lib.rs`（库导出面）。

## 参数定义

所有命令行参数集中在 `Args` 结构体，用 clap derive，**不要**在别处分叉第二套解析。

| 短 / 长 | 字段 | 默认值 | 语义 |
|---|---|---|---|
| `-a` / `--all` | `show_all` | `false` | 含隐藏文件 |
| `-C` / `--color` | `color_on` | `false` | 强制彩色 |
| `-N` / `--no-color` | `color_off` | `false` | 强制无色 |
| `-s` / `--human-readable` | `size` | `false` | 显示文件大小 |
| `-P` / `--pattern` | `include_pattern` | `None` | 仅显示匹配项 |
| `-E` / `--exclude` | `exclude_pattern` | `None` | 排除匹配项 |
| `-L` / `--level` | `max_level` | `usize::MAX` | 遍历深度上限 |
| — | `dir`（位置参数） | `"."` | 起始目录 |

新增选项的完整改动面：

1. `Args` 加字段（附英文 doc 注释，clap 直接用作 help 文本）
2. `Config` 加字段并在 `main` 的构造处赋值
3. `README.md` 的选项表补一行
4. `tests/` 补集成测试（涉及输出格式的改动必须补）

**注意**：`Args` 的字段注释是英文，而项目其余注释是中文——这是刻意的，
因为 clap 会把它们直接渲染成 `--help`，保持英文以贴合 CLI 惯例。不要「顺手统一」成中文。

## 颜色决策

颜色**不作为** `Config` 字段传递（历史上的 `Config.colorful` 已移除）。流程是：

```rust
let choice = if color_on { Always } else if color_off { Never } else { Auto };
let mut out = AutoStream::new(std::io::stdout(), choice);
```

`Auto` 由 `anstream` 综合 TTY、`NO_COLOR`、`CLICOLOR`、`CLICOLOR_FORCE` 等环境变量判断。

由此推出两条硬约束：

- **终端相关逻辑只在 `main.rs` 出现**。下层模块一律 `W: Write` 泛型化，不允许直接
  `println!` / `stdout()`。测试正是靠传 `&mut Vec<u8>` 来断言 ANSI 序列的。
- `anstyle` 只负责生成样式，**不要**在 `symbol.rs` 之外引入第二套颜色判断，
  也不要手工写 `\x1b[` 转义序列。

`-C` 与 `-N` 同时出现时 `-C` 优先（`if/else if` 顺序决定）。若要改成互斥报错，
需同步改测试。

## 错误处理

当前风格是「**快速失败**」，不做优雅降级：

- glob 编译失败 → `expect("include_pattern is not valid")` panic
- 遍历失败 → `expect("execution failure")` panic
- 唯一被容忍的错误是单个文件 `metadata` 读取失败，降级输出 `[Error File]`

这是小工具的有意取舍（与 GNU `tree` 一致），**不要**擅自改成 `Result` 冒泡——
会牵动 `DirTree::print_folders` 的签名和全部调用点。若要改，先提方案。

## 库导出面

`src/lib.rs` 只做 `pub mod` 声明，不写逻辑。基准测试和集成测试通过库目标
`tree_cli` 访问内部模块，因此：

- 新增模块必须在此登记，否则 benches 无法引用
- 模块内部的测试辅助函数若被 benches 复用，需 `pub` 而非 `#[cfg(test)]`

当前导出：`core`、`file_iterator`、`filter`、`symbol`。

## 已知问题

`writeln!(out, "\n{} directories, {} files", ...)` 用 `unwrap()` 吞掉 stdout 写入错误
（如管道被下游提前关闭时的 `EPIPE`）。属已知容忍项，改动时保持现状或统一处理，
不要只在这一处加 `?` 造成风格分裂。
