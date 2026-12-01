# AGENTS.md — Quant Lab 项目规范

## 🔁 跨 Harness 接力（强制）

- 开工先读 `HANDOFF.md` / `TASKS.md`（若存在）；缺失则按需创建，至少包含当前 commit、任务、卡点、已证伪路径、下一棒。
- 收工覆盖 `HANDOFF.md`（≤100 行），更新 `TASKS.md`；详细证据写 `docs/YYYY-MM-DD-*.md`。
- 不把任务进度写进本文件。

## ⚠️ 环境约束（强制）

- **包管理器**：只用 `uv`；安装依赖用 `uv sync`，新增依赖用 `uv add <pkg>`，禁止 `pip` / `python -m pip`。
- **运行脚本**：`uv run python <script>.py`（禁止直接 `python`）。
- **凭据**：不读取、不输出、不修改 `.env` 或任何 API Key 文件。

## 🧠 核心业务逻辑与隔离

- **双轨迁移**：新工作全部进入 v2 `quant_lab/core/`；根目录 legacy 文件（`analyst_*.py`、`main.py`、`valuation_analyzer.py`）已冻结，计划在 Phase 9 删除。
- **数据源**：深度依赖 AkShare 获取 A 股数据；除非明确要求美股，否则优先 AkShare。
- **数据安全**：`cache/`、`all_stock_data/` 严禁提交 Git；`Report/` 仅本地保存。
- **共享库**：只读/写 `quant_data/quant_core.db` 时遵守只读或临时库约定；不要做 schema 实验。

## 🚀 常用命令

```bash
uv sync
uv run pytest tests/v2/ -q
uv run pytest tests/v2/pipeline/test_steps.py -q
uv run ruff check quant_lab/core/ tests/v2/
uv run mypy quant_lab/core/
uv run python main.py --list my --analysis-mode deep
uv run python main.py --batch-valuation "stock1,stock2" --yes
```

## 🏗️ v2 架构（6 层）

```text
quant_lab/core/
├── schemas/      # Pydantic 输出契约（StockAnalysis / FundAnalysis / IndexAnalysis）
├── llm/          # LLMClient Protocol + factory + 模型目录
├── net/          # session 工厂 + DNS IPv4 强制 + 重试
├── data/         # DimensionFetcher Protocol + sources/ + dimensions/
├── pipeline/     # PipelineStep ABC + 6 steps + runner + builders
└── memory/       # 占位（Phase 7）
```

单股分析流水线：

```text
FetchDataStep → EvaluateSignalsStep → BuildPromptStep → InvokeLLMStep → SaveReportStep → StoreMemoryStep
```

- `FetchDataStep` 调用 `aggregate(symbol, stock_name)`，串行运行 17 个 `DimensionFetcher`。
- `EvaluateSignalsStep` 评分 17 类信号；`signal_score >= 3` 触发深度分析。
- `BuildPromptStep` 根据 `need_deep_analysis` 选择 worker（~300 字）或 brain prompt。
- `InvokeLLMStep` 通过 `create_client()` 创建客户端；深度分析自动切 `deep_model`。
- `SaveReportStep` 写 `Report/YYMMDD/`，并尝试转 PDF。
- builders：`build_auto_pipeline()`、`build_deep_pipeline()`、`build_fast_pipeline()`。

### 数据层

- `DimensionFetcher` 是 Protocol：`fetch(symbol, stock_name, **kwargs) -> dict`。
- `@safe_fetch` 捕获异常并返回 `{"_error": ..., "_dimension": ...}`，聚合器不崩。
- `aggregate()` 给 `SupportResistanceFetcher` 注入上游价格/MA/BOLL。
- sources 按外部 API 拆分（eastmoney / xueqiu / sina / tencent / baidu），不按业务维度拆。

### 网络与 LLM

- `make_china_session()`：`trust_env=False`、无代理、浏览器 UA、重试。
- `make_yahoo_session()`：注入 Clash 代理 `http://127.0.0.1:7897`。
- `prefer_ipv4_for_host()`：EastMoney 强制 IPv4。
- `create_client(provider, model)` 是 LLM 唯一入口；`ModelCatalog` 是模型白名单；结构化输出失败时回退 free text。

## 📏 项目规则

1. 任何信号/分析输出必须带 `[0, 1]` 的 confidence。
2. 信号必须标注触发源（如 `Source: AkShare K-line`、`Source: Volume Spike`）。
3. 核心公式只放在 `analyst_base.py`，不要散落到 UI/IO。
4. 保护 `all_stock_data/`：不修改、不删除。
5. 写新读取逻辑前先查 `cache/`，避免重复 API 调用。
6. A 股优先 AkShare；除非明确要求 Yahoo Finance（美股）。
7. 批量抓取必须加随机 sleep，避免 IP 封禁。

## ⚙️ 工具配置

- **Ruff**：`line-length = 100`，Python 3.12，规则 `E/F/I/N/W/UP/B/C4/SIM`，忽略 `E501`。
- **Mypy**：`disallow_untyped_defs = true`，只检查 `quant_lab/core/`（legacy 历史类型错误太多）。
- **Pytest**：`testpaths = ["tests/v2"]`，`pythonpath = ["."]`。
- **代理**：Clash `127.0.0.1:7897` 由 `.zshrc` 注入。

## 🗂️ 缓存与输出

- SQLite 缓存：`cache/quant_cache.db`
- 报告：`Report/YYMMDD/`
- 自选股：`watchlists.json`（`my` / `dad` / `erin`）

## 🔁 K 线 Fallback

1. EastMoney `ak.stock_zh_a_hist()` → `push2his.eastmoney.com`（不稳定）
2. Sina `ak.stock_zh_a_daily()` → 需要 `sh` / `sz` 前缀（如 `sz002594`）
3. Tencent `ak.stock_zh_a_hist_tx()` → 同前缀格式，无 volume 列

## ⚠️ 重要提示

- 改数据源后清掉 `stock_base` / `extended` 缓存，否则流水线复用旧数据。
- `md2pdf_tool` 是可选软依赖（不在 `pyproject.toml`）；`SaveReportStep` 已处理缺失。
- v2 尚未接进 `main.py`（Phase 6）；端到端测试直接用 builder + `PipelineRunner`。

## Git Workflow 与规范

- **一文件一提交**：严禁多文件打包在一个 commit；commit message 中英双语，英文在前、中文在后。
- **New Feature 流程**：建议走 `/git-feature`（`/git-feature start` 创建分支，`/git-feature done` 推送/PR/合入/清理）。
- **分支规范**：禁止直接在 `main` 开发；使用 `feat/*`、`fix/*`、`refactor/*`、`docs/*` 等分支。
