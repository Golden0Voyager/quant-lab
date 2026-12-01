# Handoff Baton

- **更新时间 / 上一棒工具**：2026-12-01 / QoderCN
- **当前分支**：`main`
- **基准 commit**：`main @ 7d8be9f`
- **当前任务**：文档统一（AGENTS/CLAUDE/HANDOFF/TASKS 未提交）；无在途代码

## 1. 已完成

- 初始 `AGENTS.md` 已建立（`7d8be9f`）。
- `AGENTS.md` 已补充 v2 六层架构、命令、项目规则与工具配置。
- `CLAUDE.md` 已从 136 行副本改为 `@AGENTS.md` 指针。

## 2. 当前卡点 / 待办

- 上述文档改动仍在工作树，待按一文件一 commit 提交并开 PR。
- 当前没有已授权的代码任务。

## 3. 已证伪 / 不要重复

- v2 是唯一新代码入口；根目录 legacy 文件（`analyst_*.py`、`main.py`、`valuation_analyzer.py`）已冻结，不要在其上开发。
- `cache/`、`all_stock_data/`、`Report/` 不进 Git。
- 改数据源后要清 `stock_base` / `extended` 缓存，否则会复用旧数据。

## 4. 下一棒精确指令

1. 先读 `AGENTS.md`、`TASKS.md` 和本文件。
2. 只做文档提交时，按一个文件一个 commit，PR + CI 后合入。
3. 做 v2 代码时，只用 `uv run`，测试范围 `tests/v2/`，不要碰 legacy。

## 5. 固定约定

- 本文件覆盖写，≤100 行；任务看板是 `TASKS.md`。
- `.superpowers/sdd/` 是工具产物，不是 handoff。
