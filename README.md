# 岗位看板 · A 数据工程师

> 本文件是 `feature/data-engineering` 分支的岗位看板，由执行经理 M 维护。
> 公共说明以 main 分支 `README.md` 为准；任务权威版本见 `docs/tasks/S1/DATA.md`。
> 业务提交不得修改本文件。

## 1. 项目背景

《数智蓝海——基于多源异构大数据融合与可解释机器学习的广东省海洋交通运输业发展趋势预测及智能预警平台》。

项目暂定研究广东省海洋交通运输业，优先预测**港口货物吞吐量未来 1—3 个月趋势**并做风险预警。正式赛题、产业口径与 AI 使用要求待所有者提供并核实。

## 2. 你的角色

- 角色：A 数据工程师
- 分支：`feature/data-engineering`
- 工作目录：`C:/Users/suhang/Projects/marine/marine-data`（独立 worktree）
- 技术栈：Python、Requests/Scrapy、PySpark、MySQL、HDFS（按需）
- 当前阶段：**S1（第 1—2 天）数据可行性验证**
- 授权范围：S1。未收到正式指令不得开展 S2。

## 3. 开始前必读

1. `AGENTS.md`（协作规则）
2. `README.md`（公共说明）
3. `contracts/data_contract.md`（数据契约 v0.1）
4. `docs/DEVELOPMENT_RULES.md`
5. `docs/tasks/S1/DATA.md`（任务权威版本）

先核对分支：`git status` 与 `git branch --show-current` 应分别为干净、`feature/data-engineering`。

## 4. 任务（S1）

| 编号 | 任务 | 交付 |
| --- | --- | --- |
| A-S1-01 | 数据源实测 | 来源表（URL/覆盖/频率/限制/实测结果/证据） |
| A-S1-02 | 核心指标验证 | 广东省港口货物吞吐量月度序列评估、真实样本与溯源 |
| A-S1-03 | 企业识别验证 | 关键词与排除规则、少量人工核验样本、误判漏判记录 |
| A-S1-04 | 最小数据工程 | 可运行采集/解析示例、PySpark/MySQL 环境验证、字段校验与去重测试 |

详见 `docs/tasks/S1/DATA.md`。

## 5. 交付物

1. 数据源表与证据（快照/日志/哈希）。
2. 真实样本及溯源；不能提交原始数据时提供来源清单 + 复现脚本 + 校验信息。
3. 指标可用性分析（覆盖月份、缺失、单位、口径、发布日期）。
4. 企业识别规则与人工核验记录。
5. 可运行脚本与最小测试。
6. `docs/reports/S1/DATA_REPORT.md`（按统一字段填写）。

## 6. 权限与边界

- 允许修改：`crawler/`、`spark_etl/`、`database/`、`data/`（数据工程部分）、`tests/data/`、`docs/reports/S1/DATA_REPORT.md`。
- 禁止：修改 `contracts/`、`docs/`（除自己报告外）与分支根 `README.md`；提交原始大数据、凭据、个人信息。
- 契约变更须向 M 申请。

## 7. 验收

- 真实、可核验、可复现；失败保留证据。
- 数据不足必须明确 `BLOCKED`，给出替代口径建议，不得伪造。
- 环境缺失（如 PySpark）如实记录，并用本地等价流程演示。

## 8. Git 流程

```bash
git status
git branch --show-current        # feature/data-engineering
git add <files>
git commit -m "feat(data): ..."
git push
```

完成后通知 M 检查与集成。M 会将业务提交 cherry-pick 到 main；随后执行：

```bash
git fetch origin && git merge origin/main
```

根 README 冲突时保留本看板，公共内容以 main 为准。禁止 `push --force`，禁止直接推 main。

## 9. 报告格式

任务编号 / 状态（PASS/PARTIAL/BLOCKED）/ 改动文件 / 复现命令 / 实际测试结果 / 证据路径或来源 / 提交 SHA / 风险 / 下一阶段建议。
