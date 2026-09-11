---
name: 12-render
description: 树形前缀符号、颜色、大小格式化与文件名净化的约定
paths:
  - "src/core.rs"
  - "src/symbol.rs"
---

# 树形渲染与输出

约束 `src/core.rs`（`DirTree` 编排与统计）与 `src/symbol.rs`（符号、颜色、大小、净化）。

## 前缀算法

`symbol_switch_list: Vec<bool>` 是深度栈，每项含义为「**该层后面还有兄弟**」。
`cal_symbol_switch` 三步：

```rust
while list.len() > level { list.pop(); }   // 1. 回溯，砍掉更深的层
if level > list.len() { list.push(true); } // 2. 进入新层
list.last_mut() = !is_last;                // 3. 本层写入「非末位」
```

第 3 步的**取反**是唯一容易写错的地方：`is_last == true` 存 `false`，
渲染时 `false` 才画 `└──`。改动 11-traversal 的 `is_last` 语义时必须回来同步这里。

`set_line_prefix` 输出格式（`HOR` 重复两次 + 一个空格）：

- 中间层：`"│   "` 或 `"    "`（1 符号 + 3 空格）
- 末层：`"├── "` 或 `"└── "`

前缀通过 `prefix.clear()` 复用同一个 `String` 跨行累积——**不要**改成每行新建 `String`，
这是热路径上的刻意的分配优化。

符号常量 `HOR`/`CRO`/`VER`/`END`/`SPACE` 是 `pub const char`，测试直接断言其值。
**不要**改成字符串常量或内联字面量，会连带改掉 `symbol.rs` 的一批测试。

## 颜色约定

| 目标 | 颜色 | 条件 |
|---|---|---|
| 目录 | `AnsiColor::BrightBlue` | `metadata.is_dir()` |
| 可执行文件 | `AnsiColor::BrightRed` | Unix 且有任一执行位 |
| 普通文件 | 无样式 | 其余 |
| 文件大小标注 | `AnsiColor::BrightBlack` | `config.size && is_file()` |

`print_path` 的输出片段顺序固定：**文件名 → 大小**。大小格式为 ` [{size}]`
（前导空格在括号外）。

**颜色判断与写入分离**：`write_color` 无条件写出 ANSI SGR 序列，实际是否着色由上层
`anstream::AutoStream` 依据 `ColorChoice` 决定，非彩色场景下转义码被 `anstream` 剥离。
因此：

- `symbol.rs` 里**不许**出现 `is_terminal()` / `NO_COLOR` 之类的判断，那是 `main.rs` 的事
- 单元测试用裸 `Vec<u8>` 作 writer 即可断言 ANSI 存在（不会被剥离），
  这依赖上面这条约定成立，别破坏它
- `write_color` 的 reset 用 `{style:#}`（`Style` 的 `Display` 提供），
  不要手写 `"\x1b[0m"`

## 代码组织上的坑

`symbol.rs` 现有 15 个 `#[test]`，其中若干断言**格式字符串本身**（如
`"│       ├── "` 的精确空格数）。改动 `set_line_prefix` 前先看测试，
那批用例实际充当了格式规格说明。

## 文件名安全（`sanitize_file_name`）

Unix 文件名可含除 `/` 和 NUL 外的任意字节，包括 ESC。原样写入终端可被利用伪造/隐藏输出。
对策：把 **C0、DEL、C1 控制字符**全部替换为 `?`，对齐 GNU `ls` 默认行为。

实现要求：

- 返回 `Cow<'_, str>`；**无控制字符时返回 `Cow::Borrowed`，零分配**。
  这是热路径，不要退化成无条件 `String`
- 判定用 `char::is_control()`（覆盖 Unicode Cc 类），不要只判 ASCII < 0x20
- 净化在 `print_path` **和** `core.rs` 的 `[Error File]` 分支各调用一次——
  两处都是把不可信文件名写向终端的位置。新增任何直接输出文件名的地方都必须净化，
  **这是安全边界，不是可选的格式化**。
- 测试断言了「普通文件名/中文名走 Borrowed 分支」，别用 `to_string()` 抹掉这个特性

## 统计

`DirSummary` 只统计**被输出的条目**：`num_folders` 在遍历中累加后
`saturating_sub(1)` 扣掉根目录，`num_files` 直接累加。因此：

- 被 `-P` / `-E` / `-L` 剪掉的条目不计入
- `saturating_sub` 而非 `- 1` 是为了空目录场景不 underflow（计数器是 `usize`）
- 输出格式固定为 `\n{n} directories, {n} files`（前导换行分隔正文与统计），
  集成测试依赖这个字符串，改动需同步测试

`DirTree` 泛型参数是 `<W: Write>`，输出流由 `main.rs` 注入。
**不要**在 `core.rs` 里直接使用 `stdout()` 或 `println!`。
