# Memory Bank — tree-cli

项目的长期记忆。**开工前读本文件，按路径映射表查阅对应规范。**

四层结构（完整方法论见 `~/develop/Agent/rules/memory-bank.md`）：

| 层 | 文件 | 内容 | 写入规则 |
|---|---|---|---|
| 共识 | `00-project.md`、`1X-*.md` | 项目定位与编码约定 | **改写**，改动走 PR review |
| 任务 | `active/<branch>.md` | 当前分支在做什么、验收标准 | 随分支走，随手改 |
| 个人 | `journal/<dev>.md` | 会话日志、踩过的坑 | **只追加，禁改历史**，段尾留空行 |
| 归档 | `archive/YYYY-MM/` | 已完成任务的决策记录 | 写完不再动 |

## 索引

| 文件 | 说明 |
|---|---|
| `00-project.md` | 必读开篇：项目定位、领域语言、技术栈、模块地图、**已知文档偏差** |
| `active/main.md` | 当前分支状态与候选待办 |

## 路径映射表

> 本表由各文件 frontmatter 的 `paths` 抽取生成，不要手写。
> 重新生成见文末命令。

| 规范文件 | 说明 | 命中路径 |
|---|---|---|
| `10-cli-entry.md` | CLI 参数定义、颜色决策与库模块导出约定 | `src/main.rs` `src/lib.rs` |
| `11-traversal.md` | 目录遍历、过滤谓词与结果顺序的约定 | `src/file_iterator.rs` `src/filter.rs` |
| `12-render.md` | 树形前缀符号、颜色、大小格式化与文件名净化的约定 | `src/core.rs` `src/symbol.rs` |
| `20-testing-bench.md` | 单元/集成测试与 Criterion 基准的写法约定 | `tests/**` `benches/**` |
| `21-build-ci.md` | 依赖管理、rustfmt 配置与 GitHub Actions 流水线约定 | `Cargo.toml` `rustfmt.toml` `.github/workflows/**` |

`00-project.md` 不带 `paths`，作为开篇必读，不参与自动注入。
**改这几个文件之外的代码（如 `README.md`、`CHANGELOG.md`）没有对应规范，属正常。**

## 自动注入（平台差异）

| 平台 | 支持 | 机制 |
|---|---|---|
| Claude Code | ✅ | `.claude/settings.json` 挂 PostToolUse + SessionStart，事后注入 |
| Codex / OpenCode | ❌ 未安装 | 本项目只有 `.claude`，如需可跑 `install_hook.py --platforms=codex,opencode` |
| Pi | ❌ | 扩展只走会话级注入，工具事件无法回传上下文 |
| Grok / Cursor | ❌ | 无路径触发注入机制 |

**在 Pi / Grok / Cursor 里工作时，按上表人工查阅对应规范**，不要指望自动注入。

注入行为：同一份规范每个会话只注入一次；文件内容变化后重新注入；
`/clear` 与 `/compact` 后重置。

## 三条红线

1. **`journal/` 只能追加**，且每段结尾留一个空行。`merge=union` 是逐行取并集，
   不留空行两人的条目会黏成一行。
2. **不要往这里放自动生成的汇总表**（「当前活跃任务一览」之类）。
   派生数据必冲突，源数据在 `active/` 与 `journal/` 里，随时能重建。
3. **共识层改动走 PR**。冲突了不要 `--ours` 硬合——那说明两人对约定的理解分叉了。

## 维护

新增或修改 `1X-*.md` 后：

1. `wc -m` 核对，**单份 < 9,000 字符**（超了按领域拆分，不要靠截断）
2. 用 hook 模拟输入实测 `paths` 能命中（示例见下）
3. 重新生成本文映射表

```bash
# 实测注入（把 <FILE> 换成真实源码路径）
R=$(pwd); printf '{"tool_name":"Read","tool_input":{"file_path":"%s/<FILE>","cwd":"%s","session_id":"t","hook_event_name":"PostToolUse"}' "$R" "$R" \
  | python3 .claude/hooks/inject-memory-bank.py

# 重新抽取路径映射表
python3 -c "
import pathlib,re
for md in sorted(pathlib.Path('memory-bank').glob('*.md')):
    t=md.read_text(encoding='utf-8')
    if not t.startswith('---'): continue
    fm=t[3:t.find(chr(10)+'---',3)]
    d=re.search(r'^description:\s*(.+)\$',fm,re.M)
    p=re.findall(r'^\s*-\s*[\"\']?([^\"\'\n]+)[\"\']?\s*\$',fm,re.M)
    if p: print(f'| \`{md.name}\` | {d.group(1) if d else \"\"} | ' + ' '.join('\`'+x+'\`' for x in p) + ' |')
"
```

hook 会按 frontmatter 自动发现新规范文件，**无需改动 hook 或 `settings.json`**。

```bash
# 本地等价物：装 hook
python3 ~/.pi/agent/skills/memory-bank-generation/scripts/install_hook.py . --platforms=claude --skeleton
```
