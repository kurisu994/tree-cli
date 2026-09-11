# journal: kurisu

> 只追加，禁改历史。每段结尾留一个空行（`.gitattributes` 里配了 `merge=union`，
> 不留空行会把两人相邻的条目黏成一行）。

## 2026-09-11 建立记忆银行

对 tree-cli 做了一次从零初始化：项目此前没有 `memory-bank/`，且不存在旧版
6 枢纽文件（`projectbrief.md` / `activeContext.md` / `progress.md` 都查过，均无），
所以走的是 init 而非 migrate。

采集过程中读完了全部 6 个源文件（1405 行）和 `README.md` / `CLAUDE.md` / `AGENTS.md` /
`Cargo.toml` / `rustfmt.toml` / `ci.yml`。切了 5 份规范：

- `10-cli-entry` → `src/main.rs`, `src/lib.rs`
- `11-traversal` → `src/file_iterator.rs`, `src/filter.rs`
- `12-render` → `src/core.rs`, `src/symbol.rs`
- `20-testing-bench` → `tests/**`, `benches/**`
- `21-build-ci` → `Cargo.toml`, `rustfmt.toml`, `.github/workflows/**`

切分维度按代码位置而不是篇幅，所以 `core.rs` 归渲染而非遍历——它和 `symbol.rs`
共享「把条目变成一行输出」这件事，而 `file_iterator` + `filter` 是纯粹的数据生产。

顺手挖出 6 处文档与代码不一致，都记进 `00-project.md` 了，其中两条比较值得注意：

- `CLAUDE.md` 说排序用 `unstable_by`，实际是稳定的 `sort_by_key(Reverse(...))`。
  逆序入队 + `pop_back` 才拼出升序，这个组合很容易在重构时被打散。
- `config/config.toml` 是 rsproxy.cn 的 cargo registry 镜像配置，被当成项目配置提交了。
  没有代码引用它，但它确实会影响别人的 cargo 行为，所以没动，只在 active 里挂了个待办。

没跑 `cargo test`——本次是纯文档任务，事实从源码与配置直接读取，够用即停。
`paths` glob 的实测验证放在下一步做（hook 装好后模拟输入）。
