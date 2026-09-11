---
name: 11-traversal
description: 目录遍历、过滤谓词与结果顺序的约定
paths:
  - "src/file_iterator.rs"
  - "src/filter.rs"
---

# 遍历与过滤

约束 `src/file_iterator.rs`（`FileItem` / `FileIterator`）与 `src/filter.rs`
（`FilteredIterator`）。这两层是性能敏感路径，改动前后建议跑 `cargo bench --bench regression_simple`。

## 顺序契约（最容易踩坑）

输出顺序由三处配合决定，**单改任何一处都会打乱整棵树**：

1. `read_dir` 结果排序：`sort_by_key(|b| std::cmp::Reverse(b.file_name()))` —— 逆序
2. 逆序 push 进 `VecDeque`
3. `next()` 用 `pop_back()` 取出

逆序入队 + 尾端弹出 = **最终按文件名升序**。这是稳定排序（不是 `unstable_by`，
`CLAUDE.md` 此处的描述有误）。

排序键是 `OsString`（`file_name()` 原样），不是 `&str`。因此：

- 非 UTF-8 文件名也参与排序，不会 panic
- 大小写敏感度取决于平台字节序，与 `LC_COLLATE` 无关
- **不要**换成 `file_name.to_str()` 再排——会在非法 UTF-8 上丢条目

随后 `entries.first_mut()` 把**第一个**元素的 `is_last` 置 `true`。由于是升序序列，
第一个即首行，而树形渲染按「末位」画 `└──`，所以这个赋值实际标记的是**最后一个被弹出的兄弟**。
改排序方向时必须同步复核这段，否则 `├` / `└` 会全部画反。

## `is_last` 的真实语义

`FileItem::is_last` 不是「在目录列表中的位置」，而是「**在本层弹出序列中是否最后出场**」。
`DirTree::cal_symbol_switch` 会把它取反后写入 `symbol_switch_list`——存的是
「**后面还有兄弟吗**」。两者语义相反，读代码时注意。

`FileItem::is_dir()` 在 `metadata` 失败时返回 `false`（当文件处理），
不返回 `Result`，**不要**改成 `Result<bool>`：它被 `filter` 和 `iterator` 以谓词形式大量调用。

## 过滤三阶段

判定顺序固定，**先排除后包含**，判定对象是**文件名的最后一段**（不是完整路径）：

```rust
if !show_hidden && name.starts_with('.') { return false; }  // 1. 隐藏
if is_glob_excluded(name) { return false; }                 // 2. -E 排除
if is_dir { true } else { is_glob_included(name) }          // 3. -P 包含（仅对文件）
```

关键点：

- **目录永远不受 `-P` 约束**，否则无法下钻。只有文件被 `-P` 过滤。
- `-E` 对目录和文件都生效；命中目录时不 `push_dir`，整棵子树被剪掉（这是剪枝，不是逐项过滤）
- 隐藏判定只看名字首字符 `.`，`-a` 关闭该检查
- 谓词只拿到 `file_name`，不拿完整路径。因此 `-P "src/*.rs"` 这类**带路径的模式匹配不到任何东西**。
  这是相对 GNU `tree` 的已知差异，未做支持；若要支持需改为传相对路径。

`Config.show_all` 内部字段名与 CLI 的 `--all` 不同，`FileIterator` 存为 `show_hidden`。
两个名字指同一件事，各自沿用即可。

## `FilteredIterator` 的空目录剔除

目的：`-P` 让某目录下文件全被过滤时，不输出一个空目录框。

机制是**一层延迟缓存**：目录先进 `cache` 不下发；遇到文件时把缓存前缀一次性倒出，
文件本身暂存 `next_item` 延后一拍。`remove_empty_directories_from_cache` 在遇到
层级更深的项时弹出缓存尾部——即「该目录下面确实有东西」，于是它得以保留。

因此：

- `cache` / `next_item` 是**实现细节**，不要为了「简化」把延迟去掉，会破坏空目录剔除
- `skip_filter()` 是旁路开关，`DirTree::get_iterator` 在 **`include_glob.is_none()` 时启用**，
  即没有 `-P` 就不做空目录剔除（因为此时不可能出现空目录）。注意判定条件是
  `include_glob`，**`-E` 不触发** skip。
- 新增过滤能力时想清楚归属：**谓词级**（逐项判断，放 `file_iterator`）还是
  **结构级**（需要看前后项，放 `filter`）。放错位置会破坏流式语义。

## 内存与性能约束

- 遍历是 **BFS + 流式**，`VecDeque` 只持有「本层已展开、尚未弹出」的条目，
  不预加载整棵树。**禁止**为了排序方便改成「先收集全部再输出」。
- `push_dir` 里的 `dir_entries.collect()` 会把**单层**条目全部读入内存用于排序，
  这是可接受的（单层通常有限），但不要把它扩大成跨层缓存。
- `Config` 中的 `GlobMatcher` 通过 `clone()` 传入 `FileIterator`。
  `GlobMatcher` 是 `Arc` 包裹，clone 廉价——不要为了「省一次 clone」改成引用，
  会给 `FileIterator` 引入生命周期参数并污染 `FilteredIterator`。
- 目录读取失败（权限等）走 `eprintln!` 到 stderr 并**跳过该目录**，不中断整体输出。
  错误信息保持中文格式 `错误：无法读取目录 {path}：{err}`，与项目其余中文错误信息一致。
