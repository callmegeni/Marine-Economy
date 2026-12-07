# 数智蓝海 · Marine Economy

《数智蓝海——基于多源异构大数据融合与可解释机器学习的广东省海洋交通运输业发展趋势预测及智能预警平台》

> 本文件是 **main 分支的公共说明**，由执行经理 M 维护。
> 各开发分支根目录的 `README.md` 是岗位看板，与 main 的公共 README 冲突时以本文件为准。

## 1. 项目背景

广东省是海洋经济与港口运输大省。项目拟围绕**海洋交通运输业**，融合官方统计数据、企业经营活动、招投标、专利与招聘等多源异构数据，构建可复现、可解释的趋势预测与风险预警平台。

当前处于 **S1（第 1—2 天）：项目初始化与可行性验证**。S2 及以后阶段尚未获得授权，不得提前实施。

## 2. 研究问题

- 核心目标：预测**广东省港口货物吞吐量**未来 1—3 个月的趋势。
- 候选先行指标：招投标数量/金额、专利数量、招聘数量、涉海企业数量等（可用性待 S1 实测）。
- 风险预警：在预测基础上给出风险等级与原因，阈值仅允许在训练/验证期标定。

> 正式赛题、产业口径与 AI 使用要求待项目所有者提供并核实。在核实前，所有结论均为**待验证假设**。

## 3. 目标与原则

1. **真实**：数据、来源、实验与精度必须可核验；禁止伪造。
2. **可复现**：每条结论附带复现命令、环境与测试证据。
3. **可解释**：模型输出需能说明驱动因素与不确定性。
4. **工程完整**：数据、算法、平台三层可独立运行并可集成。

## 4. 总体架构

```
┌──────────────────────────────────────────────────────────────┐
│  前端 Vue 3 + TypeScript + ECharts（产业总览/企业画像/       │
│  先行指标/趋势预测/风险预警）                                 │
└───────────────────────────┬──────────────────────────────────┘
                            │ HTTP /api/v1
┌───────────────────────────▼──────────────────────────────────┐
│  FastAPI 后端（health / overview / enterprises / indicators / │
│  features / forecasts / warnings / model-metrics）            │
└───────────────┬──────────────────────────────┬───────────────┘
                │                              │
      ┌─────────▼─────────┐          ┌─────────▼─────────┐
      │  MySQL 指标/企业库 │          │ 模型产物与预测 JSON │
      └─────────▲─────────┘          └─────────▲─────────┘
                │                              │
      ┌─────────┴─────────┐          ┌─────────┴─────────┐
      │ 采集 + Spark ETL   │  ──────► │ 特征/训练/评估/预测 │
      └───────────────────┘          └───────────────────┘
```

## 5. 目录结构

| 路径 | 用途 |
| --- | --- |
| `config/` | 配置模板（不含真实凭据） |
| `data/raw` `interim` `processed` `sample` | 数据分层；原始数据默认不入库 |
| `crawler/` | 采集与解析脚本 |
| `spark_etl/` | PySpark 清洗与特征加工 |
| `database/schema/` | MySQL 建表与迁移脚本 |
| `models/{features,training,evaluation,forecasting,warning}` | 特征、训练、评估、预测、预警 |
| `backend/` `frontend/` | FastAPI 服务与 Vue 应用 |
| `scripts/` | 一键运行与运维脚本 |
| `tests/{data,models,backend,frontend}` | 分层测试 |
| `contracts/` | 数据/模型/接口契约（v0.1） |
| `docs/` | 章程、需求、架构、路线图、规范、决策、风险与报告 |
| `docs/tasks/S1/` | 三份权威任务书 |
| `docs/reports/S1/` | 各岗位与经理阶段报告 |

## 6. 角色与协作

| 角色 | 分支 | 技术栈 | 授权目录 |
| --- | --- | --- | --- |
| M 执行经理 | `main` | Git、集成与验收 | 公共规范、契约、`docs/`、main 集成 |
| A 数据工程师 | `feature/data-engineering` | Python、Requests/Scrapy、Spark、MySQL | `crawler/` `spark_etl/` `database/` `data/` `tests/data/` |
| B 算法工程师 | `feature/algorithm-modeling` | Pandas、SciPy、SARIMA、XGBoost/LightGBM、SHAP | `models/` `tests/models/` |
| C 全栈工程师 | `feature/platform-system` | FastAPI、Vue 3、TypeScript、ECharts | `backend/` `frontend/` `tests/backend/` `tests/frontend/` |

协作流程：

1. 开发者在各自分支/worktree 完成工作，提交并推送自己的分支。
2. 通知 M 检查差异与测试。
3. M 按任务 cherry-pick 业务提交到 main，测试通过后推送。
4. 开发者 `git fetch origin && git merge origin/main` 同步，禁止重写远程历史。
5. 未经 M 验收，任何人不得直接向 main 推送。

详见 `docs/DEVELOPMENT_RULES.md` 与 `AGENTS.md`。

## 7. 路线图（仅 S1 已授权）

| 阶段 | 时间 | 内容 |
| --- | --- | --- |
| S1 | 第 1—2 天 | 初始化与可行性验证 |
| S2 | 第 3—7 天 | 核心模块与数据采集 |
| S3 | 第 8—11 天 | 数据治理与模型初步集成 |
| S4 | 第 12—14 天 | 预测预警与系统功能 |
| S5 | 第 15—17 天 | 优化、创新实验与性能评价 |
| S6 | 第 18—19 天 | 联调测试与报告 |
| S7 | 第 20—21 天 | 交付与答辩 |

## 8. 运行方法

各模块的运行方法由对应负责人在模块 README 中给出。公共环境基线见 `requirements.txt`。

```bash
# 1. 创建虚拟环境（Python 3.10+）
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt

# 2. 配置环境变量（复制模板，不要提交真实值）
copy .env.example .env

# 3. 运行测试（示例）
python -m pytest tests -q
```

> S1 阶段仅保证骨架与最小链路可运行，不承诺完整业务功能。

## 9. 当前阶段与风险

- 阶段：S1 初始化与可行性验证。
- 已知风险：核心指标可获得性、企业数据合规性、样本长度不足、多源口径不一致、赛题信息未定。
- 风险登记与应对见 `docs/RISKS.md`；技术决策见 `docs/DECISIONS.md`。

## 10. 文档索引

`docs/PROJECT_CHARTER.md` · `docs/REQUIREMENTS.md` · `docs/ARCHITECTURE.md` · `docs/ROADMAP.md` · `docs/DEVELOPMENT_RULES.md` · `docs/DATA_SOURCES.md` · `docs/DECISIONS.md` · `docs/RISKS.md`

契约：`contracts/data_contract.md` · `contracts/model_contract.md` · `contracts/api_contract.md`
